# Prerequisites

`root` access is presumed.

## Software

Ensure Python, pip, PostgreSQL and Graphviz are installed and/or upgraded.

```sh
# apt install python3.11-full
apt install python3-pip -y
pip install --upgrade pip
apt install postgresql -y
apt install graphviz -y
```

## Configuration

Enable non-`root` users to open HTTP ports.

```sh
sysctl -w net.ipv4.ip_unprivileged_port_start=80
```

# Create another user

Create the `server` user.

```sh
# Linux user
adduser server --disabled-password --gecos ""

# PostgreSQL user
sudo -u postgres createuser server --superuser
```
Enable SSH for this user as well.

```sh
mkdir /home/server/.ssh
cd /home/server/.ssh
cp /root/.ssh/authorized_keys authorized_keys
chown server authorized_keys
```

You can now log out and reconnect using SSH directly to the `server` user.

# Build

## Repository

Clone the repository and set up the environment.

```sh
git clone https://github.com/mihnea-mihai/etyviz
cd etyviz
pip install -r requirements.txt
pip install -e .
```

## Database

Download the dump and restore the database.

```sh
rm etyviz.dump
wget https://github.com/mihnea-mihai/etyviz/releases/latest/download/etyviz.dump
pg_restore etyviz.dump --dbname=postgres --create --clean --if-exists --no-owner --verbose
```

## Open the server

```sh
python3 -m app
```


sysctl -w net.ipv4.ip_unprivileged_port_start=80