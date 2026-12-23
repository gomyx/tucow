# nuveb

nuveb checks Python packages for `requires-python` ranges that disagree with the syntax used in the code.

## Why
A package that says `>=3.8` but uses `match` statements breaks on install for older Pythons. Users get a syntax error deep in an import. The check finds the newest feature each file needs.

## Install
```sh
python -m pip install --user nuveb
```

## Usage
```sh
nuveb src/ --pyproject pyproject.toml
nuveb .
```
```python
from pathlib import Path
from nuveb import min_version_gaps

problems = list(min_version_gaps(Path("src")))
print(len(problems), "problems")
```
When nuveb detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
A run of `nuveb src/ --pyproject pyproject.toml` that catches the mistake shows:
```
src/mylib/routing.py:44  match statement needs 3.10; requires-python says >=3.8
```

## Options
| Flag | What it does |
|---|---|
| `--pyproject FILE` | where requires-python is set |
| `--json` | output findings as JSON |
| `--stdlib` | also check for standard library APIs added later |

## In CI
nuveb is quick enough to run on every push, and it only reads files, so it never changes what it audits. nuveb works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
- repo: local
  hooks:
    - id: nuveb
      name: nuveb
      entry: nuveb src/ --pyproject pyproject.toml
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.nuveb]`, so local runs and CI use the same settings.
```toml
[tool.nuveb]
pyproject = "pyproject.toml"
json = true
stdlib = true
```

## Limits
It detects syntax and common library additions, not every behaviour change.
