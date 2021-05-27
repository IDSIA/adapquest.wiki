Other than the standard Spring configuration environment variables, it is possible to configure some aspects of the tool.

Following a list of all the environment variables supported.

### API Key configuration
- `MAGIC_API_KEY`; set the first key for remote management.

### Database configuration
- `DB_DBMS`; set the database engine to use (default: `postgres`).

    Supported values are: `postgres`, `mysql`, `memory` (h2 database).

    Invalid parameters will fall back to keyword `memory`.

- `DB_HOSTNAME`: url for the remote database (default: `localhost`).
- `DB_PORT`: port for the remote database (default: `5432`).
- `DB_SCHEMA`: name of the remote database (default: `adaptive`).
- `DB_USERNAME`: username for the remote database (default: `ada`).
- `DB_PASSWORD`: password for the remote database (default: `ada`).