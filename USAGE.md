# Using sakow

This usage guide shows how to run sakow on TLS certificates, from a one-off expiry warn check to a step in a CI job.

```sh
python -m sakow sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N certificates |
| `--write` | save a repaired copy as <input>.fixed |
