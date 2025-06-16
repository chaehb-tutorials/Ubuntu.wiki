# Phoenix Setup
## Create Project

### Create Basic Project
```sh
mix phx.new project_name --binary-id # --no-install
```
### Create API Project
```sh
mix phx.new project_name --binary-id --no-assets --no-html # --no-mailer --no-gettext --no-install
```

## Create Datatabase
```sql
CREATE DATABASE "platform_dev"
    WITH
    OWNER = postgres
    TEMPLATE = template0
    ENCODING = 'UTF8'
    BUILTIN_LOCALE = 'C.UTF-8'
    LOCALE_PROVIDER = 'builtin'
    TABLESPACE = pg_default
    CONNECTION LIMIT = -1
    IS_TEMPLATE = False;
```