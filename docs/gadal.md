# gadal

gadal checks GitHub Actions workflows for `actions/cache` steps whose key never changes.

## Why
A cache key like `deps-${{ runner.os }}` hits forever once created. New dependencies are never stored and the cache drifts away from the lockfile. Including `hashFiles` of the lockfile keeps it fresh.

## Install
```sh
go install github.com/gadal-dev/gadal/cmd/gadal@latest
```

## Usage
```sh
gadal .github/workflows
gadal --lockfiles go.sum,Cargo.lock .github/workflows/ci.yml
```
```go
findings, err := gadal.StaticCacheKeys(".github/workflows")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
A non-zero exit from gadal means it detected at least one problem, so a CI step fails without extra glue. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Here is one finding from `gadal .github/workflows` on a project that has the mistake:
```
ci.yml:28  cache key "deps-${{ runner.os }}" has no hashFiles(); it will never refresh
```

## Options
| Flag | What it does |
|---|---|
| `--lockfiles LIST` | files expected inside hashFiles() |
| `--restore-keys` | also check restore-keys prefixes |
| `--json` | machine-readable output |

## In CI
Most teams run gadal as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip. Point gadal at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
gadal:
  stage: test
  script:
    - gadal .github/workflows
```

## Configuration
Defaults can live in a `.gadal.toml` file at the repository root, which gadal reads before parsing flags.
```toml
lockfiles = "go.sum,Cargo.lock"
restore_keys = true
json = true
```

## Limits
Setup actions with built-in caching are not inspected. Keys from step outputs are assumed to change.
