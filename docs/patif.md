# patif

patif checks Go HTTP servers created without read or write timeouts.

## Why
`http.ListenAndServe` uses a server with no timeouts at all. Slow clients can hold connections open forever and exhaust resources. Setting ReadHeaderTimeout at least is the minimum.

## Install
```sh
go install github.com/patif-dev/patif/cmd/patif@latest
```

## Usage
```sh
patif ./...
patif ./cmd/api
```
```go
findings, err := patif.ServerTimeouts("./...")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
A non-zero exit from patif means it detected at least one problem, so a CI step fails without extra glue. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
When `patif ./...` meets this mistake, the report reads:
```
cmd/api/main.go:31  http.ListenAndServe uses a server with no ReadHeaderTimeout
```

## Options
| Flag | What it does |
|---|---|
| `--require LIST` | timeout fields that must be set |
| `--json` | output findings as JSON |
| `--clients` | also check http.Client values without Timeout |

## In CI
Point patif at a single file while editing, or at the repository root in CI to audit everything at once. patif is quick enough to run on every push, and it only reads files, so it never changes what it audits.
```yaml
patif:
  stage: test
  script:
    - patif ./...
```

## Configuration
Defaults can live in a `.patif.toml` file at the repository root, which patif reads before parsing flags.
```toml
json = true
clients = true
```

## Limits
Servers built in other packages are traced only through simple returns.
