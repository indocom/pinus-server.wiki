The project is structured as follows:

- **`schema/`**: SQL scripts, such as database schema, seed data for development usage, etc.

- **`src/config`**: Configuration loader. Configuration is read through environment variables and stored in objects for use in other places.

- **`src/db`**: Database loader. Sets up the database connection and stored in a constant for use in APIs.

- **`src/api`**: API scripts. Related APIs should be grouped in one folder, e.g. `heartbeat` for Heartbeat-related APIs (`getApiHeartbeat`, `getDbHeartbeat`, etc.)
