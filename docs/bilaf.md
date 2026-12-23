# bilaf

bilaf validates Docker Compose files for services that `depends_on` another service without a health condition.

## Why
Plain `depends_on` only waits for the container to start, not for the database to accept connections. The app then crashes on boot and restarts in a loop. Using `condition: service_healthy` fixes the start order.

## Install
```sh
pip install bilaf
```

## Usage
```sh
bilaf compose.yaml
bilaf -f docker-compose.yml -f docker-compose.dev.yml
```
```python
import bilaf

report = bilaf.start_order("compose.yaml")
if report.findings:
    raise SystemExit(report.summary())
```
When bilaf detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
Here is one finding from `bilaf compose.yaml` on a project that has the mistake:
```
compose.yaml:18  service "api" depends_on "db" without condition; db has a healthcheck you could use
```

## Options
| Flag | What it does |
|---|---|
| `-f FILE` | compose file to merge, repeatable |
| `--require-healthcheck` | flag dependencies whose target has no healthcheck |
| `--json` | emit JSON |

## In CI
Point bilaf at a single file while editing, or at the repository root in CI to audit everything at once. A first run of bilaf on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
- name: bilaf
  run: bilaf compose.yaml
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.bilaf]`, so local runs and CI use the same settings.
```toml
[tool.bilaf]
f = "docker-compose.yml"
require_healthcheck = true
json = true
```

## Limits
Merging follows Compose v2 rules for the files you list. Profiles are all treated as active.
