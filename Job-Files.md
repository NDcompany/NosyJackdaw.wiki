# Job files

A job file is a TOML file that describes one study: which sites, which stages, how often and where the results go. NosyJackdaw refuses unknown keys, so a typo is an error, not a silent default.

Check a job file at any time:

```text
$ nosyjackdaw job validate jobs/email-security-demo.toml jobs/practice-sites.toml
ok: jobs/email-security-demo.toml (email-security-demo)
ok: jobs/practice-sites.toml (practice-sites)
```

`job validate` lists every problem it finds, not just the first one.

## A complete example

```toml
id = "practice-sites"
owner = "N&D Co."
question = "Which of the practice sites are bookshops, quote sites or agencies?"
resource_class = "light"
uses_common_crawl = false
retention_days = 365
stages = ["frame", "homepage", "analyze"]
checks = ["class"]

[frame]
source = "file"
path = "frames/practice.tsv"
label_column = 2

[gate]
file = "practice-sites/handcheck.done"
before = "analyze"

[schedule]
every = "manual"

[output]
dir = "results/practice-sites"
formats = ["parquet", "csv"]
```

## Top-level keys

| Key | Required | What it does |
|---|---|---|
| `id` | yes | The job's name, in kebab-case (`email-security-2026-12`). It names the job's folder under the data directory and is how the queue and MCP tools refer to it. |
| `owner` | yes | The person or organisation responsible for the study. |
| `question` | yes | The research question, in one sentence. It must not be empty. |
| `resource_class` | yes | `light` or `heavy`. Heavy jobs may run at most weekly, and the queue runs only one at a time. |
| `uses_common_crawl` | yes | `true` if the job reads Common Crawl. Required for `source = "common_crawl"`. The queue runs one Common Crawl reader at a time. |
| `retention_days` | yes | How long the results should be kept, 1 to 3650 days. |
| `stages` | yes | The stages to run, in order, starting with `frame`. No stage may appear twice. |
| `checks` | yes | Short kebab-case names of what the job checks (`spf`, `dmarc`, `tls`). At least one. They label the job; they do not switch code on or off. |
| `[frame]` | yes | Where the list of sites comes from. See below. |
| `[schedule]` | yes | How often the job runs. |
| `[output]` | yes | Where results go and in which formats. |
| `[gate]` | no | A sign-off the job waits for before a stage. |

### Stages

| Stage | What runs | Page |
|---|---|---|
| `frame` | Builds the list of sites | [Frames](Frames) |
| `dns` | DNS records | [DNS](DNS) |
| `tls` | TLS certificates | [TLS](TLS) |
| `homepage` | Crawls each site's homepage | [Crawl](Crawl) |
| `key_pages` | Crawls the homepage and a few inner pages | [Crawl](Crawl) |
| `history` | Past captures from the Wayback Machine | [History](History) |
| `analyze` | A marker for the analysis step | [Analyze and query](Analyze-and-Query) |
| `report` | A marker for the report step | [Reports](Reports) |

`job run` runs `frame`, `dns`, `tls`, `homepage` and `key_pages` itself. `history`, `analyze` and `report` need more input (years, a study file, a report file), so `job run` stops there and tells you to run them on their own. They are still worth listing: a gate can wait before them, and the stage list says what the study is for.

## `[frame]`

`source` picks where the sites come from. Each source has its own keys, and keys of other sources are refused.

| `source` | Keys | Page |
|---|---|---|
| `file` | `path` (required), `label_column`, `limit` | [Frames: from a file](Frames#from-a-file) |
| `past_results` | `job` (required), `limit` | [Frames: from an earlier job](Frames#from-an-earlier-job) |
| `common_crawl` | `rules` (required), `limit` | [Frames: from Common Crawl](Frames#from-common-crawl) |
| `osm` | `areas`, `select` (required), `endpoints`, `min_interval_secs`, `max_split_depth`, `limit` | [Frames: from OpenStreetMap](Frames#from-openstreetmap) |
| `list_api` | `url`, `range`, `url_field` (required), `per_page`, `max_page`, `items`, `label_field`, `min_interval_secs`, `limit` | [Frames: from a list API](Frames#from-a-list-api) |

`limit` caps the number of sites and must be greater than 0.

## `[schedule]`

| Key | What it does |
|---|---|
| `every` | `manual`, `daily`, `weekly`, `monthly` or `quarterly`. A heavy job can only be `weekly` or less often. |
| `start` | Optional first date, `YYYY-MM-DD`. The queue does not start the job before it. |

A job with any schedule other than `manual` keeps its frame frozen after the first run and writes each later run as a dated wave. See [Running jobs, waves and gates](Running-Jobs-and-Waves).

## `[output]`

| Key | What it does |
|---|---|
| `dir` | A relative folder for the job's results, such as `results/email-security`. No `..`, no leading `/` or `\` and no drive letter. |
| `formats` | One or more of `parquet`, `csv`, `html` and `text`, without repeats. |

## `[gate]`

A gate makes the job wait for a person. Until `file` exists, `job run` stops before the `before` stage and exits with code 3, and the queue shows the job as **waiting on a human**.

| Key | What it does |
|---|---|
| `file` | The file whose existence opens the gate, relative to the data directory or absolute. `handcheck score` writes it when every class passes. |
| `before` | The first stage that needs the gate open. It must be a stage of this job, and not `frame`. |

See [Hand checks](Hand-Checks) for the usual use.

## Common errors

| Message | Fix |
|---|---|
| `stages must start with "frame"` | Put `frame` first in `stages`. |
| `heavy jobs may run at most weekly` | Use `weekly`, `monthly`, `quarterly` or `manual`, or make the job `light`. |
| `frame.path is required when frame.source = "file"` | Add `path` under `[frame]`. |
| `frame.select must contain "(area.a)"` | The Overpass statement must search inside the area, for example `nwr(area.a)["shop"="bakery"]["website"]`. |
| `frame.url must hold {lo}, {hi} (or {hi_next}) and {page}` | Add the placeholders to the list API URL. |
| `gate.before must name a stage of this job other than frame` | Pick a later stage that is in `stages`. |
| `output.dir must be a non-empty relative path ...` | Use a plain relative folder name. |
