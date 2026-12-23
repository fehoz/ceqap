# pekur

pekur is a linter that detects pre-commit configs pinned to branch names instead of tags or commit hashes.

## Why
`rev: main` makes every hook install pick up whatever is on that branch. Two developers end up running different versions of the same linter. Pinned revisions make the setup repeatable.

## Install
```sh
pip install pekur
```

## Usage
```sh
pekur .pre-commit-config.yaml
pekur --require-sha .pre-commit-config.yaml
```
```python
from pathlib import Path
from pekur import floating_revs

problems = list(floating_revs(Path(".pre-commit-config.yaml")))
print(len(problems), "problems")
```
A non-zero exit from pekur means it detected at least one problem, so a CI step fails without extra glue. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Given a file with the mistake, `pekur .pre-commit-config.yaml` reports:
```
.pre-commit-config.yaml:9  repo https://github.com/psf/black uses rev: main
```

## Options
| Flag | What it does |
|---|---|
| `--require-sha` | demand full commit hashes rather than tags |
| `--local-ok` | skip repo: local entries |
| `--json` | output findings as JSON |

## In CI
Running pekur in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. pekur is quick enough to run on every push, and it only reads files, so it never changes what it audits.
```yaml
- name: pekur
  run: pekur .pre-commit-config.yaml
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.pekur]`, so local runs and CI use the same settings.
```toml
[tool.pekur]
require_sha = true
local_ok = true
json = true
```

## Limits
It does not check whether a tag has moved. Hook arguments are not examined.
