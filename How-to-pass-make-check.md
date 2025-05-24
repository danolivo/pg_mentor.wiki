postgresql.conf:
```
shared_preload_libraries = 'pg_stat_statements, pg_mentor'
pg_stat_statements.track_utility = 'off'
pg_stat_statements.track = 'all'
pg_stat_statements.track_planning = 'on'
```

Before the start, execute:
```
psql -c "CREATE EXTENSION pg_stat_statements"
psql -c "CREATE EXTENSION pg_mentor"
```

And now:

```
make installcheck
```

We don't install extension into the `regression` database yet. So, nothing must happen.

More dangerous test:

```
make installcheck REGRESS_OPTS="--dlpath=. --load-extension=pg_stat_statements --load-extension=pg_mentor"
```

After the test establish connection to the `regression` database and discover if any prepared statements have `refcounter > 0`. At the end of the test, without any concurrent transactions and statements, prepared in the current backend, all the records should have the `refcounter` field == 0. To do this, use the query like the folowing:
```
SELECT ps.*, ss.query
FROM pg_mentor_show_prepared_statements(-1) ps
  JOIN pg_stat_statements ss USING (queryid)
WHERE ps.refcounter > 0;
```