# tomef

tomef checks Python code for `open()` calls in text mode without an `encoding` argument.

## Why
The default encoding depends on the platform, so a file written on Linux may not read on Windows. Python 3.15 changes the default, which will change behaviour again. Passing `encoding="utf-8"` makes it fixed.

## Install
```sh
python -m pip install --user tomef
```

## Usage
```sh
tomef src/
tomef --fix lib/
```
```python
from pathlib import Path
from tomef import missing_encoding

problems = list(missing_encoding(Path("src")))
print(len(problems), "problems")
```
tomef returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
A run of `tomef src/` that catches the mistake shows:
```
src/export.py:48  open(path, "w") without encoding; result depends on the locale
```

## Options
| Flag | What it does |
|---|---|
| `--fix` | add encoding="utf-8" |
| `--json` | output findings as JSON |
| `--include-pathlib` | also check Path.read_text and write_text |

## In CI
Running tomef in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. tomef is quick enough to run on every push, and it only reads files, so it never changes what it audits.
```yaml
tomef:
  stage: test
  script:
    - tomef src/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.tomef]`, so local runs and CI use the same settings.
```toml
[tool.tomef]
fix = true
json = true
include_pathlib = true
```

## Limits
Binary mode calls are skipped. Wrappers around open are not traced.
