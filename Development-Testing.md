# Development
 
(TODO)

# Testing

## Preparation

### Installation of test frameworks

* Fedora / Enterprise Linux

```bash
dnf install python3-pytest python-tox python-typeguard python-flake8
```
(TODO: other OS/distributions)

## Execution

Run in main source directory

### Directory Cleanup (optional)

Note: will remove everything untracked, even ignored

```bash
git clean -fdx
```

### Syntax check

```bash
flake8
```

### Complete test suite

Note: in case of strange errors add option `-r` for recreation of environment

```bash
tox
```

(more coming next)