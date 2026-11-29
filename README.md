# job-queue-scheduler

> Interval and cron-style job scheduler with overlap prevention, deterministic clock injection, and execution history.

### What it is

Job-queue scheduler: interval / cron-style scheduling with dedupe.

Real, working Python for the Retsumdk ecosystem with an executable test suite.

## Getting started

```bash
pip install -r requirements.txt
pytest -q
```

## License

[MIT](LICENSE) © Retsumdk

## Usage

```python
from job_queue_scheduler import JobScheduler

scheduler = JobScheduler()
scheduler.register("sweep", lambda: print("sweep"), interval=60)
scheduler.register("digest", send_digest, cron="0 9 * * 1-5")

scheduler.tick()   # runs whatever is due now, returns how many ran
```

## API

- `register(name, fn, interval=0.0, cron=None)` — interval jobs fire every `interval` seconds; cron jobs use a 5-field expression (`minute hour day-of-month month day-of-week`) supporting `*`, `*/n`, ranges and comma lists
- `tick()` — executes due jobs and returns the count; a job already running is skipped rather than started twice, so a slow job cannot overlap itself
- `history` — one entry per execution: `{name, ok, at}` plus `error` when the callable raised
- `parse_cron(expr)` / `cron_matches(expr, minute, hour, dom, month, dow)` are importable on their own

## Behaviour worth knowing

The clock is injectable (`JobScheduler(now=...)`), so scheduling and cron matching are tested deterministically rather than with sleeps. A cron job fires at most once per minute window, and an exception in a job is recorded in `history` instead of stopping the scheduler.

## Using it

```python
from job_queue_scheduler import JobScheduler

sched = JobScheduler()

def sweep(): ...

sched.register("sweep", sweep, interval=60)
sched.register("nightly", sweep, cron="0 3 * * *")

sched.tick()          # runs whatever is due now, returns how many jobs ran
print(sched.history)  # [{"name": "sweep", "ok": True, "at": 1774...}, ...]
```

## API

| Call | Behaviour |
| --- | --- |
| `JobScheduler(now=...)` | Injectable clock, so interval and cron behaviour is testable without waiting |
| `register(name, fn, interval=0.0, cron=None)` | Interval jobs fire every `interval` seconds; cron jobs take a 5-field expression (`*`, `*/n`, `a-b`, comma lists) evaluated in UTC |
| `tick()` | Executes every due job once, never re-enters a job that is still running, and appends each result to `history` — a failure is recorded with `ok: False` and the exception repr |
| `parse_cron(expr)` / `cron_matches(expr, minute, hour, dom, month, dow)` | Module-level parser and matcher, so an expression can be checked without a scheduler |

A cron job runs at most once per minute, and an exception raised by one job does not stop the others in the same tick.
