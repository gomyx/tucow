# delif

delif reports Terraform variables declared but never referenced.

## Why
Unused variables accumulate after refactors and keep appearing in tfvars files, which makes reviewers believe a setting still matters.

## Install
```sh
pip install ./delif
```

## Usage
```sh
delif infra/
delif --module modules/network
```
```python
from delif import unused_variables
print(unused_variables('infra/'))
```
The command exits with 0 when nothing is found, 1 when there are findings and 2 when input cannot be read.

## Example
A typical finding looks like this:
```
variables.tf:31  variable "legacy_subnet_ids" is never referenced
```

## Options
| Flag | Function |
|---|---|
| `--module DIR` | check one module |
| `--include-outputs` | also flag outputs nobody consumes |
| `--json` | machine-readable report |

References inside templatefile() calls are followed when the template path is a literal.

## Limits
Variables used only through dynamic blocks with computed names cannot be resolved and are reported as unknown.
