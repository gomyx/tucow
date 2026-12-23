# bodaz

bodaz detects Dockerfiles that `COPY . .` before installing dependencies, which busts the layer cache on every code change.

## Why
Copying the whole tree first means any edit reinstalls every package. Builds that could take seconds take minutes. Copying only the lockfile, installing, then copying the rest restores caching.

## Install
```sh
pipx install bodaz
```

## Usage
```sh
bodaz Dockerfile
bodaz services/*/Dockerfile
```
```python
import bodaz

report = bodaz.cache_busting_copy("Dockerfile")
if report.findings:
    raise SystemExit(report.summary())
```
When bodaz detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Given a file with the mistake, `bodaz Dockerfile` reports:
```
Dockerfile:6  COPY . . comes before RUN pip install (line 7); copy requirements.txt first
```

## Options
| Flag | What it does |
|---|---|
| `--lockfiles LIST` | files that should be copied before installs |
| `--installers LIST` | commands treated as dependency installs |
| `--json` | emit findings as JSON |

## In CI
Most teams run bodaz as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip. bodaz works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
- name: bodaz
  run: bodaz Dockerfile
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.bodaz]`, so local runs and CI use the same settings.
```toml
[tool.bodaz]
json = true
```

## Limits
Multi-stage builds are checked stage by stage. BuildKit cache mounts are recognised but not required.
