## Configuration
Monotron is designed to be containerized and configuration is managed via environment variables.

| Env Var | Description |
|---------|-------------|
| `DB_DSN` | The connection URL of the database Monotron is using. |
| `ROOT_API_KEY` | The root account API key. This is used for bootstrapping the system. |
| `ROOT_API_SECRET` | The root account API secret. This must be set with `ROOT_API_KEY`. |
