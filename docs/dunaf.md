# dunaf

dunaf checks MkDocs `nav` entries for pages that do not exist and pages missing from the nav.

## Why
MkDocs warns about missing files but builds anyway, and pages outside the nav are hard to find. Both happen after reorganising docs. The check lists each mismatch.

## Install
```sh
pip install dunaf
```

## Usage
```sh
dunaf mkdocs.yml
dunaf --strict mkdocs.yml
```
```python
from dunaf import nav_mismatch

for f in nav_mismatch("mkdocs.yml"):
    print(f"{f.path}:{f.line} {f.message}")
```
Problems make dunaf exit with 1, and the summary line at the end counts them by rule. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
Given a file with the mistake, `dunaf mkdocs.yml` reports:
```
mkdocs.yml:31  nav entry "guide/old-setup.md" does not exist; docs/guide/install.md is not in nav
```

## Options
| Flag | What it does |
|---|---|
| `--strict` | fail on pages missing from the nav |
| `--json` | output findings as JSON |
| `--exclude GLOB` | pages allowed outside the nav |

## In CI
Running dunaf in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. Point dunaf at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
- repo: local
  hooks:
    - id: dunaf
      name: dunaf
      entry: dunaf mkdocs.yml
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.dunaf]`, so local runs and CI use the same settings.
```toml
[tool.dunaf]
strict = true
json = true
```

## Limits
Plugins that generate nav entries are not run.
