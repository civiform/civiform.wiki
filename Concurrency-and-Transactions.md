_This page is a work in progress_

Several problems can occur when multiple users, or multiple threads, try to update the same entity concurrently. In CiviForm, these are mostly "lost update" race conditions and data integrity race conditions.

Data integrity issues can also be caused when an update requires changes to two or more tables, and the server fails to make all the required updates because it dies, the database dies, or some other error occurs.

## Lost update race conditions
In a "lost update" race condition, if two users are editing an entity at the same time, the second user to update can overwrite the first user's changes without ever seeing the first user's changes. This often occurs when the state is stored on the client, such as on the question edit page: It stores the question text, question help text, question options, and other pieces of the `QuestionDefinition` in the form fields on the client, and builds a new `QuestionDefinition` with those fields when the form is submitted.

For example, when an admin user is updating the options to a multi-option question, the question options are held on the client as values in the form. If two admin users are concurrently updating the question options, we have this scenario:
1. Admin User A loads the question edit page with options `[spoon, knife]`.
2. Admin User B loads the question edit page with options `[spoon, knife]`.
3. Admin B adds the option `fork` and submits the form with options `[spoon, knife, fork]`.
4. The database now has options `[spoon, knife, fork]`.
5. Admin A adds the option `chopsticks` and submits the form with options `[spoon, knife, chopsticks]`.
6. Admin A's changes overwrote Admin B's, so the database now has options `[spoon, knife, chopsticks]`, with no `fork`.

### Preventing lost update race conditions
If we could keep a transaction open for the entire time the user is editing the edit question form, we could rely on Postres's concurrent transaction handling to detect this race condition and fail the second update. We can't do this because the user will have an edit form open for multiple minutes, which is far longer than we would want a database transaction to be open, and if they start editing a question and never finish, the transaction could be open forever.

Additionally, wrapping just the service or controller's update logic in a transaction will not solve this race condition, because we're making an update using out of date data that was out of date before the transaction started.

Instead, we need a way of knowing if the entity changed while the user had the form open in their browser. We can achieve this with a `concurrency_token` field on the entity, which is just a UUID field that is updated every time the entity is updated. We pass this token to the frontend form, which passes it back to the server when the form is submitted, and then just before persisting the entity (in the same transaction as the entity is persisted) we check that the `concurrency_token` has not changed. If it _hasn't_ changed we set it to a new UIUD and persist our changes. If it _has_ changed it means another user edited the entity while we had the form open, so our update should fail.

#### Example update flow
In practice, this looks like:
1. Admin User A loads the question edit page with options `[spoon, knife]` and `concurrency_token` ending in `1a2f56`.
2. Admin User B loads the question edit page with options `[spoon, knife]` and `concurrency_token` ending in `1a2f56`.
3. Admin B adds the option `fork` and submits the form with options `[spoon, knife, fork]` and `concurrency_token` ending in `1a2f56`.
    1. Before persisting the changes, the server checks if the question's row in the database still has `concurrency_token` ending in `1a2f56`.
    1. The `concurrency_token` matches, so a new token is generated ending in `32f1e50` and the update is persisted.
