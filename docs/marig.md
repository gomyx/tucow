# marig

marig is a linter that detects Terraform `aws_security_group` rules open to `0.0.0.0/0` on ports other than 80 and 443.

## Why
Open SSH, database and admin ports are a common way into cloud accounts. Rules are often opened for a quick test and never closed. Flagging them in code review is far easier than finding them later.

## Install
```sh
cargo install --locked marig
```

## Usage
```sh
marig .
marig --allow-ports 80,443,25 infra/
```
```rust
let findings = marig::open_ingress(".")?;
for f in &findings {
    eprintln!("{}:{} {}", f.path, f.line, f.message);
}
```
Problems make marig exit with 1, and the summary line at the end counts them by rule. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
Given a file with the mistake, `marig .` reports:
```
security.tf:41  ingress from 0.0.0.0/0 on port 22 (aws_security_group.bastion)
```

## Options
| Flag | What it does |
|---|---|
| `--allow-ports LIST` | ports allowed to be public |
| `--ipv6` | also check ::/0 |
| `--json` | output findings as JSON |

## In CI
Running marig in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. marig works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
- name: marig
  run: marig .
```

## Configuration
Defaults can live in a `.marig.toml` file at the repository root, which marig reads before parsing flags.
```toml
allow_ports = "80,443,25"
ipv6 = true
json = true
```

## Limits
CIDRs built from variables are checked only when a default is given. Network ACLs are not covered.
