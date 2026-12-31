# iam-policy-minimizer

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check iam-policy-minimizer`. This repository is archived.

Find broad IAM policy statements before cloud access is merged.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `wildcard-action` | high | Wildcard action detected | Replace with explicit actions |
| `wildcard-resource` | medium | Wildcard resource detected | Scope resources tightly |
| `allow-effect` | low | Allow statement present | Verify this allow is required |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/iam-policy-minimizer.git
cd iam-policy-minimizer
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
Action * Resource * Effect Allow
```

```bash
iam-policy-minimizer examples/sample.txt
```

```text
# iam-policy-minimizer report

risk level: **high**
score: `9`
records scanned: `1`

## Findings

- **high** `wildcard-action` in `line:1`: wildcard action detected
  - recommendation: replace with explicit actions
- **medium** `wildcard-resource` in `line:1`: wildcard resource detected
  - recommendation: scope resources tightly
- **low** `allow-effect` in `line:1`: allow statement present
  - recommendation: verify this allow is required
```

A record that passes every check looks like this:

```text
Action s3:GetObject Resource arn:aws:s3:::reports/* Effect Review
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/iam_policy_minimizer/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
