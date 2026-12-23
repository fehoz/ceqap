# rukos

rukos is a validator that checks DNS zone files for records whose names are missing a trailing dot.

## Why
In a zone file, `mail.example.com` without a dot becomes `mail.example.com.example.com.`. The record then points nowhere. The check flags names that look fully qualified but lack the dot.

## Install
```sh
go install github.com/rukos-dev/rukos/cmd/rukos@latest
```

## Usage
```sh
rukos db.example.com
rukos --origin example.com zones/
```
```go
findings, err := rukos.MissingDots("db.example.com")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
rukos returns 1 whenever it detects problems, so shell pipelines can stop on its findings. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
Given a file with the mistake, `rukos db.example.com` reports:
```
db.example.com:22  CNAME target "mail.example.com" lacks a trailing dot; becomes mail.example.com.example.com.
```

## Options
| Flag | What it does |
|---|---|
| `--origin NAME` | zone origin |
| `--json` | output findings as JSON |
| `--fix` | add trailing dots |

## In CI
Point rukos at a single file while editing, or at the repository root in CI to audit everything at once. A first run of rukos on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
rukos:
  stage: test
  script:
    - rukos db.example.com
```

## Configuration
Defaults can live in a `.rukos.toml` file at the repository root, which rukos reads before parsing flags.
```toml
origin = "example.com"
json = true
fix = true
```

## Limits
It parses BIND zone format. Provider-specific formats need export first.
