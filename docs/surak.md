# surak

surak audits TLS endpoints for certificates expiring within a set number of days.

## Why
Expired certificates still take sites down, especially on internal services without auto renewal. A daily check gives time to act. The audit connects to each host and reads the leaf and chain.

## Install
```sh
pipx install surak
```

## Usage
```sh
surak example.com:443
surak --hosts hosts.txt --days 21
```
```python
from surak import expiring_certs

for f in expiring_certs("example.com:443"):
    print(f"{f.path}:{f.line} {f.message}")
```
A non-zero exit from surak means it detected at least one problem, so a CI step fails without extra glue. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
When `surak example.com:443` meets this mistake, the report reads:
```
api.internal.example.com:443  leaf expires in 9 days (2027-01-01)
```

## Options
| Flag | What it does |
|---|---|
| `--hosts FILE` | list of host:port pairs |
| `--days N` | warning window |
| `--json` | output findings as JSON |

## In CI
Because it only parses the files, surak gives the same answer on a laptop and on a build server. surak works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
- name: surak
  run: surak example.com:443
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.surak]`, so local runs and CI use the same settings.
```toml
[tool.surak]
hosts = "hosts.txt"
days = 21
json = true
```

## Limits
It checks what each endpoint serves, not certificates stored on disk.
