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

Create the `.ssh` folder and copy `root`s configuration for `etyviz` as well.

```sh
mkdir .ssh
sudo cat /root/.ssh/authorized_keys > .ssh/authorized_keys
```

You can now log out and reconnect using SSH directly to the `etyviz` user.

# Clone the repository

```sh
git clone https://github.com/mihnea-mihai/etyviz
```

Python 3.11