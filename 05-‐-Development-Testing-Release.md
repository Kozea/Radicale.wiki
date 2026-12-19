# Development

See [CONTRIBUTING.md](https://github.com/Kozea/Radicale/blob/master/CONTRIBUTING.md)

# Github Workflows

What GitHub Actions runs is in [CI and CD](https://github.com/Kozea/Radicale/blob/master/docs/ci.md).

## Issue with "Coveralls.io"

`Error running coveralls: Could not submit coverage: 405 Client Error: Method Not Allowed for url: https://coveralls.io/api/v1/jobs`

Check for announced downtime: https://coveralls.io/ -> restart workflow after external service is up again.

# Testing

## Preparation

### Installation of dependencies

* Fedora / Enterprise Linux

```bash
dnf install python3-ldap3 python3-waitress python3-pam python3-bcrypt python3-argon2-cffi
```

(TODO: other OS/distributions)

### Installation of test frameworks

* Fedora / Enterprise Linux

```bash
## base tests
dnf install python3-pytest python-tox python-typeguard python-flake8 python3-isort python3-mypy
## "integ_test" (required by "chromium_headless_shell")
dnf install mesa-libgbm atk at-spi2-atk libXcomposite libXdamage libXrandr
## "html5validator"
dnf install java-latest-openjdk-headless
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

### Run tests

#### All defined tests

```bash
pytest
```

#### Particular defined test

Option -k <pattern> can be used to select specific sub-tests

Example:

```bash
pytest radicale/tests/test_base.py -k test_overwrite_collection
```

#### Verbose logging

##### logging on debug level

Example:
```
pytest -v --log-cli-level=DEBUG radicale/tests/test_base.py -k test_overwrite_collection
```

##### logging on trace level

```
PYTEST_RADICALE_LOGLEVEL=trace pytest -v --log-cli-level=5 --log-level 5 radicale/tests/test_sharing.py -k test_sharing_api_token_ics_bday
```

### Run "default" test suite

Note: in case of strange errors add option `-r` for recreation of environment

>[!TIP]
> Older versions of tox may require explict add of `-c pyproject.toml`

```bash
tox --fail-fast
```

#### List all defined test suites

>[!Note]
> as of version: _3.9.4_

```bash
default environments:
flake8                       -> Server: test code style
isort                        -> Server: test import sort order
mypy                         -> Server: test static types
py_loglevel_info             -> Server: run 'pytest' with log level 'INFO'
py_radicale_loglevel_info    -> Server: run 'pytest' with radicale on log level 'INFO'
py_radicale_loglevel_trace   -> Server: run 'pytest' with radicale on log level 'TRACE'
py                           -> Server: run 'pytest'
integ_test                   -> Server+WebUI: run 'playwright' integration tests (with 'chromium', may require additional system libs, check with 'ldd `find .tox/ -name chrome-headless-shell` | grep found')
caldav_compat_test           -> Server: run caldav compatibility tests
html5validator               -> WebUI: validate HTML (requires 'java', e.g. 'java-latest-openjdk-headless')

additional environments:
py_coverage                  -> Server: run 'pytest' (incl. coverage report)
py_minimal                   -> Server: run 'pytest' (without extra modules)
py_radicale_loglevel_warning -> Server: run 'pytest' with radicale on log level 'WARNING'
py_filesystem_vfat           -> Server: run 'pytest' with collection storage filesystem 'vfat' (on Linux)
py_filesystem_vfat_utf8      -> Server: run 'pytest' with collection storage filesystem 'vfat+utf8' (on Linux)
py_filesystem_hfsplus        -> Server: run 'pytest' with collection storage filesystem 'hfsplus' (on Linux)
py_filesystem_ntfs           -> Server: run 'pytest' with collection storage filesystem 'ntfs' (on Linux)
js                           -> WebUI: validate JavaScript
```

#### Select only test particular test suite

```bash
tox -e flake8
tox -e isort
tox -e mypy
tox -e py
tox -e integ_test
tox -e html5validator
```

or combine some in one run

```bash
tox --fail-fast -e flake8,isort,mypy
```

#### Additional defined test suites

Example:

```bash
tox -c pyproject.toml -e js  # >= 3.8.2
```

Or run predefined sets (by using labels)

>[!Note]
> introduced with _3.9.3_, as of version: _3.9.4_:

```bash
# example for minimum tests (>= 3.9.4)
tox --fail-fast -m min
# example for all tests
tox --fail-fast -m all
# example for all extra tests
tox --fail-fast -m extra
# example for all file system related tests (requires sudo)
tox --fail-fast -m fs
# other examples
tox --fail-fast -m caldav
tox --fail-fast -m web
```

>[!TIP]
> All configured labels can be dumped using
> 
> ```bash
> tox config -e ALL -k labels
> ```

### Hints

#### Run tests on a different mounted file system

```bash
## Example for running test on a mounted VFAT system on Linux
TEMP=/srv/vfat-coll/ pytest ...
```
#### Run a specific test with tox

(_>= 3.9.4_)

```bash
## Example
tox -e py_filesystem_hfsplus -- radicale/tests/test_cov_sharing.py -k test_api_update_delete_toggle_results -vv --log-cli-level=5 --log-level 5
```

## Test coverage

-> [Wiki/Code-Test-Coverage](https://github.com/Kozea/Radicale/wiki/06-%E2%80%90-Code-Test-Coverage)

# Release

The release steps are in [docs/release.md](https://github.com/Kozea/Radicale/blob/master/docs/release.md).
