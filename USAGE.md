# recox usage

Use recox when you want fallback chain on locale identifiers to fail loudly in CI instead of quietly in production.

```sh
python -m recox sample.locale
```

From code:

```python
from main import run

code = run(["--apply", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N locales |
| `--no-output` | only the exit status matters |
