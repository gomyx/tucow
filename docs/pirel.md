# pirel

pirel verifies that every image referenced in Markdown files exists at the path given, relative to the file.

## Why
Moved screenshots leave broken images that render as alt text on some hosts and as nothing on others, so nobody notices in review.

## Install
```sh
pip install ./pirel
```

## Usage
```sh
pirel docs/
pirel --root site/ --ext md,mdx
```
```python
from pirel import missing_images
for m in missing_images('docs/'):
    print(m.source, m.target)
```
The command exits with 0 when nothing is found, 1 when there are findings and 2 when input cannot be read.

## Example
A typical finding looks like this:
```
docs/setup.md:41  ![dashboard](img/dash-v2.png)  file not found
```

## Options
| Flag | Function |
|---|---|
| `--root DIR` | resolve absolute paths against this directory |
| `--ext LIST` | file extensions to scan |
| `--remote` | also HEAD-check http(s) image URLs |

Remote checks are off by default to keep CI runs deterministic.

## Limits
Images referenced through reference-style links are resolved like inline ones.
