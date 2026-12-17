# Using xizaw

This usage guide shows how to run xizaw on JSON Web Tokens, from a one-off jwks score check to a step in a CI job.

```sh
python -m xizaw sample.jwt
```

From code:

```python
from main import run

code = run(["--stop", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N tokens |
| `--json` | emit a JSON array of findings |
