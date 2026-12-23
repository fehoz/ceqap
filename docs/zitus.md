# zitus

zitus audits log rotation configs in `/etc/logrotate.d` for files that will grow without limit.

## Why
A logrotate entry with a wrong path matches nothing, so the log never rotates. The disk fills up months later. The check expands each pattern and confirms it matches real files.

## Install
```sh
python -m pip install --user zitus
```

## Usage
```sh
zitus /etc/logrotate.d
zitus --root / /etc/logrotate.conf
```
```python
from pathlib import Path
from zitus import dead_rotations

problems = list(dead_rotations(Path("/etc/logrotate.d")))
print(len(problems), "problems")
```
Problems make zitus exit with 1, and the summary line at the end counts them by rule. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
Given a file with the mistake, `zitus /etc/logrotate.d` reports:
```
/etc/logrotate.d/myapp:1  pattern /var/log/my-app/*.log matches no files (found /var/log/myapp/)
```

## Options
| Flag | What it does |
|---|---|
| `--root DIR` | filesystem root for path checks |
| `--json` | output findings as JSON |
| `--size` | also flag entries with no size or time limit |

## In CI
Because it only parses the files, zitus gives the same answer on a laptop and on a build server. Point zitus at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
- repo: local
  hooks:
    - id: zitus
      name: zitus
      entry: zitus /etc/logrotate.d
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.zitus]`, so local runs and CI use the same settings.
```toml
[tool.zitus]
root = "/"
json = true
size = true
```

## Limits
It does not run logrotate and cannot see logs created later.
