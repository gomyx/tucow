# rebed

rebed checks Helm charts for labels in `spec.selector` that change between chart versions.

## Why
Deployment selectors are immutable, so a chart that adds a label to the selector fails on upgrade. Users see a vague "field is immutable" error. Comparing selectors between two chart versions catches it before release.

## Install
```sh
npm install -g rebed
```

## Usage
```sh
rebed charts/api --against v1.8.0
rebed charts/api --against-dir ../old-chart
```
```javascript
import { selectorDrift } from "rebed";

const report = await selectorDrift("charts/api");
process.exitCode = report.findings.length ? 1 : 0;
```
When rebed detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
Running `rebed charts/api --against v1.8.0` on a tree with this mistake prints a line like:
```
Deployment api: spec.selector.matchLabels adds "app.kubernetes.io/version"; upgrade will fail
```

## Options
| Flag | What it does |
|---|---|
| `--against REF` | git ref of the previous chart version |
| `--against-dir DIR` | previous chart unpacked on disk |
| `--json` | output findings as JSON |

## In CI
rebed needs no network access and no running services, which makes it safe for locked-down build agents. Running rebed in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
- name: rebed
  run: rebed charts/api --against v1.8.0
```

## Configuration
Defaults can live in a `.rebedrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "against": "v1.8.0",
  "against_dir": "../old-chart",
  "json": true
}
```

## Limits
Selectors built from release names are compared with a fixed sample name. StatefulSets and DaemonSets are checked too.
