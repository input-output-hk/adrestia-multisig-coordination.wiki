## Testing

There must be a `.env.test` file in the root directory with the following configs:
```
# App port
PORT=8080
# Application log level [ trace | debug | info | warn | error | fatal ]
LOGGER_LEVEL="debug"
# App address to bind to
BIND_ADDRESS=0.0.0.0
# PostgresDB connection string
DB_CONNECTION_STRING="postgresql://postgres:mysecretpassword@127.0.0.1:5432/postgres"
# Message Size
MESSAGE_SIZE=128
# Cron Time
CRON_EXPRESSION="0 0 * * *" # Daily
# Pruning Time for messages (in minutes)
PRUNING_TIME=30
# Sync DB
ENABLE_SYNC="true"
```

### Run tests

```
yarn test
```

### Start the Service

```
yarn services:up
```

### Stop the Service

```
yarn services:down
```

### Or Start a Local Instance without using Docker

```
yarn dev
```

Note: PostgreSQL instance should be available on localhost and corresponding port.