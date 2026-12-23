# digon

digon checks HTML pages for `<img>` elements without `width` and `height`, which cause layout shift.

## Why
Without dimensions, the browser cannot reserve space and content jumps as images load. That hurts readability and Core Web Vitals scores. The check lists each image and suggests sizes from the file.

## Install
```sh
pipx install digon
```

## Usage
```sh
digon dist/
digon --assets dist/img dist/
```
```python
from digon import missing_dimensions

for f in missing_dimensions("dist"):
    print(f"{f.path}:{f.line} {f.message}")
```
Problems make digon exit with 1, and the summary line at the end counts them by rule. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Running `digon dist/` on a tree with this mistake prints a line like:
```
dist/index.html:77  <img src="/img/hero.jpg"> has no width/height (file is 1600x900)
```

## Options
| Flag | What it does |
|---|---|
| `--assets DIR` | read image sizes from here |
| `--json` | output findings as JSON |
| `--css-ok` | accept images sized with aspect-ratio in CSS |

## In CI
Running digon in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. A first run of digon on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
- repo: local
  hooks:
    - id: digon
      name: digon
      entry: digon dist/
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.digon]`, so local runs and CI use the same settings.
```toml
[tool.digon]
assets = "dist/img"
json = true
css_ok = true
```

## Limits
CSS rules are not evaluated unless --css-ok is set.
