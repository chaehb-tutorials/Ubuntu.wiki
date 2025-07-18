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
CREATE DATABASE "database_name"
    WITH
    ENCODING = 'UTF8'
    LC_COLLATE = 'C.UTF-8'
    LC_CTYPE = 'C.UTF-8'
    BUILTIN_LOCALE = 'C.UTF-8'
    LOCALE_PROVIDER = 'builtin'
    CONNECTION LIMIT = -1
    TEMPLATE = template0
    IS_TEMPLATE = False;
```
