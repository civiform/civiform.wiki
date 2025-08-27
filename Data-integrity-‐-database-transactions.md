* Data Integrity
   * Problems
      + [Race conditions](#race-conditions)
      + [Terminated execution flows](#terminated-execution-flows)
   * [Solving data integrity race conditions and issues](#solving-data-integrity-race-conditions-and-issues)
      + [Transactions](#transactions)
* [Best Practices](#best-practices)
* Detailed Background Info
   * [Rules of thumb for picking isolation levels](#rules-of-thumb-for-picking-isolation-levels) 
      * [`READ_COMMITTED`](#read_committed)
      * [`REPEATABLE_READ`](#repeatable_read)
      * [`SERIALIZABLE`](#serializable)
   * [Wrapping logic in transactions](#wrapping-logic-in-transactions)
   * ["Nested" transactions](#nested-transactions)
   * [Handling retries](#handling_retries)
   * [Troubleshooting](#troubleshooting)
      * [Patterns that should be wrapped in transactions](#patterns-that-should-be-wrapped-in-transactions)
         + [Strategies for wrapping code in transactions](#strategies-for-wrapping-code-in-transactions)

# Database data integrity 

Working with the database has its own set of data integrity concerns.

## Problems

### Race conditions

Race conditions occur because two or more threads tries to update the same data at the same time. Often, this involves multi-step updates that require multiple queries, so one thread is working with partially out-of-date data as it makes its changes.

For example, when creating a new question, the server:
1. Checks if an existing question name collides with the new question name by using a `SELECT` query.
1. If there is no conflict, it inserts the new `question` with an `INSERT` query.

If two users are attempting to add a question with the same name at the same time, we may end up with two colliding questions in the database even though both updates validated that there were no collisions.

That scenario looks like:
1. Admin A submits their new question form, kicking off a thread to handle the form and serve a response.
1. At nearly the same time, Admin B submits their new question form, kicking off another thread to handle the form and serve the response.
1. Admin A's thread validates that the new question is unique with a query that searches over multiple rows, and it is.
1. Admin B's thread also validates that the new question is unique. Because Admin A's `INSERT` query hasn't happened yet, the validation succeeds.
1. Admin A's thread `INSERT`s the new question into the database.
1. Admin B's thread `INSERT`s the new question into the database.
1. The database now contains two colliding questions, even though both passed validation.

This could also occur for a single user if for some reason their request is issued more than once.; due to a browser bug or accidental extra mouse clicks to submit multiple times.

> [!IMPORTANT]
> Making a database query is an especially likely place for a thread to be interrupted or pre-empted by another thread. There are fewer threads in the database thread pool than the regular thread pool, so a method may have to wait for a database thread to become available before proceeding and another thread may get to make its queries first.

### Terminated Execution Flows

Another error can happen when an update requires changes to multiple tables, but the server or database fails to persist all the changes because they die, are interrupted, etc.

For example, updating an application status requires querying multiple tables:
1. The server `INSERT`s a new `ApplicationStatusEvent` to the `application_status_events` table.
1. The server `UPDATE`s the corresponding application's `status` field to match.

If the server or database fail between steps 1 and 2, the two tables will be out of sync. This is a relatively minor issue for application statuses, but can be catastrophic for workflows that update questions, versions, and programs.

## Solving data integrity race conditions and issues

### Transactions
The solution to both of these problems is to wrap the all the queries involved in the changes in a [Transaction](https://www.postgresql.org/docs/current/tutorial-transactions.html). From the Postgres docs:
> The essential point of a transaction is that it bundles multiple steps into a single, all-or-nothing operation. The intermediate states between the steps are not visible to other concurrent transactions, and if some failure occurs that prevents the transaction from completing, then none of the steps affect the database at all.

Transactions can have varying levels of isolation from each other. They are:
- `READ_COMMITTED`
- `REPEATABLE_READ`
- `SERIALIZABLE`

The [Postgres docs](https://www.postgresql.org/docs/current/transaction-iso.html) go into much more details, but are summarized below.

> [!TIP]
> See the [Postgres docs](https://www.postgresql.org/docs/current/transaction-iso.html) for the phenomena that can occur at different isolation levels, such as dirty reads, non-repeatable reads, phantom reads, and serialization anomalies.

# Best Practices

## Use transactions at all times

When possible wrap code doing more than 1 read or write in a transaction.

When using a transaction prefer the following forms in preference order

**Best**: Transaction Manager

[TransactionManager](#wrapping-logic-in-transactions) will create and manage the transaction for you.

`transactionManager.execute( () -> { reads/writes; });`

`return transactionManager.execute( () -> { reads/writes; return someData });`

**OK**: [Try-with-resources](https://ebean.io/docs/transactions/#end)

You create the transaction and commit, but error cases are handled for you. 

```
try (Transaction transaction =
        database.beginTransaction(TxScope.required().setIsolation(TxIsolation.SERIALIZABLE))) {
  reads/saves
  transaction.commit()
}
```

**If necessary**

If you can't use the above you have to fully manage the transaction including rollbacks, always use the following scope and isolation: `TxScope.required().setIsolation(TxIsolation.SERIALIZABLE)`

## Wrap every code block that needs a transaction in one.

Don't make readers wonder if code is in a transaction by wrapping its caller in a transaction. Additionally without this you can't guarantee it will be in one.  [Transactions can be nested](#nested-transactions).

**Don't**

```
public void doThings() {
  transactionManager.execute(() -> {
    // Clearly in a transaction.
    doThing();
    var obj = readFromDataBase2()
    obj.setValue("bar");
    obj.save();
}

public void doOtherThing() {
  doThing();
}

private void doThing() {
  // Is this in a transaction?? Hard to say, depends on the caller
  var obj = readFromDataBase()
  obj.setValue("foo");
  obj.save()
}

```

**Do**


```
public void doThings() {
  transactionManager.execute(() -> {
    // Clearly in a transaction.
    doThing();
    var obj = readFromDataBase2()
    obj.setValue("bar");
    obj.save();
}

public void doOtherThing() {
  doThing();
}

private void doThing() {
  // Clearly in a transaction.
  transactionManager.execute(() -> {
    var obj = readFromDataBase()
    obj.setValue("foo");
    obj.save()
  }
}

```


## Don't hold on to database objects expecting that they won't change with the database.

In a transaction be careful reading a data object, calling methods that are likely to change the same database object then using the first variable with the expectation that it maintains the state before the change.  It likely will be unexpectedly updated due to the [Persistence Cache](#persistence-cache).

## Important Notes

* Our code doesn't fully use Transactions as they should be so don't expect to see them everywhere they should be.
* When adding Transactions you may need to keep in mind the above for any code paths you're using.
* There are lots of Transaction examples in [EbeanInvariantTest] (https://github.com/civiform/civiform/blob/main/server/test/repository/EbeanInvariantTest.java) if you want more examples, though they include a lot of atypical situations.


# Detailed background info

## Rules of thumb for picking isolation levels
- If your operation involves only making one single read or write, even if it's of lots of rows, the default level of `READ_COMMITTED` is fine.
- If your operation involves multiple reads to get all the data it needs, or multiple writes to write all the data it needs to write, use `REPEATABLE_READ` so all reads are from the same snapshot of the database. If you're writing data, you'll need to be prepared to retry the operation in the event of a serialization conflict.
- If your operation involves reading and then writing, use `SERIALIZABLE`. This ensures you're never writing an update to the database that's based on out-of-date data, such as a version ID that's no longer a draft. You'll need to be prepared to retry the operation in the event of a serialization conflict.

### `READ_COMMITTED`
> [!IMPORTANT]
> `READ_COMMITTED` is the default transaction isolation level.

Queries in a `READ_COMMITTED` transaction are the least isolated from other transactions. Each query sees a consistent snapshot of the database and only sees the changes that have been committed by other transactions. Importantly, _if another transaction commits between queries in a `READ_COMMITTED` transaction, the changes are visible to the second query_.

Additionally, `READ_COMMITTED` does not prevent phantom reads. Phantom reads occur when a query searches over multiple rows while a concurrent transaction inserts or removes a row that matches that same search condition. Running the original query again would return different results, because the rows that match the search condition have changed.

This means that `READ_COMMITTED` is alright for single, simple reads, but not for complex workflows that require multiple queries to get all their data, since the data could change between queries.

`UPDATE` queries behave similarly. An `UDPATE` query will wait until a concurrent query finishes and then apply its changes. This means that a change that requires multiple `UPDATE` queries could result in invalid data if the tables are also updated by a concurrent query.

### `REPEATABLE_READ`
Queries in a `REPEATABLE_READ` transaction all operate from the same snapshot of the database as the first query in the transaction. This means that unlike in `READ_COMMITTED`, a query made a second time won't see changes to a record from a concurrent transaction. "Non-repeatable reads" are prevented.

`REPEATABLE_READ` in Postgres also prevents phantom reads. (This is more strict than the SQL standard, so other database engines may allow phantom reads in `REPEATABLE_READ`.)

`REPEATABLE_READ` _does not_ prevent serialization anomalies. Serialization anomalies occur when there is no possible order to arrange a set of transactions in for them both to be valid, for example, if two concurrent queries each search over the rows the other query is writing to. See the [Postgres docs](https://www.postgresql.org/docs/current/transaction-iso.html#XACT-SERIALIZABLE) for more.

If a record is updated during a `REPEATABLE_READ` transaction, and a concurrent transaction also updated that record, the transaction will fail with a serialization failure and need to be retried. Read-only transactions will never have serialization conflicts.

### `SERIALIZABLE`
> [!TIP]
> While `SERIALIZABLE` transactions have the highest performance penalty, they're also the best way to prevent subtle errors that could occur with `REPEATABLE_READ` if it's used incorrectly. Unless there's a known performance issue with `SERIALIZABLE`, it's a good default to start with.
>
> An example of a query that should _not_ be `SERIALIZABLE` is the query that fetches a large set of applications from the database for export. This is because it touches a large number of rows that Postgres would then need to keep track of in a `SERIALIZABLE` transaction, and since it is a single read-only query it will not be susceptible to non-repeatable read or phantom read anomalies. The `SERIALIZABLE` isolation level does not incur as large a performance penalty in Postgres as it would in other database engines, however, because Postgres uses optimistic locking that still lets other queries proceed, rather than pessimistic locking that prevents other queries from reading until the query that locked the rows is complete.

`SERIALIZABLE` is the strictest isolation level. Queries in a `SERIALIZABLE` transaction all operate from the same snapshot of the database as the first query in the transaction.

The `SERIALIZABLE` isolation level guarantees that all transactions could have been executed serially and had the same result. When there are concurrent transactions containing queries that would conflict, such as one query adding a row that matches the search condition of 
another query, the second query to commit will be rejected and need to be retried.

> [!NOTE]
> Postgres monitors what happens during a transaction to decide if it should reject it. If two concurrent transactions only read then there is no possible conflict. However, if one reads a record, a second writes to the same record, and then first then writes anywhere, the first will be rejected. This is because Postgres knows you might have performed some calculation with out-of-date data, and so you should restart your calculation with the most up-to-date version of the record.

> [!WARNING]
> Data read from read-only queries should not be considered valid until the query has committed, so Postgres can guarantee there was not a serialization anomaly.

## Wrapping logic in transactions
The [`TransactionManager`](https://github.com/civiform/civiform/blob/main/server/app/repository/TransactionManager.java) helper class provides methods to aid in wrapping a workflow in a serializable transaction. The calling code does not need to know anything about the transaction or have a database object to use it.

The various `execute()` methods take a provider for the work you want to execute in a transaction.  Some also take a provider that it should execute if there's a serialization failure due to a concurrent transaction.

Example: [`AccountsRepository.getOrCreateApplicant()`](https://github.com/civiform/civiform/blob/8b26a99ef300cef3dd92f20d41e9b199c297abb9/server/app/repository/AccountRepository.java#L146)

If this is called multiple times in parallel, perhaps due to multiple URLs being loaded at once or a browser reload issue, it's possible multiple applicants will be created if the transaction is not used. The utility class helps so the client code doesn't need to manage the transaction.  This is also a situation were `executeWithRetry()` is applicable so that the other threads will retry, see the newly created Applicant and return it.  This retries once and is typically not applicable, so take care using it.

[`TransactionManagerTest.java`](https://github.com/civiform/civiform/blob/8b26a99ef300cef3dd92f20d41e9b199c297abb9/server/test/repository/TransactionManagerTest.java#L150) has examples of how this works with real race-conditions

```
private ApplicantModel getOrCreateApplicant(AccountModel account) {
    return transactionManager.execute(
        () -> {
          Optional<ApplicantModel> applicantOpt =
              account.getApplicants().stream()
                  .max(Comparator.comparing(ApplicantModel::getWhenCreated));
          return applicantOpt.orElseGet(
              () -> new ApplicantModel().setAccount(account).saveAndReturn());
        });
  }

```

> [!CAUTION]
> Transactions DO NOT work across Asynchronous code.
>
> [Details here](https://github.com/civiform/civiform/issues/10194)

## "Nested" transactions
> [!TIP]
> Unless you're absolutely sure you know what you're doing, use the `TxScope.required()` ebeans scope for transactions that may be nested.

It is convenient to wrap logic in a method in a transaction even if that method may itself be called from logic that's also wrapped in a transaction. For example, within the logic to create a question, we also call into `versionRepository.getDraftVersionOrCreate()`. The logic in `getDraftVersionOrCreate()` should be wrapped in a transaction, but so should all the logic in `questionService.create()`. This creates the appearance of a "nested" transaction, even though there is no such thing as a nested transaction as far as Postgres is concerned.

Using the ebeans default `TxScope.required()` transaction scope is the best option in these scenarios. With a transaction is already open when `DB.beginTransaction()` is called, it just continues working in the current transaction. Similarly, calls to `transaction.commit()` in this "inner" transaction are ignored. This is almost definitely the behavior you want, as queries in a transaction can only see the results of other queries in their same transaction; if you're making multiple queries you're probably expecting to build on the results of the previous ones, and if something goes wrong you probably want all the work to be rolled back.

It is possible to treat the start and end points of the "inner" transaction as savepoints for the outer, real transaction, but we haven't used this in CiviForm very often.

Using the `TxScope.requiresNew()` transaction scope is _probably not_ what you want. It looks like a nested transaction, but what you actually get, from Postgres’s perspective, is an entirely new, parallel transaction that starts from its own distinct database snapshot. Additionally, anything that happens in that ~inner~ parallel transaction isn’t seen by the outer transaction, even after you go back to it, because it’s operating from an earlier database snapshot that doesn’t include the changes made by the inner transaction because they were committed after the outer transaction’s starting snapshot.

In other words, this test passes even though that's not what you might expect:
```java
  @Test
  public void executeInTransaction_innerTransactionWithRequiresNewIsIndependent() {
    try (Transaction transaction =
        DB.beginTransaction(TxScope.required().setIsolation(TxIsolation.SERIALIZABLE))) {
          // Check initial number of accounts in the outer transaction's snapshot
          assertThat(DB.find(AccountModel.class).findCount()).isEqualTo(0);

          try (Transaction innerTransaction =
              DB.beginTransaction(TxScope.requiresNew().setIsolation(TxIsolation.SERIALIZABLE))) {
            new AccountModel().insert();

            // Assert that from within this inner transaction, we see the new account
            assertThat(DB.find(AccountModel.class).findCount()).isEqualTo(1);
            innerTransaction.commit();
          }

          // Assert that, back in the outer transaction, we still see the original 0 accounts
          // because we're working from an earlier snapshot.
          assertThat(DB.find(AccountModel.class).findCount()).isEqualTo(0);
          transaction.commit();
      }

    // Outside of both transactions, we should see the new account
    assertThat(DB.find(AccountModel.class).findCount()).isEqualTo(1);
  }
}
```

## Handling retries
How to handle a retry due to a serialization conflict depends on the operation we're attempting.

If the operation is something transparent to the user, like creating a new draft version, the application should retry the transaction automatically because there is no action the user would need to take.

If the operation could never succeed with an automatic retry, like two users attempting to insert new questions with conflicting keys, the application should fail out to the user and ask them to try again, as well as present them with the newest version of the entity they're trying to update.

`TransactionManager.executeWithRetry()` will retry the provided workload once before failing.

## Persistence Cache

Ebean has a L1 [Persistence Cache](https://ebean.io/architecture/persistence-context) with the effect that in a Transaction certain queries will return the same java object upon repeated calls.

The link has good simple examples as well there are code examples in the [EbeanInvariantTest](https://github.com/civiform/civiform/blob/4991fa3d907895fb91830ba5fe4a03f0cd8febcd/server/test/repository/EbeanInvariantTest.java#L319)

The main consequence of this Cache is that in a Transaction we need to be defensive about when we read data and subsequently use it.

As a contrived example, the "active" variables in the below two methods are the same object, so the result of `publishAndReturnPreviousActive()` will have LifeCycleStage OBSOLETE, not ACTIVE as you might expect since we read `activeBefore` before making the change.  If there were no transaction then it would still have LifeCycleStage ACTIVE (though also be inaccurate for the database state)

```
public publishAndReturnPreviousActive() {
  return transactionManager.execute( () -> {
    VersionModel activeBefore = getActiveFromDB();
    publish();
    return activeBefore;
  });
}

private publish() {
  VersionModel active = getActiveFromDB();
  active.setLifeCycleStage(OBSOLETE);
  active.save();

  VersionModel draft = getDraftFromDB();
  draft.setLifeCycleStage(ACTIVE);
  draft.save();
}
```

## Troubleshooting
- If you get type-mismatch errors when a transaction is nested, it's probably because one was created without an explicit `TxScope`. Both transactions need to be created with a `TxScope` so they're the same type and can be compared by ebeans, like this:
  ```java
      DB.beginTransaction(TxScope.required().setIsolation(TxIsolation.SERIALIZABLE)))
  ```
> [!TIP]
> If all transactions use the `TransactionManager` this won't be an issue.

### Patterns that should be wrapped in transactions
- Workflows that update multiple tables or require multiple queries, such as updating both the ApplicationEvents and the denormalized `status` field on the Applications table.
- Workflows that read data from the database, modify it, and update the original record. We do this a lot when modifying `jsonb` fields or serialized objects like `LocalizedString`s.
- Workflows that read data from the database, use it in a calculation, and then write something back to the database. An example of this is validating the uniqueness of a question name key.
- Workflows that read from multiple tables in multiple queries, such as syncing questions into a ProgramDefinition.
- Workflows that perform validation before proceeding, such as the checking the uniqueness of a question name or checking for an existing draft.

#### Strategies for wrapping code in transactions
- Every operation provided by a repository should be wrapped in a transaction, either the implicit transaction ebeans provides when making a single write, or an explicit transaction around writes to multiple tables. This way, services and other classes that call repository methods can treat their operations as atomic.
- For operations that span multiple repositories and are coordinated at the service or constructor layer, the ideal place for wrapping a transaction may change. Ideally it could be at the service layer so controllers don't need to know about implementation details, but that is not always possible.
- As a quick fix it is probably possible to wrap the entire contents of controller methods in transactions, however this will probably prove more difficult to maintain down the road because the controller now has to care about when database reads and writes are happening.
- Admin operations are likely the most crucial to wrap in transactions first, as they are usually multi-step operations that could be impacted by concurrent users and data integrity issues could break entire programs. Applicant operations are much less likely to face concurrency issues, simply because it's highly unlikely that a user is attempting the same operation concurrently. There are likely some applicant operations that could conflict with admin operations if they're concurrent, however.