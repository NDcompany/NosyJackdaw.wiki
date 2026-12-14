# Running jobs, waves and gates

`job run` runs a job's stages in order. It is what the [queue](Queue) starts, and you can run it by hand too.

```sh
nosyjackdaw job run JOB.toml --data-dir data
```

| Option | Default | What it does |
|---|---|---|
| `--data-dir` | `data` | Where the job's datasets go |
| `--min-free-gb` | `40` | Skip the run, with exit code 0, when the data disk has less free space than this |

It builds the frame, then runs `dns`, `tls` and the crawl (`homepage` or `key_pages`) if the job lists them. `history`, `analyze` and `report` need more input than a job file holds (years, a study file, a report file), so `job run` stops there and says so:

```text
Analyze: run it on its own (history run, analyze run, report)
```

Every stage resumes where it stopped, so running `job run` again after a crash or a reboot carries on rather than starting over. A stage that is already complete is skipped:

```text
frame already done
```

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Done, or skipped because the disk was nearly full |
| 1 | A stage failed; the message says which and why |
| 3 | Waiting on a human: a gate file is missing (see below) |

## Waves

A job with a schedule (`daily`, `weekly`, `monthly` or `quarterly`) is a tracker: it measures the same sites again and again. NosyJackdaw keeps those runs apart:

- The frame is built once, at `<data>/<job>/frame/`, and then frozen. Every run studies the same sites, so changes between runs are real changes, not a different sample.
- Each run writes its other stages to a dated **wave**, `<data>/<job>/waves/<YYYY-MM-DD>/<stage>/`, dated by the run's UTC day. A new run never writes over an old wave.

```text
$ nosyjackdaw job run jobs/email-security-demo.toml --data-dir data
wave 2026-12-14 (frame frozen at data/email-security-demo/frame)
rows=10 parts=1
rows=10 parts=1
rows=10 parts=1
```

```text
data/email-security-demo/
  frame/
  waves/
    2026-12-14/
      dns/
      tls/
```

A binding such as `dns=email-security-demo/dns` reads the newest complete wave. To query one wave, name it: `dns=email-security-demo@2026-12-14/dns`. See [Analyze and query](Analyze-and-Query).

A manual job (`every = "manual"`) has no waves: its stages sit at `<data>/<job>/<stage>/`.

### Finishing yesterday's wave

A wave is dated by the day the run starts. If a long run stopped and you restart it the next day, set `NOSYJACKDAW_WAVE` so it finishes the same wave instead of starting a new one:

```sh
NOSYJACKDAW_WAVE=2026-12-14 nosyjackdaw job run jobs/email-security-demo.toml --data-dir data
```

### The free-disk floor

A tracker that runs for months fills disks. Before every run, `job run` checks the free space on the data disk and skips the run when it is under `--min-free-gb` (40 GB by default), with a line like this:

```text
skipped: 31.2 GB free, under the 40 GB floor (email-security-demo)
```

Free some space or lower the floor; nothing is half-written.

## Gates

Some studies need a person before they can go on, most often a [hand check](Hand-Checks) of the classes before the analysis. A gate makes the job wait for that:

```toml
[gate]
file = "practice-sites/handcheck.done"
before = "analyze"
```

Until the file exists, `job run` stops before the `before` stage and exits with code 3:

```text
$ nosyjackdaw job run jobs/practice-sites.toml --data-dir data
frame already done
rows=9 parts=1
WAITING ON A HUMAN: practice-sites stops before Analyze until data/practice-sites/handcheck.done exists
```

`file` is relative to the data directory, or an absolute path. `handcheck score` writes it when every class passes; you can also create it by hand if a person signed off some other way.

Once the file exists, the next run goes on:

```text
$ nosyjackdaw job run jobs/practice-sites.toml --data-dir data
frame already done
rows=9 parts=1
Analyze: run it on its own (history run, analyze run, report)
```

### In the queue

A waiting job is never silent. The queue:

- writes `WAITING ON A HUMAN` to the job's log, shows it in `queue status` and in the [MCP server](MCP-Server)'s job tools, and in the [desktop app](App-Jobs-Tab),
- frees the job's slot so other jobs can run meanwhile,
- tries the job again every hour, so it goes on by itself once the file appears.

We added this after a study sat waiting for a hand check for four days with nothing to say so, and the machine stood idle the whole time.
