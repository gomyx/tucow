# padaz

padaz checks Rust code for `std::sync::Mutex` guards held across `.await` points.

## Why
Holding a std mutex guard across an await can deadlock the executor or block other tasks. The compiler only warns in some cases. The check points at the guard and the await.

## Install
```sh
cargo install --locked padaz
```

## Usage
```sh
padaz src/
padaz --tokio .
```
```rust
let findings = padaz::guard_across_await("src")?;
for f in &findings {
    eprintln!("{}:{} {}", f.path, f.line, f.message);
}
```
Problems make padaz exit with 1, and the summary line at the end counts them by rule. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
When `padaz src/` meets this mistake, the report reads:
```
src/cache.rs:54  MutexGuard "state" held across .await at line 57
```

## Options
| Flag | What it does |
|---|---|
| `--tokio` | suggest tokio::sync::Mutex in messages |
| `--json` | output findings as JSON |
| `--rwlock` | also check RwLock guards |

## In CI
Point padaz at a single file while editing, or at the repository root in CI to audit everything at once. Because it only parses the files, padaz gives the same answer on a laptop and on a build server.
```yaml
padaz:
  stage: test
  script:
    - padaz src/
```

## Configuration
Defaults can live in a `.padaz.toml` file at the repository root, which padaz reads before parsing flags.
```toml
tokio = true
json = true
rwlock = true
```

Each rule in padaz can be switched off on one line with a trailing `padaz: ignore` comment.

## Limits
Guards stored in structs are not traced.
