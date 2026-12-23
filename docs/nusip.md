# nusip

nusip checks Ansible roles for handlers that are notified by a name no handler has.

## Why
A notify with a typo is silently ignored, so the service never restarts after a config change. The new config then waits for the next reboot. Matching notify names with handlers fixes that.

## Install
```sh
go install codeberg.org/nusip/nusip@latest
```

## Usage
```sh
nusip roles/
nusip site.yml
```
```go
findings, err := nusip.MissingHandlers("roles")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps nusip easy to wire into scripts. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
When `nusip roles/` meets this mistake, the report reads:
```
roles/nginx/tasks/main.yml:22  notify "restart ngnix" has no matching handler
```

## Options
| Flag | What it does |
|---|---|
| `--listen` | also match handlers by their listen names |
| `--json` | output findings as JSON |
| `--unused` | report handlers nothing notifies |

## In CI
nusip is quick enough to run on every push, and it only reads files, so it never changes what it audits. Most teams run nusip as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
nusip:
  stage: test
  script:
    - nusip roles/
```

## Configuration
Defaults can live in a `.nusip.toml` file at the repository root, which nusip reads before parsing flags.
```toml
listen = true
json = true
unused = true
```

## Limits
Handlers from included roles are found only when paths are local. Dynamic notify names are skipped.
