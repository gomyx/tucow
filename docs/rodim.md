# rodim

rodim reports Dockerfile RUN steps whose apt-get install is not preceded by apt-get update in the same layer.

## Why
When update and install sit in different RUN lines, the cached update layer goes stale and installs start failing weeks later with 404s from the mirror, usually on a rebuild nobody expected to change anything.

## Install
```sh
pip install ./rodim
```

## Usage
```sh
rodim Dockerfile
rodim --fix Dockerfile > Dockerfile.new
```
```python
from rodim import scan
for f in scan('Dockerfile'):
    print(f.lineno, f.message)
```
The command exits with 0 when nothing is found, 1 when there are findings and 2 when input cannot be read.

## Example
A typical finding looks like this:
```
Dockerfile:12  RUN apt-get install -y curl  no apt-get update in this layer (update is on line 9)
```

## Options
| Flag | Function |
|---|---|
| `--fix` | print a corrected Dockerfile joining update and install |
| `--allow-cache` | ignore stages that copy a lock file first |
| `--strict` | also require --no-install-recommends |

The fixer only joins lines; it never reorders stages, so the diff stays small enough to review.
