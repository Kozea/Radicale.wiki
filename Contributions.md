# Code Contributions

Feel free to contribute fixes/extensions by PR, the are welcome!

In case of bigger changes, please start a discussion first.

In any case, before submitting a PR, please run test locally to validate your PR

## Syntax/Code Test

### Run "flake8"

```
flake8
...
```

### Run "isort"

```
isort --check --diff .
...
```

### Run "pytest"

```
python3 setup.py build || exit 1
python3 setup.py install --root dist || exit 1
pytest
...
```

The output should only show "passed" and "warnings"