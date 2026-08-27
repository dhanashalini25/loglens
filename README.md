# LogLens

A command-line log analyzer that answers the question you actually have when a
server misbehaves: **what broke, how often, and when did it start?**

Point it at a log file. It works out the format, groups errors that are really
the same error, and flags the minute things went wrong.

No dependencies. Standard library only, Python 3.9+.

```
$ loglens app.log

  loglens  1,428 lines parsed · format: app
           2026-03-14 01:50 → 02:24  (0:34:40)

  7.8% error rate   111 errors of 1,428
  1+ lines did not match the format

── levels ──────────────────────────────────────────────────────
  FATAL  █·····················      35    2.5%
  ERROR  █·····················      76    5.3%
  WARN   ████··················     240   16.8%
  INFO   ████████████··········     807   56.5%
  DEBUG  ████··················     270   18.9%

── top errors (grouped by shape) ───────────────────────────────
      35  Health check failed, marking node <n> unhealthy
          e.g. Health check failed, marking node 5038 unhealthy
      29  Timeout waiting for pool slot, <n> waiters queued
      24  User <n> not found
      23  Connection to db-primary refused after <n>

  4 distinct error shapes across 111 error lines

── spikes ──────────────────────────────────────────────────────
  02:05  36 errors in 1m  (10× the 3.7 baseline)
```

---

## Why grouping matters

`grep -c ERROR app.log` gives you a number. It doesn't tell you which error.

And a plain frequency count doesn't either, because these are all different
strings:

```
User 4821 not found
User 9930 not found
User 233 not found
```

Counted raw, that's three errors appearing once each — none of them make the top
of any list, and the real problem stays invisible. LogLens strips out the parts
that vary (numbers, UUIDs, IPs, timestamps, quoted strings) and counts the
**shape** instead:

```
24  User <n> not found
```

This is roughly how Sentry and Loki group events. It's the difference between
"111 errors" and "one endpoint is failing 24 times."

The masking is deliberately conservative about paths. `/api/users/8821` becomes
`/api/users/<n>`, but `/api/orders` and `/health` stay distinct — collapsing
every path into `<path>` would hide exactly the thing you want to know.

## Why spikes matter

A total error count has no time dimension. 111 errors spread evenly over an hour
is a chronic problem; 111 errors in four minutes is an incident with a cause you
can go find.

LogLens buckets errors by time and flags any bucket more than three standard
deviations above the mean, with a floor so a jump from 1 to 4 on a quiet log
doesn't get announced as an outage.

---

## Install

```bash
git clone https://github.com/YOUR-USERNAME/loglens.git
cd loglens
pip install -e .
```

That gives you a `loglens` command. Or skip installing entirely and run it as a
module: `python -m loglens sample.log`.

## Usage

```bash
loglens app.log                       # auto-detect the format
loglens access.log --format nginx     # or say so explicitly
loglens app.log --top 20              # more error groups
loglens app.log --bucket 5            # 5-minute spike windows
loglens app.log --level ERROR         # ignore INFO and below
loglens app.log --json                # machine-readable output
cat app.log | loglens -               # read from stdin
```

**In CI or a cron job**, `--fail-over` turns it into a check that exits non-zero:

```bash
loglens app.log --fail-over 2   # exit 1 if the error rate is above 2%
```

Combined with `--json`, that's enough to wire into a monitoring pipeline without
any extra glue code.

## Formats it reads

| Format   | Example |
|----------|---------|
| `app`    | `2026-03-14 02:14:36,921 [ERROR] Connection refused` |
| `nginx`  | `10.0.0.7 - - [14/Mar/2026:02:14:36 +0000] "GET /api HTTP/1.1" 503 2326` |
| `syslog` | `Mar 14 02:14:36 web-01 nginx[8812]: upstream timed out` |
| `json`   | `{"timestamp":"...","level":"error","message":"pool exhausted"}` |

Detection works by running every parser over the first 60 lines and keeping
whichever matched the most. For nginx there's no level field, so severity is
derived from the status code: 5xx is an error, 4xx is a warning.

Lines that match nothing are counted and reported rather than silently dropped —
a parser quietly ignoring half your file is worse than no parser.

---

## Layout

```
loglens/
  parsers.py    format detection and line → Entry
  analyze.py    fingerprinting, counting, spike detection
  report.py     terminal rendering and JSON output
  cli.py        argument handling
tests/
  test_loglens.py    20 tests
```

Each layer only knows about the one below it, so you can import `loglens` as a
library and skip the CLI:

```python
from loglens import parse_lines, analyse

result = analyse(parse_lines(open("app.log")))
print(result.error_rate, result.fingerprints.most_common(3))
```

## Tests

```bash
python -m unittest discover -s tests -v
```

20 tests covering each parser, the level aliases, format detection,
fingerprint grouping and separation, and the spike detector's edge cases —
flat series, too few buckets, and small counts that shouldn't be called
incidents. CI runs them on Python 3.9, 3.11, and 3.12.

## Ideas for extending it

- [ ] `--follow` to tail a live file
- [ ] Read `.gz` and rotated logs directly
- [ ] Prometheus textfile output so node_exporter can scrape it
- [ ] `--diff yesterday.log` to compare two windows
- [ ] Learn the baseline over a longer history instead of within one file

MIT licensed.
