# tepaf

tepaf is a linter that checks application log output for lines that are not valid JSON in services that promise structured logs.

## Why
One `fmt.Println` in a JSON-logging service breaks parsers downstream. Log pipelines then drop the line or file it under a parse error. The check reads a log file or stream and lists each bad line.

## Install
```sh
go install github.com/tepaf-dev/tepaf/cmd/tepaf@latest
```

## Usage
```sh
tepaf app.log
tepaf --stdin --max 20
```
```go
findings, err := tepaf.NonJsonLines("app.log")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
tepaf returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Running `tepaf app.log` on a tree with this mistake prints a line like:
```
app.log:4812  line is not JSON: "connecting to db..."
```

## Options
| Flag | What it does |
|---|---|
| `--stdin` | read from standard input |
| `--max N` | stop after N problems |
| `--json` | output findings as JSON |

## In CI
Point tepaf at a single file while editing, or at the repository root in CI to audit everything at once. tepaf works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
tepaf:
  stage: test
  script:
    - tepaf app.log
```

## Configuration
Defaults can live in a `.tepaf.toml` file at the repository root, which tepaf reads before parsing flags.
```toml
stdin = true
max = 20
json = true
```

## Limits
Multi-line stack traces are grouped and reported once.
