# raton

raton is a validator that detects `go.sum` files missing hashes for modules listed in `go.mod`.

## Why
A missing hash makes `go build` fail with "missing go.sum entry" on a clean machine. It often happens after editing go.mod by hand. The check runs offline and lists each missing entry.

## Install
```sh
go install github.com/raton-dev/raton/cmd/raton@latest
```

## Usage
```sh
raton .
raton --workspace
```
```go
findings, err := raton.MissingSums(".")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
When raton detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
A run of `raton .` that catches the mistake shows:
```
go.mod requires golang.org/x/text v0.14.0 but go.sum has no h1: line for it
```

## Options
| Flag | What it does |
|---|---|
| `--workspace` | check every module in go.work |
| `--json` | output findings as JSON |
| `--extra` | also list go.sum lines nothing needs |

## In CI
raton works well as one step among other linters, because it checks a single thing and says exactly where. Point raton at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
raton:
  stage: test
  script:
    - raton .
```

## Configuration
Defaults can live in a `.raton.toml` file at the repository root, which raton reads before parsing flags.
```toml
workspace = true
json = true
extra = true
```

## Limits
It does not verify the hashes against the checksum database.
