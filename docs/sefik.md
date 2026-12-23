# sefik

sefik is a linter that checks Rust crates for `unwrap()` and `expect()` in library code paths.

## Why
A panic in a library crate takes down the caller's whole program. Unwraps are fine in tests and examples but not in public APIs. The check lists them by module.

## Install
```sh
cargo install --locked sefik
```

## Usage
```sh
sefik .
sefik --allow-expect src/
```
```rust
let findings = sefik::library_unwraps("src")?;
for f in &findings {
    eprintln!("{}:{} {}", f.path, f.line, f.message);
}
```
sefik returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
Running `sefik .` on a tree with this mistake prints a line like:
```
src/parser/mod.rs:88  .unwrap() on Result in pub fn parse_header
```

## Options
| Flag | What it does |
|---|---|
| `--allow-expect` | accept expect with a message |
| `--json` | output findings as JSON |
| `--bins` | also check binary crates |

## In CI
Because it only parses the files, sefik gives the same answer on a laptop and on a build server. Most teams run sefik as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
sefik:
  stage: test
  script:
    - sefik .
```

## Configuration
Defaults can live in a `.sefik.toml` file at the repository root, which sefik reads before parsing flags.
```toml
allow_expect = true
json = true
bins = true
```

## Limits
Test modules and examples are skipped. Macros that expand to unwrap are not seen.
