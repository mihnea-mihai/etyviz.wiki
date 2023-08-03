```sh
# apt install python3.11-full
apt install python3-pip -y
pip install --upgrade pip
apt install postgresql -y
apt install graphviz -y

# Linux user
adduser server --disabled-password --gecos ""

# PostgreSQL user
sudo -u postgres createuser server --superuser

mkdir /home/server/.ssh
cd /home/server/.ssh
cp /root/.ssh/authorized_keys authorized_keys
chown server authorized_keys
```

```sh
git clone https://github.com/mihnea-mihai/etyviz
wget https://github.com/mihnea-mihai/etyviz/releases/latest/download/etyviz.dump

pip install -r requirements
pip install -e .
```