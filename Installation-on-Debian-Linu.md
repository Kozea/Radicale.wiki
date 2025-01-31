# Debian 12

## Debian 12 "usermode"

### Preparation

Install `pipx`

```
# as root user
apt-get install pipx
```

### Install 

```
# as normal user
pipx install https://github.com/Kozea/Radicale/archive/master.tar.gz
pipx ensurepath
```

### Run

```
# as normal user
pipx run radicale --logging-level info --storage-filesystem-folder=~/.var/lib/radicale/collections
```
