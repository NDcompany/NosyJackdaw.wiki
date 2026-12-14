# DNS

The DNS stage looks up each site's email and name-server records: SPF, DMARC, MX, NS and its addresses. It is the stage behind studies of email security and hosting.

```sh
nosyjackdaw dns run JOB.toml --data-dir data
```

| Option | Default | What it does |
|---|---|---|
| `--concurrency` | 32 | Lookups in flight at once |
| `--qps` | 100 | Lookups started per second |
| `--resolver IP` | `1.1.1.1` and `8.8.8.8` | A DNS server to ask instead. Repeat it for more than one. |

The job must list `dns` in its `stages`. `job run` runs it with the defaults.

## A real run

```text
$ nosyjackdaw dns run jobs/email-security-demo.toml --data-dir data
rows=10 parts=1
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

Recorded on 14 December 2026. `mx_records` here is the length of the stored MX list, not a count of mail servers.

## What it writes

`<data>/<job>/dns/` (or the wave's `dns` folder for a scheduled job), one row per site:

| Column | What it holds |
|---|---|
| `host` | The site |
| `spf` | The SPF record (`v=spf1 ...`), if there is one |
| `spf_count` | How many SPF records the site publishes. More than one is an error in SPF. |
| `spf_all` | How the SPF record ends: `-` (fail), `~` (soft fail), `?` (neutral), `+` (pass), or empty |
| `dmarc` | The DMARC record at `_dmarc.<host>`, if there is one |
| `dmarc_count` | How many DMARC records there are |
| `dmarc_policy` | The DMARC `p=` policy: `none`, `quarantine` or `reject` |
| `mx`, `ns`, `addrs` | The mail servers, name servers and IP addresses |
| `txt_status`, `dmarc_status`, `mx_status`, `ns_status`, `addr_status` | How each lookup went (see below) |
| `checked_at` | When the lookups ran |

## Lookup status

Every lookup has its own status, so a study can tell "no record" from "could not ask":

| Status | Meaning |
|---|---|
| `ok` | The record was found |
| `nodata` | The name exists but has no record of this type |
| `nxdomain` | The name does not exist |
| `temp_fail` | The resolver could not answer (a time-out, SERVFAIL, REFUSED or a network error), even after retries |

`temp_fail` is never a dead domain. Count those sites apart, or run the stage again for them.

## How it stays reliable on a home connection

We learned these on our own studies, run from a home internet line in December 2026:

- **32 lookups at a time by default.** On our research machine, 48 at once gave 77% resolver errors that were the resolver's fault, not the domains'.
- **Retries.** A lookup that times out or fails on the resolver's side is tried up to three more times, after 2, 10 and 30 seconds.
- **Backing off.** If more than 20% of the last 200 lookups failed on the resolver's side, NosyJackdaw halves the lookups in flight (never below 4) and pauses for 30 seconds. After 200 more lookups with under 5% failures, it raises them by 4 again, up to `--concurrency`.
- **Canaries.** When over 20% of a batch of sites ended in `temp_fail`, it checks whether `example.com` and `wikipedia.org` resolve. While neither does, the connection is down: it waits a minute and checks again, then redoes that batch's failed sites, so an outage does not turn into a column of failures.

## Resuming

Rows are written in the frame's order. After a crash the next run skips the sites already written and carries on.
