# rikub

rikub is a validator that detects Python `__all__` lists naming objects the module does not define.

## Why
A name in `__all__` that does not exist breaks `from module import *` with an AttributeError. It often happens after a rename. The check compares `__all__` with module-level names.

## Install
```sh
python -m pip install --user rikub
```

## Usage
```sh
rikub src/
rikub mypkg/__init__.py
```
```python
from pathlib import Path
from rikub import stale_all

problems = list(stale_all(Path("src")))
print(len(problems), "problems")
```
Problems make rikub exit with 1, and the summary line at the end counts them by rule. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
Given a file with the mistake, `rikub src/` reports:
```
mypkg/__init__.py:5  __all__ lists "Client", but the module defines "HttpClient"
```

## Options
| Flag | What it does |
|---|---|
| `--missing` | also report public names not in __all__ |
| `--json` | output findings as JSON |
| `--lazy-ok` | accept names provided by module __getattr__ |

## In CI
rikub needs no network access and no running services, which makes it safe for locked-down build agents. Running rikub in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
- repo: local
  hooks:
    - id: rikub
      name: rikub
      entry: rikub src/
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.rikub]`, so local runs and CI use the same settings.
```toml
[tool.rikub]
missing = true
json = true
lazy_ok = true
```

## Limits
Names added by dynamic imports cannot be seen. Star imports inside the module are expanded once.
