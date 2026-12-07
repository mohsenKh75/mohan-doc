#flow of saving data in db:
- exec the query
- save changes in sql memory and creating a WAL (write ahead log) at this state the page is dirty (conflict between memory and disk)
- store changes in disk (fsync or flushing) at this state the page is clean


# what is WAL
when we use trasactions in sql the executed queries that made some changes, first be written in memory but keeping them here is unsafe because if the sql server crashes the memory data will be cleared. also writing memory data directly in to the disk is a heavy task because the changes maybe in different pages. there for. sql create a record from queries changes called WAL and after COMMIT phase, persists it in to disk, so sql crashed deosn't touch it anymore and after persisting the WAL SQL can persist and update the tables later. 

- writing and creating WAL is easier task because the data and changes be saved like a queue in order. but the stored data in disk is scattered and the index of each page is not determined.

# general matters
- If you execute a SQL statement without explicitly starting a transaction, PostgreSQL normally treats that statement as an independent transaction.
- Savepoints
A savepoint allows you to undo part of a transaction without cancelling everything.

```
BEGIN;

INSERT INTO users (id) VALUES (1);

SAVEPOINT before_second_insert;

INSERT INTO users (id) VALUES (1);
-- Error: duplicate ID

ROLLBACK TO SAVEPOINT before_second_insert;

INSERT INTO users (id) VALUES (2);

COMMIT;
```