4. The database now has options `[spoon, knife, fork]` and `concurrency_token` ending in `32f1e50`.
5. Admin A adds the option `chopsticks` and submits the form with options `[spoon, knife, chopsticks]` and `concurrency_token` ending in `1a2f56`.
    1. Before persisting the changes, the server checks if the question's row in the database still has `concurrency_token` ending in `1a2f56`.
    1. The `concurrency_token` does not match (it's now `32f1e50`) so the server throws a `ConcurrentUpdateException`.
6. The server reloads a fresh form showing Admin B's changes with options `[spoon, knife, fork]`, so that Admin A can try their update again without overwriting Admin B's changes.

#### In CiviForm
In CiviForm, (as of [#9834](https://github.com/civiform/civiform/pull/9834)) the concurrency token is validated in the model's `@PreUpdate` handler. This prevents services and repositories from having to deal with concurrency token creation and validation. The rest of the application only needs to worry about passing the token back and forth between the client and the server and handling concurrency failures.

#### Potential issues when using concurrency tokens:
- Always be sure to use the concurrency token received from the client when persisting updates to the database. If the server's update flow loads the entity from the database, the entity in memory may have a newer concurrency token than the one the client passed back. If you don't first set the concurrency token on the entity to the one received from the client the update is no longer guarded because it's guaranteed to have the same concurrency token as the one in the database. For example, this flow [AdminQuestionTranslationsController.update()](https://github.com/civiform/civiform/blob/044d0e5223344593427f88f0f1bffff17f2974ee/server/app/controllers/admin/AdminQuestionTranslationsController.java#L115-L121) first retrieves the current draft `QuestionDefinition` from the database and then applies the localization changes to it, rather than building an entire `QuestionDefinition` from scratch from the form contents.
- If an update fails due to a concurrent update, always reload a fresh form so the user sees the changes that were made by the other user. If you reload the form with the user's changes, as we do for other validation errors, they'll never know there were concurrent changes and they'll never be able to submit their changes because the server will never have retrieved the other user's updates and newer concurrency token from the database.

## Data integrity race conditions and issues
### Data integrity race conditions
Data integrity race conditions are race conditions or other failures that occur because two or more threads tries to update the same data at the same time. Often, this involves multistep update the requires multiple queries, so one thread is working with partially out-of-date data as it makes its changes.

For example, when creating a new question, the server:
1. Checks if an existing question name collides with the new question name with a `SELECT` query.
1. If there is no conflict, it inserts the new `question` with an `INSERT` query.

If two users are attempting to add a question at the same time, we may end up with two colliding questions in the database even though both updates validated that there were no collisions. This is what that flow looks like:
1. Admin A submits their new question form, kicking off a thread for to handle the form and serve a response.
1. At nearly the same time, Admin B submits their new question form, kicking off another thread to handle the form and serve the response.
1. Admin A's thread validates that the new question is unique, and it is.
1. Admin B's thread validates that the new question is unique. Because Admin A's `INSERT` query hasn't happened yet, the validation succeeds.
1. Admin A's thread `INSERT`s the new question into the database.
1. Admin B's thread `INSERT`s the new question into the database.
1. The database now contains two colliding questions, even though both passed validation.

### Data integrity issues
Data integrity issues are similar. They can happen when an update requires changes to two or more tables, but the server or database fail to persist all the changes because they die, are interrupted, etc.

For example, updating an application status requires querying multiple tables:
1. The server `INSERT`s a new `ApplicationStatusEvent` to the `application_status_events` table.
1. The server `UPDATE`s the corresponding application's `status` field to match.

If the server or database fail between steps 1 and 2, the two tables will be out of sync. This is a relatively minor issue for application statuses, but can be catastrophic for workflows that update questions, version, and programs.

### Solving data integrity race conditions and issues
#### Transactions
The solution to both of these problems is to wrap the all the queries involved in the changes in a [Transaction](https://www.postgresql.org/docs/current/tutorial-transactions.html). From the Postgres docs:
> The essential point of a transaction is that it bundles multiple steps into a single, all-or-nothing operation. The intermediate states between the steps are not visible to other concurrent transactions, and if some failure occurs that prevents the transaction from completing, then none of the steps affect the database at all.

Transactions can have varying levels of isolation from each other. They are:
- `READ_COMMITTED`
- `REPEATABLE_READ`
- `SERIALIZABLE`

The [Postgres docs](https://www.postgresql.org/docs/current/transaction-iso.html) go into much more details, but are summarized below.

> [!TIP]
> See the [Postgres docs](https://www.postgresql.org/docs/current/transaction-iso.html) for the phenomena that can occur at different isolation levels, such as dirty reads, non-repeatable reads, phantom reads, and serialization anomalies.

##### `READ_COMMITTED`
> [!IMPORTANT]
> `READ_COMMITTED` is the default transaction isolation level.

Queries in a `READ_COMMITTED` transaction are the least isolated from other transactions. Each query sees a consistent snapshot of the database and only sees the changes that have been committed by other transactions. Importantly, _if another transaction commits between queries in a `READ_COMMITTED` transaction, the changes are visible to the second query_. This means that `READ_COMMITTED` is alright for single, simple reads, but not for complex workflows that require multiple queries to get all their data, since the data could change between queries.

`UPDATE` queries behave similarly. An `UDPATE` query will wait until a concurrent query finishes, and then apply its changes. This means that an change that requires multiple `UPDATE` queries could result in invalid data if the tables are updated by a concurrent query.

##### `REPEATABLE_READ`
Queries in a `REPEATABLE_READ` transaction all operate from the same partial-snapshot of the database as the first query in the transaction. This means that unlike in `READ_COMMITTED`, a query made a second time won't see changes to a record from a concurrent transaction. "Non-repeatable reads" are prevented.

`REPEATABLE_READ` _does not_ prevent phantom reads. Phantom reads occur when a query searches over multiple rows while a concurrent transaction inserts or removes a row that matches that same search condition. Running the original query again would return different results. This is because all queries in a transaction operate from the same snapshot of the database, but that snapshot can still change during the transaction to include records added by concurrent transactions. The data you've read won't change, but new data might still appear.

If a record is updated during a `REPEATABLE_READ` transaction, and a concurrent transaction also updated that record, the transaction will fail with a serialization failure and need to be retried.

todo note about phantom reads and order of commits

##### `SERIALIZABLE`
`SERIALIZABLE` is the strictest isolation level. Queries in a `SERIALIZABLE` transaction all operate from the same snapshot of the database as the first query in the transaction. Unlike in `REPEATABLE_READ`, phantom reads are also prevented.

The `SERIALIZABLE` isolation level guarantees that all transactions could have been executed serially and had the same result. Transactions containing

#### keep in mind
todo
- isolation level
- requieres new scope
- defining a scope
- interrupting is especially likely when making a database call because you have to wait for a thread in the database thread pool, and there are fewer of those than the regular thread pool
- async workers
- example workflows