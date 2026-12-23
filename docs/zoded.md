# zoded

zoded is a linter that detects OpenTofu and Terraform `data` sources read on every plan that could be locals.

## Why
Data sources that look up static values add API calls and slow down every plan. Some, like `aws_caller_identity`, appear in dozens of modules. The tool lists repeated lookups that could be shared.

## Install
```sh
pip install zoded
```

## Usage
```sh
zoded .
zoded --min 3 modules/
```
```python
import zoded

report = zoded.repeated_data_sources(".")
if report.findings:
    raise SystemExit(report.summary())
```
zoded returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
A run of `zoded .` that catches the mistake shows:
```
data source aws_region.current read in 14 modules; pass it in as a variable instead
```

## Options
| Flag | What it does |
|---|---|
| `--min N` | only report sources repeated at least N times |
| `--json` | output findings as JSON |
| `--types LIST` | data source types to consider |

## In CI
zoded is quick enough to run on every push, and it only reads files, so it never changes what it audits. zoded needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
zoded:
  stage: test
  script:
    - zoded .
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.zoded]`, so local runs and CI use the same settings.
```toml
[tool.zoded]
min = 3
json = true
```

## Limits
It cannot measure real plan time. Some lookups are needed per module, so treat the list as advice.
