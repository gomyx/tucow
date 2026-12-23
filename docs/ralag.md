# ralag

ralag is a validator that detects log lines whose level does not match the message, such as errors logged as info.

## Why
Alert rules key on the level field. An exception logged at info never pages anyone. The check flags info and debug lines that contain stack traces or words like "failed".

## Install
```sh
go install codeberg.org/ralag/ralag@latest
```

## Usage
```sh
ralag app.log
ralag --words failed,exception,panic service.log
```
```go
findings, err := ralag.LevelMismatch("app.log")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps ralag easy to wire into scripts. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Given a file with the mistake, `ralag app.log` reports:
```
app.log:9921  level=info with stack trace "Traceback (most recent call last)"
```

## Options
| Flag | What it does |
|---|---|
| `--words LIST` | words that suggest an error |
| `--json` | output findings as JSON |
| `--format NAME` | logfmt or json input |

## In CI
ralag is quick enough to run on every push, and it only reads files, so it never changes what it audits. Most teams run ralag as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- repo: local
  hooks:
    - id: ralag
      name: ralag
      entry: ralag app.log
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.ralag.toml` file at the repository root, which ralag reads before parsing flags.
```toml
words = "failed,exception,panic"
json = true
```

## Limits
It is a heuristic and produces some noise on messages like "retry failed, trying again".
