# lusep

lusep flags Python requirements files that pin a package twice with different versions.

## Why
pip resolves duplicate pins by its own rules and the losing pin is silently ignored, which hides the version the team thinks it is running.

## Install
```sh
pip install ./lusep
```

## Usage
```sh
lusep requirements.txt
lusep -r requirements/*.txt
```
```python
from lusep import duplicates
for name, pins in duplicates('requirements.txt').items():
    print(name, pins)
```
The command exits with 0 when nothing is found, 1 when there are findings and 2 when input cannot be read.

## Example
A typical finding looks like this:
```
requests  pinned twice: ==2.31.0 (requirements.txt:3), ==2.32.3 (requirements/dev.txt:8)
```

## Options
| Flag | Function |
|---|---|
| `-r FILES` | follow -r includes across several files |
| `--normalize` | treat Foo_Bar and foo-bar as one package |
| `--json` | print findings as JSON |

With includes followed, it also reports conflicts that only appear when base and dev files are combined.
