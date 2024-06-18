# Development
 
(TODO)

# Testing

## Preparation

### Installation of test frameworks

* Fedora / Enterprise Linux

```
dnf install python3-pytest python-tox python-typeguard python-flake8
```
(TODO: other OS/distributions)

## Execution

Run in main source directory

### Syntax check

```
flake8
```

### Complete test suite

Note: in case of strange errors add option `-r` for recreation of environment
```
tox
```

(more coming next)