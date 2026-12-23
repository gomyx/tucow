# visez

visez checks Markdown code fences for missing or wrong language tags.

## Why
Fences without a language get no highlighting and confuse doc tools that run examples. A JSON block tagged as `js` fails stricter tools. The check guesses the content type and compares it with the tag.

## Install
```sh
npm install -g visez
```

## Usage
```sh
visez docs/
visez --require README.md
```
```typescript
import { fenceLanguages } from "visez";

for (const f of await fenceLanguages("docs")) {
  console.warn(f.rule, f.location, f.message);
}
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps visez easy to wire into scripts. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
When `visez docs/` meets this mistake, the report reads:
```
docs/api.md:88  code fence has no language; content looks like JSON
```

## Options
| Flag | What it does |
|---|---|
| `--require` | flag every fence without a language |
| `--json` | output findings as JSON |
| `--aliases FILE` | extra language names to accept |

## In CI
Point visez at a single file while editing, or at the repository root in CI to audit everything at once. Because it only parses the files, visez gives the same answer on a laptop and on a build server.
```yaml
visez:
  stage: test
  script:
    - visez docs/
```

## Configuration
Defaults can live in a `.visezrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "require": true,
  "json": true
}
```

## Limits
Guessing is heuristic for short snippets.
