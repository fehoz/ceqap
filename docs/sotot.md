# sotot

sotot is a linter that detects `UPDATE` and `DELETE` statements without a `WHERE` clause in SQL files.

## Why
A missing WHERE touches every row in the table. In data fix scripts this is almost always a mistake. The check stops the script before someone runs it on production.

## Install
```sh
python -m pip install --user sotot
```

## Usage
```sh
sotot scripts/*.sql
sotot --allow-tag "-- all-rows" fixes/
```
```python
from sotot import unbounded_writes

for f in unbounded_writes("scripts"):
    print(f"{f.path}:{f.line} {f.message}")
```
sotot returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Given a file with the mistake, `sotot scripts/*.sql` reports:
```
fixes/2026-11-backfill.sql:14  UPDATE accounts SET plan = 'free' has no WHERE clause
```

## Options
| Flag | What it does |
|---|---|
| `--allow-tag TEXT` | comment that marks an intended full-table write |
| `--dialect NAME` | SQL dialect for parsing |
| `--json` | output findings as JSON |

## In CI
Running sotot in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. Most teams run sotot as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
sotot:
  stage: test
  script:
    - sotot scripts/*.sql
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.sotot]`, so local runs and CI use the same settings.
```toml
[tool.sotot]
allow_tag = "-- all-rows"
json = true
```

## Limits
CTEs and subqueries are parsed, but procedural code is not. Statements built in application code are out of scope.
