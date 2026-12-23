# nusel

nusel validates Terraform outputs that expose sensitive values without `sensitive = true`.

## Why
Outputs print in CI logs after every apply. A database password or private key exposed as an output ends up in log storage. Marking it sensitive hides it in plan and apply output.

## Install
```sh
go install codeberg.org/nusel/nusel@latest
```

## Usage
```sh
nusel .
nusel --recursive modules/
```
```go
findings, err := nusel.LeakyOutputs(".")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
When nusel detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Here is one finding from `nusel .` on a project that has the mistake:
```
outputs.tf:12  output "db_password" returns aws_db_instance.main.password without sensitive = true
```

## Options
| Flag | What it does |
|---|---|
| `--recursive` | check nested modules |
| `--attrs LIST` | attribute names treated as sensitive |
| `--json` | output findings as JSON |

## In CI
A first run of nusel on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear. Most teams run nusel as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- name: nusel
  run: nusel .
```

## Configuration
Defaults can live in a `.nusel.toml` file at the repository root, which nusel reads before parsing flags.
```toml
recursive = true
json = true
```

## Limits
It traces values through locals but not through module calls. Provider schemas are not loaded.
