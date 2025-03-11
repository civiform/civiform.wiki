_This page is a work in progress_

Several problems can occur when multiple users, or multiple threads, try to update the same entity concurrently. In CiviForm, these are mostly "lost update" race conditions and data integrity race conditions.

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
In CiviForm, (as of [#9834](https://github.com/civiform/civiform/pull/9834)) the concurrency token is validated in the model's `@PrePersist` handler. This prevents services and repositories from having to deal with concurrency token creation and validation. The rest of the application only needs to worry about passing the token back and forth between the client and the server and handling concurrency failures.

####keep in mind:
- use the concurrency token from the client. if you load the entity from the db and use the concurrency token use just recieved, you're not validating correctly
- reload a fresh form so the user sees the concurrent changes. if you reload the form with their changes, they'll never know there were concurrent changes 