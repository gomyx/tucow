# zagif

zagif checks `.npmrc` and `.yarnrc.yml` files for registry settings that point at plain http.

## Why
A registry URL with `http://` lets anyone on the network swap a package in transit. The setting usually comes from an old internal mirror or a copied snippet. The check lists every insecure registry and scope override.

## Install
```sh
pnpm add -D zagif
```

## Usage
```sh
zagif .npmrc
zagif --home --project .
```
```typescript
import { insecureRegistries } from "zagif";

for (const f of await insecureRegistries(".")) {
  console.warn(f.rule, f.location, f.message);
}
```
zagif exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
A run of `zagif .npmrc` that catches the mistake shows:
```
.npmrc:2  @acme:registry=http://npm.acme.internal/ uses plain http
```

## Options
| Flag | What it does |
|---|---|
| `--home` | also read the user-level config in $HOME |
| `--allow HOST` | accept a host that is only reachable on a trusted network |
| `--json` | machine-readable report |

## In CI
zagif works well as one step among other linters, because it checks a single thing and says exactly where. zagif needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
- name: zagif
  run: zagif .npmrc
```

## Configuration
Defaults can live in a `.zagifrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "home": true,
  "json": true
}
```

## Limits
It does not test whether the registry actually serves https. Environment variable overrides are not read.
