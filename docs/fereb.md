# fereb

fereb detects XML files whose encoding declaration disagrees with the bytes actually in the file.

## Why
A file declared as `ISO-8859-1` that is really UTF-8 shows mojibake for every accented character. Some parsers fail on the first invalid byte, others replace it silently. The mismatch is easy to make when files pass through editors with different defaults.

## Install
```sh
npm install -g fereb
```

## Usage
```sh
fereb feeds/*.xml
fereb --fix --to utf-8 data/
```
```javascript
import { encodingMismatch } from "fereb";

const report = await encodingMismatch("feeds");
process.exitCode = report.findings.length ? 1 : 0;
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps fereb easy to wire into scripts. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Given a file with the mistake, `fereb feeds/*.xml` reports:
```
feeds/catalog.xml:1  declares encoding="ISO-8859-1" but contains valid UTF-8 sequences at bytes 812, 1406
```

## Options
| Flag | What it does |
|---|---|
| `--fix` | rewrite the declaration to match the detected bytes |
| `--to NAME` | re-encode the file into this encoding |
| `--strict` | treat a missing declaration on non-UTF-8 files as a problem |

## In CI
Because it only parses the files, fereb gives the same answer on a laptop and on a build server. Running fereb in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
- name: fereb
  run: fereb feeds/*.xml
```

## Configuration
Defaults can live in a `.ferebrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "fix": true,
  "to": "utf-8",
  "strict": true
}
```

## Limits
Detection is heuristic for short files with few non-ASCII bytes. UTF-16 without a BOM is reported as unknown.
