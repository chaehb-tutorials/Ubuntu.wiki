# Ubuntu Enviroment Setup
> Ubuntu 24.04 LTS on multipass

## 0. Set Timezone
```bash
sudo timedatectl set-timezone Asia/Seoul
```

## 1. Common Packages
### Build Essential
```bash
sudo apt install build-essential
### Kitty Terminal
```bash
sudo apt install kitty-terminfo
```

## 2. mise
```bash
curl https://mise.run | sh
# and then
echo "eval \"\$(/home/ubuntu/.local/bin/mise activate bash)\"" >> ~/.bashrc
# re-login
mise doctor
```

## 3. Erlang & Elixir & Phoenix
```bash
# Install dependencies
sudo apt install default-jdk-headless automake autoconf libncurses5-dev openssl libssl-dev fop xsltproc unixodbc-dev git inotify-tools

mise use -g erlang
mise use -g elixir

# setup hex
mix local.hex

# install phoenix
mix archive.install hex phx_new

# or with a specific version
# mix archive.install hex phx_new <VERSION>
```

## 4. Rust
```sh
mise use -g rust

# some other languages
# mise use -g zig
# mise use -g go
```

## 5. PostgreSQL
```sh
sudo apt install -y postgresql-common
sudo /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh
sudo apt update
#sudo apt upgrade #if updates available
sudo apt -y install postgresql
```

> /etc/postgresql/17/main/postgresql.conf
```sh
# uncommented and change
listen_addresses = '*'          # what IP address(es) to listen on;
```
> /etc/postgresql/17/main/pg_hba.conf
```sh
# add local network access
host    all             all             192.168.64.0/24         scram-sha-256
```

> apply changed configurations
```sh
sudo systemctl restart postgresql
```

### 5.1 Timescaledb
```sh
echo "deb https://packagecloud.io/timescale/timescaledb/ubuntu/ $(lsb_release -c -s) main" | sudo tee /etc/apt/sources.list.d/timescaledb.list
wget --quiet -O - https://packagecloud.io/timescale/timescaledb/gpgkey | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/timescaledb.gpg

sudo apt update

sudo apt install timescaledb-2-postgresql-17 timescaledb-toolkit-postgresql-17

sudo timescaledb-tune --quiet --yes

sudo systemctl restart postgresql

sudo -u postgres psql -d database_name

# in psql console
postgres=# \password
postgres=# CREATE EXTENSION IF NOT EXISTS timescaledb;
postgres=# CREATE EXTENSION IF NOT EXISTS timescaledb_toolkit;
```

### 5.2 Apache AGE
```sh
sudo apt install postgresql-17-pgvector pgvectorscale-postgresql-17 postgresql-17-age

sudo -u postgres psql -d database_name

# in psql console
postgres=# CREATE EXTENSION IF NOT EXISTS vector;

postgres=# CREATE EXTENSION IF NOT EXISTS age;
postgres=# LOAD 'age';
postgres=# SET search_path = ag_catalog, "$user", public;
```
### 5.3 Citus
```bash
# manual
curl https://install.citusdata.com/community/deb.sh | sudo bash

# repository
#curl https://install.citusdata.com/community/deb.sh > add-citus-repo.sh
#sudo bash add-citus-repo.sh

# if error in ubuntu 24.04,
# In /etc/apt/sources.list.d/citusdata_community.list, change noble to jammy
sudo apt install postgresql-{postgresql version}-citus-{citus version}

# preload citus extension
sudo pg_conftool {postgresql version} main set shared_preload_libraries citus
```

## 6 LXQT Desktop
```bash
sudo apt install slim
sudo apt install lubuntu-desktop
sudo reboot
```
## 7 Lubuntu Korean Input
```bash
sudo apt install fcitx5 fcitx5-hangul kde-config-fcitx5
```
> /etc/environment
```bash
# add next lines
GTK_IM_MODULE=fcitx
QT_IM_MODULE=fcitx
XMODIFIERS=@im=fcitx
```
```bash
sudo reboot
```
> After reboot, run fcitx 5 Configuration, add hangul and transition shortcut

## 8 Google Chrome
```bash
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt install google-chrome-stable_current_amd64.deb
```