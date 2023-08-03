# Create the user

Assuming you initially log into the `root` user, it is recommended to create a separate user for the rest of the steps.

## Initialise

Create the `etyviz` user. Provide a password in the prompt. Then make it an administrator.

```sh
adduser etyviz --gecos ""
adduser etyviz sudo
```

## Enable SSH

Switch to the newly created user

```sh
su etyviz --login
```

Create the `.ssh` folder and copy `root`'s configuration for `etyviz` as well.

```sh
mkdir .ssh
sudo cat /root/.ssh/authorized_keys > .ssh/authorized_keys
```

You can now log out and reconnect using SSH directly to the `etyviz` user.

# Clone the repository

```sh
git clone https://github.com/mihnea-mihai/etyviz
cd etyviz
cd sql
mkdir dump
cd dump
wget https://github.com/mihnea-mihai/etyviz/releases/latest/download/etyviz.dump
```


# Postgres
sudo apt install postgresql
sudo apt install postgresql-client-common
sudo -u postgres createuser etyviz --superuser


pg_restore 
createdb
pg_restore etyviz.dump --dbname=etyviz --create --clean --if-exists --no-owner
pg_restore etyviz.dump --dbname=postgres --create --clean --if-exists --no-owner --verbose

etyviz@etyviz:~/etyviz$ python3 -m venv .venv
etyviz@etyviz:~/etyviz$ source .venv/bin/activate
(.venv) etyviz@etyviz:~/etyviz$ pip install -r requirements.txt
pip install -e .


sudo apt install nginx
sudo systemctl enable nginx


sudo apt install graphviz