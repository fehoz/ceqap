# lakil

lakil is a linter that checks Terraform code for `count` and `for_each` used on modules whose outputs are referenced without an index.

## Why
Adding `count` to a module turns its outputs into a list. Existing references like `module.db.endpoint` then fail at plan time. The check lists every reference that needs an index or key.

## Install
```sh
go install github.com/lakil-dev/lakil/cmd/lakil@latest
```

## Usage
```sh
lakil .
lakil modules/network
```
```go
findings, err := lakil.MissingIndex(".")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
Problems make lakil exit with 1, and the summary line at the end counts them by rule. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
Here is one finding from `lakil .` on a project that has the mistake:
```
main.tf:88  module.db has count; reference module.db.endpoint needs module.db[0].endpoint
```

## Options
| Flag | What it does |
|---|---|
| `--recursive` | scan nested module directories |
| `--json` | output findings as JSON |
| `--fix` | add [0] for count modules with a single instance |

## In CI
A first run of lakil on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear. lakil works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
- name: lakil
  run: lakil .
```

## Configuration
Defaults can live in a `.lakil.toml` file at the repository root, which lakil reads before parsing flags.
```toml
recursive = true
json = true
fix = true
```

## Limits
It does not run terraform. Dynamic references through locals are followed one level only.
