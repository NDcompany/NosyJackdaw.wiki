# The queue

The queue runs your jobs for you: on their schedule, one heavy job at a time, and never while the machine is too hot. It is one long-running command that reads your jobs folder every 30 seconds.

```sh
nosyjackdaw queue run --jobs-dir jobs --state-dir state --data-dir data
```

| Option | Default | What it does |
|---|---|---|
| `--jobs-dir` | | The folder of job files |
| `--state-dir` | | Where the queue keeps its state, requests, controls and logs |
| `--data-dir` | `data` | Passed on to every `job run`, so all jobs write to one data folder |
| `--interval` | `30` | Seconds between ticks |
| `--once` | | Run one tick and exit |
| `--heavy-lock` | | A lock file shared with other programs that crawl from the same machine (Linux) |

Each tick, the queue starts the jobs that are due, as `nosyjackdaw job run --data-dir <data> <job.toml>`, in their own process. Each run's output goes to the job's log.

## When a job is due

- A **manual** job (`every = "manual"`) runs only when you ask for it with `queue request` (or **Start** in the [desktop app](App-Jobs-Tab)).
- A **scheduled** job (`daily`, `weekly`, `monthly` or `quarterly`) runs when 1, 7, 30 or 91 days have passed since its last start, from its `start` date on. Each run is a new dated [wave](Running-Jobs-and-Waves#waves).
- A job **waiting on a human** (its [gate](Running-Jobs-and-Waves#gates) file is missing), manual or scheduled, is tried again every hour, so it carries on soon after you create the file.

## What it will not do

A due job waits for the next tick when:

| Reason in the log | Rule |
|---|---|
| `too hot (91.0 C)` | The hottest sensor is above 85 °C. Running heavy jobs are paused above 90 °C and resumed below 80 °C (Linux, from `/sys/class/thermal`) |
| `another heavy job is running` | One heavy job at a time |
| `another Common Crawl reader is running` | Only one job with `uses_common_crawl = true` at a time, so two large downloads never share one line |
| `light job limit reached` | At most two light jobs at once |
| `held: another crawl holds <file>` | With `--heavy-lock`, another program holds the lock |

## Ask, look and control

```sh
nosyjackdaw queue request --jobs-dir jobs --state-dir state new-crates   # run a job soon
nosyjackdaw queue status  --state-dir state                              # what ran, when, and how it ended
nosyjackdaw queue tail    --state-dir state new-crates                   # a job's log
nosyjackdaw queue pause   --state-dir state new-crates                   # pause a running job
nosyjackdaw queue resume  --state-dir state new-crates
nosyjackdaw queue stop    --state-dir state new-crates                   # stop it; it resumes from where it stopped next time
```

A real run of the demo's `new-crates` job, with the queue stopped by Ctrl+C once the job had finished:

```text
$ nosyjackdaw queue request --jobs-dir jobs --state-dir state new-crates
requested: new-crates
$ nosyjackdaw queue run --jobs-dir jobs --state-dir state --data-dir data --interval 5
started: new-crates
finished: new-crates (ok=true)
^C
```

`queue status` afterwards:

```text
$ nosyjackdaw queue status --state-dir state
new-crates: last started 2026-12-14 22:34:43 UTC, finished 2026-12-14 22:34:49 UTC, ok
```

And its log:

```text
$ nosyjackdaw queue tail --state-dir state new-crates
--- started 2026-12-14 22:34:43 UTC ---
frame already done
```

`new-crates` has only a frame stage, built earlier, so this run had nothing left to do.

A job that stops at its [gate](Running-Jobs-and-Waves#gates) shows as waiting. Here is the demo's `practice-sites` job before its hand check:

```text
$ nosyjackdaw queue request --jobs-dir jobs --state-dir state practice-sites
requested: practice-sites
$ nosyjackdaw queue run --jobs-dir jobs --state-dir state --data-dir data --interval 5
started: practice-sites
WAITING ON A HUMAN: practice-sites (gate file missing)
^C
$ nosyjackdaw queue status --state-dir state
new-crates: last started 2026-12-14 22:34:43 UTC, finished 2026-12-14 22:34:49 UTC, ok
WAITING ON A HUMAN: practice-sites (gate file missing)
practice-sites: last started 2026-12-14 22:34:59 UTC, finished 2026-12-14 22:35:04 UTC
```

Pause and resume use `SIGSTOP` and `SIGCONT`, so they work on Linux only. On Windows, stop the job instead: every stage resumes where it stopped.

## Sharing a machine with other crawlers

If other programs on the same machine crawl too, give them all one lock file and pass it to the queue:

```sh
nosyjackdaw queue run --jobs-dir jobs --state-dir state --data-dir data --heavy-lock /var/tmp/crawl.lock
```

Before it starts a heavy job, the queue takes the lock without waiting. If another program holds it, the job waits for the next tick. The lock is released when the job ends. Your other programs can take the same lock, for example with `flock -n /var/tmp/crawl.lock <command>`.

## The state folder

| File | Holds |
|---|---|
| `queue-state.json` | Each job's last start, last finish, result, and what it waits for |
| `running.json` | The jobs running now |
| `controls.txt` | Pause, resume and stop requests not yet acted on |
| `logs/<job>.log` | Each job's log, one section per run |

Leave these to the queue. To run jobs on a machine that is on all the time, see [Unattended machines](Unattended-Machines).
