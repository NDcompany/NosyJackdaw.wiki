# Analyze and query

Every stage writes a Parquet dataset. NosyJackdaw has [DuckDB](https://duckdb.org/) built in, so you can ask those datasets questions in SQL without installing anything else.

- `analyze query` runs one SQL statement and prints the result. Use it to explore.
- `analyze run` runs every query in a study file and writes one CSV per query. Use it for the analysis you will publish, so it can be run again.

## Naming datasets

You name each dataset you want to use and bind it to a job's stage:

| Form | Example | Meaning |
|---|---|---|
| `NAME=JOB/STAGE` | `dns=email-security-demo/dns` | The stage of a manual job, or the newest complete wave of a scheduled one |
| `NAME=JOB@YYYY-MM-DD/STAGE` | `dns=email-security-demo@2026-12-14/dns` | The stage in one dated wave of a scheduled job |

`NAME` becomes a view you can use in SQL. The stages you can bind are `frame`, `dns`, `tls`, `crawl`, `history`, `classify` and `confirmed`.

A scheduled job writes its stages under dated waves (see [Running jobs, waves and gates](Running-Jobs-and-Waves)). Without a wave, a binding reads the newest wave in which that stage is complete; name a wave to read an older one or to compare two. The frame stays at `JOB/frame`.

## analyze query

```text
$ nosyjackdaw analyze query --data-dir data \
    --dataset dns=email-security-demo@2026-12-14/dns \
    --sql "SELECT host, spf_all, dmarc_policy, len(mx) AS mx_records FROM dns ORDER BY host"
host	spf_all	dmarc_policy	mx_records
books.toscrape.com			2
example.com	-	reject	8
example.org	-	reject	8
github.com		quarantine	46
ndcompany.in	~	none	49
python.org	~	none	24
quotes.toscrape.com			2
rust-lang.org	~	none	47
toscrape.com			2
wikipedia.org	~	reject	63
```

The output is tab-separated, so you can paste it into a spreadsheet. `--max-rows` (default 100) caps how many rows print. `--dataset` can be given many times to join datasets:

```sh
nosyjackdaw analyze query --data-dir data \
  --dataset d=email-security-demo@2026-12-14/dns \
  --dataset t=email-security-demo@2026-12-14/tls \
  --sql "SELECT d.host, d.dmarc_policy, t.issuer_org FROM d JOIN t USING (host)"
```

## A study file

```toml
name = "email-security-demo"

[[dataset]]
name = "dns"
job = "email-security-demo"
wave = "2026-12-14"      # leave out for a manual job or the newest wave
stage = "dns"

[[dataset]]
name = "tls"
job = "email-security-demo"
wave = "2026-12-14"
stage = "tls"

[[query]]
name = "spf-by-policy"
sql = "SELECT coalesce(spf_all || 'all', 'no SPF') AS policy, count(*) AS sites FROM dns GROUP BY 1 ORDER BY 2 DESC"

[[query]]
name = "certificate-issuers"
sql_file = "sql/certificate-issuers.sql"
```

| Key | What it does |
|---|---|
| `name` | The study's name |
| `[[dataset]]` | One binding: `name`, `job`, `stage` and, optionally for a scheduled job, `wave` |
| `[[query]]` | One query: `name` (the CSV file's name) and either `sql` or `sql_file`, a relative path to a `.sql` file |

```text
$ nosyjackdaw analyze run studies/email-security-demo.toml --data-dir data --out-dir analysis
spf-by-policy: 3 rows
dmarc-by-policy: 4 rows
certificate-issuers: 5 rows
```

Each query is written to `<out-dir>/<query name>.csv`. Those files are what [Reports](Reports) read.

## Memory and threads

| Option | Default | What it does |
|---|---|---|
| `--memory-limit` | `1GB` | DuckDB's memory limit. Above it, DuckDB spills to a temporary folder on disk instead of running out of memory. |
| `--threads` | `2` | DuckDB worker threads |

The defaults suit a small machine that is also running crawls. Raise them on a machine with room to spare.

## What SQL is allowed

Queries are read-only. A statement must start with `SELECT`, `WITH`, `FROM`, `DESCRIBE`, `SHOW` or `EXPLAIN`, only one statement runs at a time, and commands that write files, attach databases or read files directly (`COPY`, `ATTACH`, `read_csv`, `read_parquet` and the like) are refused. Use the dataset bindings to reach data. This matters most when an AI agent sends the SQL through the [MCP server](MCP-Server).

## Useful columns

- [Frames](Frames): `host`, `label`, `source`
- [DNS](DNS): SPF, DMARC, MX, NS and address records, with a status per lookup
- [TLS](TLS): issuer, dates, names, protocol and chain checks
- [Crawl](Crawl): one row per page, with the HTML's hash
- [Classify](Classify) and [Hand checks](Hand-Checks): `class`, `ident`, `text`; `confirmed` is the checked set
