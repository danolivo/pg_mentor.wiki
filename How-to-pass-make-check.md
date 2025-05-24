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
