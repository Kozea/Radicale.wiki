# Usermode

## Debian/Ubuntu

### Preparation

Install `pipx`

```
# as root user
apt-get install pipx
```

### Installation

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

# Systemwide

Unfortunatly LTS versions stay on old version for unknown reason and **cannot be recommended to use as underlying OS for such purpose**.

Recommendation: use Enterprise Linux instead -> https://github.com/Kozea/Radicale/wiki/Installing-on-Enterprise-Linux---Fedora

See also
  * https://github.com/Kozea/Radicale/discussions/1686
  * https://github.com/Kozea/Radicale/discussions/2072

## Packages

### Ubuntu

See also
* https://packages.ubuntu.com/search?keywords=radicale

### Debian

See also
* https://packages.debian.org/radicale

## Installation

```
# as root user
apt-get install radicale
```
