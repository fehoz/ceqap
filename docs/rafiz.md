# rafiz

rafiz audits Kafka topic configs for retention and replication settings that risk data loss.

## Why
A topic with replication factor 1 loses data when one broker dies. A short retention on a topic used for replay drops events too early. The audit reads topic configs and lists risky ones.

## Install
```sh
go install github.com/rafiz-dev/rafiz/cmd/rafiz@latest
```

## Usage
```sh
rafiz --bootstrap broker:9092
rafiz --file topics.yaml
```
```go
findings, err := rafiz.RiskyTopics("topics.yaml")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
rafiz returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Here is one finding from `rafiz --bootstrap broker:9092` on a project that has the mistake:
```
topic orders.events: replication.factor=1, min.insync.replicas=1
```

## Options
| Flag | What it does |
|---|---|
| `--bootstrap ADDR` | read configs from a cluster |
| `--file FILE` | read configs from a file |
| `--json` | output findings as JSON |

## In CI
Point rafiz at a single file while editing, or at the repository root in CI to audit everything at once. rafiz is quick enough to run on every push, and it only reads files, so it never changes what it audits.
```yaml
- name: rafiz
  run: rafiz --bootstrap broker:9092
```

## Configuration
Defaults can live in a `.rafiz.toml` file at the repository root, which rafiz reads before parsing flags.
```toml
bootstrap = "broker:9092"
file = "topics.yaml"
json = true
```

## Limits
It reads settings only and does not measure traffic.
