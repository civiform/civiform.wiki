Several data integrity problems can occur when multiple users, multiple tabs or multiple threads try to update the same entity concurrently.

Data integrity issues can also be caused when an update requires changes to two or more tables, and the server fails to make all the required updates because it dies, the database dies, or some other error occurs.

> [!TIP]
> Most of the ideas on the following pages came from O'Reilly's [_Designing Data Intensive Applications_](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/) book, in particular the chapters on transactions and concurrency.

# Stale Tabs / lost updates

When we trust historical-data in a tab too much we can end up overwritting changes that it is unaware of.

[Data Integrity - Stale Tabs](https://github.com/civiform/civiform/wiki/Data-integrity-%E2%80%90-Stale-browser-data)

# Database transactions

When the database is not interacted with atomically we risk committing partial or out of date data.

[Data Integrity - Database Transactions](https://github.com/civiform/civiform/wiki/Data-integrity-%E2%80%90-database-transactions)