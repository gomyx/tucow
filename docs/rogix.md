# rogix

rogix checks GitHub Actions workflows that trigger on `pull_request_target` and then check out the pull request's head.

## Why
`pull_request_target` runs with secrets and a write token. Checking out the contributor's code and running it gives that code access to both. This mistake has led to many real supply-chain incidents.

## Install
```sh
npm install --save-dev rogix
```

## Usage
```sh
rogix .github/workflows/
rogix --strict .github/workflows/label.yml
```
```typescript
import { prtCheckout } from "rogix";

for (const f of await prtCheckout(".github/workflows")) {
  console.warn(f.rule, f.location, f.message);
}
```
rogix exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
A run of `rogix .github/workflows/` that catches the mistake shows:
```
label.yml:19  actions/checkout with ref: github.event.pull_request.head.sha under pull_request_target
```

## Options
| Flag | What it does |
|---|---|
| `--strict` | also flag any build or install step after checkout |
| `--allow-job NAME` | skip a job you have reviewed by hand |
| `--format github` | print annotations for the Actions log |

## In CI
A first run of rogix on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear. rogix works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
- name: rogix
  run: rogix .github/workflows/
```

## Configuration
Defaults can live in a `.rogixrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "strict": true
}
```

## Limits
It does not follow scripts that fetch the ref by other means. A safe pattern with a separate unprivileged workflow is not detected as safe automatically.
