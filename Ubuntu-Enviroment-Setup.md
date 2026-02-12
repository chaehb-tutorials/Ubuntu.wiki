# Ubuntu Enviroment Setup
> Ubuntu 24.04 LTS on multipass

## 0. Timezone and disable esm compliances
```bash
sudo timedatectl set-timezone Asia/Seoul

# Disable messages when run th apt command like:
# Get another security update through Ubuntu Pro with 'esm-apps' enabled:
#  git-lfs
sudo dpkg-divert --divert /etc/apt/apt.conf.d/20apt-esm-hook.conf.bak --rename --local /etc/apt/apt.conf.d/20apt-esm-hook.conf
```

## 1. Common Packages
### Build Essential
```bash
# add git repository
sudo add-apt-repository ppa:git-core/ppa -y

## essential packages
sudo apt install build-essential kitty-terminfo git git-lfs default-jdk-headless gpg wget curl
```

## 2. mise & homebrew
# 2.1 mise
```bash
# follow install instructions on mise homepage
sudo apt update -y && sudo apt install -y curl 
sudo install -dm 755 /etc/apt/keyrings 
curl -fSs https://mise.jdx.dev/gpg-key.pub | sudo tee /etc/apt/keyrings/mise-archive-keyring.pub 1> /dev/null 
echo "deb [signed-by=/etc/apt/keyrings/mise-archive-keyring.pub arch=amd64] https://mise.jdx.dev/deb stable main" | sudo tee /etc/apt/sources.list.d/mise.list 
sudo apt update 
sudo apt install -y mise

# and then
echo 'eval "$(mise activate bash)"' >> ~/.bashrc

# relaunch terminal 
mise doctor
```

# 2.2 Homebrew
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

echo 'eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv bash)"' >>  ~/.bashrc #/home/{your_home}/.bashrc
```

## 3. Erlang & Elixir & Phoenix
```bash
# Install dependencies
sudo apt install default-jdk-headless automake autoconf libncurses5-dev openssl libssl-dev fop xsltproc unixodbc-dev git inotify-tools
# disable wxwidget support
export KERL_CONFIGURE_OPTIONS="--without-wx"

mise use -g erlang@latest
mise use -g elixir@latest

# setup hex
mix local.hex

# install phoenix
mix archive.install hex phx_new

# or with a specific version
# mix archive.install hex phx_new <VERSION>
```

## 4. Rust
```sh
mise use -g rust@latest

# some other languages if you want

# mise use -g zig@latest
# mise use -g go@latest
```

## 5. Github CLI
> Homebrew
```sh
brew install gh
```
> Manual install
```sh
sudo mkdir -p -m 755 /etc/apt/keyrings 
out=$(mktemp) && wget -nv -O$out https://cli.github.com/packages/githubcli-archive-keyring.gpg && cat $out | sudo tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null 
sudo chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg
sudo mkdir -p -m 755 /etc/apt/sources.list.d
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
sudo apt update
sudo apt install gh -y
```
> Usage
```sh
gh auth login
# paste authentication token: ghp_xxxxxx
```

## 5. PostgreSQL
```sh
sudo apt install postgresql-common
sudo /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh
sudo apt update
#sudo apt upgrade #if updates available
sudo apt -y install postgresql postgresql-doc # libpq-dev postgresql-server-dev-18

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

# setup password
sudo -u postgres psql
postgres=# \password
```

> /etc/postgresql/xx/main/postgresql.conf
```sh
# uncommented and change
listen_addresses = '*'          # what IP address(es) to listen on;
```
> /etc/postgresql/xx/main/pg_hba.conf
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

sudo apt install timescaledb-2-postgresql-18 timescaledb-toolkit-postgresql-18

sudo timescaledb-tune --quiet --yes

sudo systemctl restart postgresql

sudo -u postgres psql -d database_name

# in psql console
postgres=# CREATE EXTENSION IF NOT EXISTS timescaledb;
postgres=# CREATE EXTENSION IF NOT EXISTS timescaledb_toolkit;
```

### 5.2 Apache AGE
> Package Install
```sh
sudo apt install postgresql-18-pgvector pgvectorscale-postgresql-18 
sudo apt install postgresql-18-age

sudo -u postgres psql -d database_name

# in psql console
postgres=# CREATE EXTENSION IF NOT EXISTS vector;

postgres=# CREATE EXTENSION IF NOT EXISTS age;
postgres=# LOAD 'age';
postgres=# SET search_path = ag_catalog, "$user", public;
```
> Source Compile (if not packaging e.g. PG18)
```sh
#if needed
#sudo apt install postgresql-client-18 postgresql-doc-18 libpq-dev postgresql-server-dev-18
sudo apt install libreadline-dev zlib1g-dev flex bison
git clone --branch PG18 --single-branch https://github.com/apache/age.git

#in cloned directory
pg_config
make
sudo make install
```

