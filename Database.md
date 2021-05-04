
### Schedule Data Pruning

Schedules data pruning tasks based on CRON_EXPRESSION env. variable

```
yarn prune-db
```

### DB Migrations

To execute database migrations use:

```
yarn db-migrate
```

This will use [database.json](.config/database.json) to determine which environment to migrate.

Otherwise you can specify instance url:

```
yarn db-migrate --url postgres://postgres:mysecretpassword@127.0.0.1:5432/test
```

Note that url scheme is postgres, not potgresql in this case