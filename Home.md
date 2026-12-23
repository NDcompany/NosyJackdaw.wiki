<p align="center"><img src="images/logo-256.png" alt="NosyJackdaw logo: an engraved jackdaw on orange" width="160" height="160"></p>

# NosyJackdaw user guide

NosyJackdaw is a free, open-source (AGPL-3.0) engine for studying thousands of websites at once. You describe a study as a job file: which sites, which checks, how often. NosyJackdaw collects the data once, on one machine with little memory, stores it as Parquet and lets you ask as many questions of it as you like with SQL, from the command line, a desktop app or an AI agent over MCP.

It is built by [N&D Co.](https://ndcompany.in) and uses [ShoutingToad](https://github.com/NDcompany/ShoutingToad), our open-source SEO spider, as its crawler.

**Early development.** See the [latest release](https://github.com/NDcompany/NosyJackdaw/releases/latest) and the [changelog](https://github.com/NDcompany/NosyJackdaw/blob/main/CHANGELOG.md). The job format and the command line may still change before 1.0.

## Start here

1. [Installation](Installation): download a build for Windows or Linux, or build from source.
2. [Quick start](Quick-Start): your first study, from a list of sites to an HTML report.
3. [Job files](Job-Files): every key of a job file, with examples.

## How a study runs

A study moves through stages. Each stage writes a Parquet dataset under your data folder and resumes where it stopped after a crash.

| Stage | Command | Page |
|---|---|---|
| Pick the sites | `frame build` | [Frames](Frames) |
| DNS records | `dns run` | [DNS](DNS) |
| TLS certificates | `tls run` | [TLS](TLS) |
| Homepages and key pages | `crawl run` | [Crawl](Crawl) |
| Past captures | `history run` | [History](History) |
| Sort sites into classes | `classify run` | [Classify](Classify) |
| Check the classes by hand | `handcheck` | [Hand checks](Hand-Checks) |
| Ask questions in SQL | `analyze` | [Analyze and query](Analyze-and-Query) |
| Charts, CSV and a summary | `report build` | [Reports](Reports) |

Running and scheduling:

- [Running jobs, waves and gates](Running-Jobs-and-Waves): `job run`, dated waves for repeated studies, and jobs that wait on a person.
- [The queue](Queue): schedules, one heavy job at a time, pause, resume, stop and logs.
- [Unattended machines](Unattended-Machines): systemd units, memory and CPU limits, the thermal guard and the free-disk floor.

More tools:

- [Link states](Link-States): sort URLs into alive, parked, gone, blocked, error or temp_fail from ShoutingToad list output.
- [Git snapshots](Git-Snapshots): files of a data repository as they were at the end of each month.
- [MCP server](MCP-Server): let an AI agent list jobs, preview frames, run analyses and build reports.

The desktop app:

- [Desktop app](Desktop-App): the window, its tabs and settings.
- [Jobs tab](App-Jobs-Tab), [Frames tab](App-Frames-Tab), [Classify tab](App-Classify-Tab), [Query, Report, Log and Settings](App-Query-Report-Log-Settings).

Help:

- [Safety and responsible use](Safety-and-Responsible-Use)
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ)

## Licence

AGPL-3.0-or-later. The source is at [github.com/NDcompany/NosyJackdaw](https://github.com/NDcompany/NosyJackdaw).