### 5.3 Citus - cloud postgresql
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

### 5.4 SynchDB
```bash
wget https://github.com/Hornetlabs/synchdb/releases/download/vX.X/postgresql-xx-synchdb_xxx_amd64.deb

JAVA_PATH=$(which java)
JRE_HOME_PATH=$(readlink -f ${JAVA_PATH} | sed 's:/bin/java::')
JRE_LIB_PATH=${JRE_HOME_PATH}/lib
echo "$JRE_LIB_PATH" | sudo tee /etc/ld.so.conf.d/java.conf
sudo ldconfig

sudo dpkg -i postgresql-xx-synchdb_xxx_amd64.deb
```

## 6 Install IDE, Editors
```bash
# Visual Studio Code
sudo snap install code --classic

# Android Studio
sudo snap install android-studio --classic
# or install `App Center`

# Zed
curl -f https://zed.dev/install.sh | sh
echo 'export PATH=$HOME/.local/bin:$PATH' >> ~/.bashrc

# for Ubuntu Desktop
cp ~/.local/zed.app/share/applications/zed.desktop ~/.local/share/applications/dev.zed.Zed.desktop
sed -i "s|Icon=zed|Icon=$HOME/.local/zed.app/share/icons/hicolor/512x512/apps/zed.png|g" ~/.local/share/applications/dev.zed.Zed.desktop
sed -i "s|Exec=zed|Exec=$HOME/.local/zed.app/libexec/zed-editor|g" ~/.local/share/applications/dev.zed.Zed.desktop
```

## 7 SDK
### 7.1 Android SDK
> Use `Android Studio` 
> After install SDK, you must install `Android SDK Command-Line Tools`
> .bashrc
```bash
export ANDROID_HOME=/android-sdk/path
export PATH=$ANDROID_HOME/platform-tools:$PATH
```

### 7.2 Flutter SDK
```bash
sudo apt install curl git unzip xz-utils zip libglu1-mesa
sudo apt install libc6:amd64 libstdc++6:amd64 lib32z1 libbz2-1.0:amd64

# download flutter sdk archive
tar -xf /download/path/flutter_linux_x.xx.x-stable.tar.xz -C /parent_path/to/install/
# add flutter/bin path to $PATH

# add plugins or extensions for each IDE,Editor

# check install and dependencies
flutter doctor

# for Android Toolchain Fix
flutter config --android-sdk /your/android/sdk/installed/path

flutter doctor
flutter doctor --android-licenses

# for Linux Toolchain Fix 
## ex) Ubuntu Desktop
sudo apt install clang cmake ninja-build pkg-config mesa-utils libgtk-3-dev

flutter doctor
```
## 8 Podman
### 8.1 Install
> ppa : https://software.opensuse.org/download/package?package=podman&project=home%3Aalvistack
```bash
sudo apt install uidmap slirp4netns
sudo apt install podman
sudo mount --make-shared /
sudo loginctl enable-linger $USER
```
> Using Homebrew
```bash
sudo apt install uidmap slirp4netns

brew install podman

sudo mount --make-shared /

sudo loginctl enable-linger $USER

# fix generators
sudo ln -s /home/linuxbrew/.linuxbrew/opt/podman/libexec/podman/quadlet /usr/lib/systemd/user-generators/podman-user-generator
sudo ln -s /home/linuxbrew/.linuxbrew/opt/podman/libexec/podman/quadlet /usr/lib/systemd/system-generators/podman-system-generator

# fix some utilities
sudo ln -s $(which conmon) /usr/local/bin/conmon
sudo ln -s $(which pasta) /usr/local/bin/pasta
```
> if wsl, /etc/wsl.conf
```ini
[boot]
...
command = "mount --make-shared /"
...
```
### 8.2 Valkey
```bash
podman run -d --name valkey --network host valkey/valkey valkey-server --user valkey on +@all '>valkey' --user default off
```
> Podman Quadlet : 
```ini
[Unit]
Description=Valkey Server
After=local-fs.target
Wants=network-online.target

[Container]
Image=valkey/valkey
ContainerName=valkey
Network=host
Exec=valkey-server --user valkey on +@all '>valkey' --user default off

[Service]
Restart=always
TimeoutStartSec=120
Environment=PATH=/usr/local/bin:/usr/bin:/bin

[Install]
WantedBy=default.target

```