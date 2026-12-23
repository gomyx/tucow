# zefir

zefir checks Docker Compose files for `environment` values that look like real secrets committed in plain text.

## Why
Compose files live in git, and `POSTGRES_PASSWORD: hunter2` ships with every clone. Env files or secrets blocks keep the values out of the repository. The check flags literal values under secret-looking keys.

## Install
```sh
npm install --save-dev zefir
```

## Usage
```sh
zefir compose.yaml
zefir --keys "*PASSWORD*,*SECRET*" deploy/
```
```javascript
import { literalSecrets } from "zefir";

const report = await literalSecrets("compose.yaml");
process.exitCode = report.findings.length ? 1 : 0;
```
zefir exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
Given a file with the mistake, `zefir compose.yaml` reports:
```
compose.yaml:27  POSTGRES_PASSWORD has a literal value; move it to an env file or secret
```

## Options
| Flag | What it does |
|---|---|
| `--keys GLOBS` | variable names treated as secrets |
| `--allow-placeholders` | accept values like "changeme" in dev files |
| `--json` | output findings as JSON |

## In CI
zefir needs no network access and no running services, which makes it safe for locked-down build agents. zefir is quick enough to run on every push, and it only reads files, so it never changes what it audits.
```yaml
- repo: local
  hooks:
    - id: zefir
      name: zefir
      entry: zefir compose.yaml
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.zefirrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "keys": "*PASSWORD*,*SECRET*",
  "allow_placeholders": true,
  "json": true
}
```

## Limits
Values pulled from variables are not flagged. It does not scan referenced env files.
