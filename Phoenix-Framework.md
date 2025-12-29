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

## Locale Provider Settings
## initdb
```bash
# stop postgresql service and remove or clean postgresql data directory
sudo systemctl stop postgresql
sudo rm -rf /var/lib/postgresql/xx/main

# re-run initdb command in postgres account
sudo su postgres
/usr/lib/postgresql/18/bin/initdb -D /var/lib/postgresql/18/main --locale-provider=builtin --builtin-locale=PG_UNICODE_FAST --encoding=UTF8
# return default account
exit
# start postgresql service
sudo systemctl start postgresql
```