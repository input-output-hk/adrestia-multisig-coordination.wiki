## Requirements

- `node@v14.5.0`
- `yarn@1.22.4`
- `docker`
- `docker-compose`

There must be a `.env` and `.env.test` file in the root directory with the following configs:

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

## Install packages from offline cache

The offline cache enables reproducible builds.

```
yarn --offline
```

### Configure MCS Spec Types (optional)

[MCS OpenAPI](./src/server/openApi.json) file is used to generate Typescript types to be used in the app. If you have modified such specs, run this command to generate the corresponding typescript types.

```
yarn generate-types
```

Also is used to generate validation schemas that are used by Fastify to improve JSON rendering. For further details see [Fastify Documentation](https://www.fastify.io/docs/v2.10.x/Validation-and-Serialization/#serialization).