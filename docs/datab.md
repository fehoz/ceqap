# datab

datab checks Postgres schemas for foreign keys without an index on the referencing column.

## Why
Deleting a parent row forces a scan of the child table for each foreign key without an index. Under load that turns deletes into multi-second locks. The check lists each missing index with a CREATE statement.

## Install
```sh
go install codeberg.org/datab/datab@latest
```

## Usage
```sh
datab schema.sql
datab --dsn-env DATABASE_URL
```
```go
findings, err := datab.UnindexedForeignKeys("schema.sql")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
A non-zero exit from datab means it detected at least one problem, so a CI step fails without extra glue. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
Running `datab schema.sql` on a tree with this mistake prints a line like:
```
schema.sql:204  foreign key order_items.order_id has no index; suggest CREATE INDEX ON order_items(order_id)
```

## Options
| Flag | What it does |
|---|---|
| `--dsn-env VAR` | read the schema from a live database |
| `--min-rows N` | with a DSN, skip small tables |
| `--json` | output findings as JSON |

## In CI
datab works well as one step among other linters, because it checks a single thing and says exactly where. Most teams run datab as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- repo: local
  hooks:
    - id: datab
      name: datab
      entry: datab schema.sql
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.datab.toml` file at the repository root, which datab reads before parsing flags.
```toml
dsn_env = "DATABASE_URL"
json = true
```

## Limits
Composite foreign keys need an index with the same leading columns. Partitioned tables are checked per partition.
