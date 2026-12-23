# History

The history stage fetches past copies of each site's homepage from the [Wayback Machine](https://web.archive.org/), one per year, so a study can see how sites changed.

**Experimental.** This stage has not yet been tested against the live Wayback Machine. Treat its results with care and check a sample by hand.

## Run it

```sh
nosyjackdaw history run JOB.toml --data-dir data --from-year 2018 --to-year 2025
```

| Option | What it does |
|---|---|
| `--from-year Y` | First year, 1996 or later |
| `--to-year Y` | Last year, both years included |

The job must list `history` in its `stages`. `job run` does not run this stage, because it needs the years; run it on its own.

Like [Crawl](Crawl), it uses [ShoutingToad](https://github.com/NDcompany/ShoutingToad): set `SHOUTING_TOAD_BIN` or put `shouting-toad` on your `PATH`. Use version 1.3.0 or newer; older versions can fail on some sites or read far more of the archive's index than needed.

## What it does

For each site and each year, it asks the archive for the newest capture of `https://<host>/` made in that year and downloads it. ShoutingToad paces its archive requests itself (one reader, 20 index requests a minute), so a long history study takes time; that is the archive's fair share, not a fault.

## What it writes

`<data>/<job>/history/`, one row per capture found:

| Column | What it holds |
|---|---|
| `host` | The site |
| `timestamp` | The capture's 14-digit archive time stamp (`YYYYMMDDhhmmss`) |
| `url` | The archived address |
| `source` | Where the capture came from |
| `html_hash` | The capture's HTML in the shared HTML store, as for [Crawl](Crawl) |

A year with no capture has no row. A site whose lookup failed gets one row with an empty `timestamp` and `url`, and `source` set to `error`, or to `temp_fail` when the failure was on our side (ShoutingToad stopped with an error) and still failed after five retries over about half an hour. The stage resumes after a crash like the others.

To query the history dataset, bind it as `history`, like any other stage: see [Analyze and query](Analyze-and-Query).
