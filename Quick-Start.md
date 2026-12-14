# Quick start

This walk-through runs a small study from start to finish: ten well-known sites, their SPF and DMARC records, who issued their certificates, and an HTML report. It takes about five minutes and needs no crawler.

Every output below is real. It was recorded on 14 December 2026.

## 1. Make a folder and a list of sites

```text
research/
  frames/sites.txt
  jobs/email-security-demo.toml
  studies/email-security-demo.toml
  reports/email-security-demo.toml
```

`frames/sites.txt` holds one host per line:

```text
ndcompany.in
toscrape.com
books.toscrape.com
quotes.toscrape.com
example.com
example.org
python.org
rust-lang.org
wikipedia.org
github.com
```

## 2. Write the job file

`jobs/email-security-demo.toml`:

```toml
id = "email-security-demo"
owner = "N&D Co."
question = "Do these sites publish SPF and DMARC records, and who issued their certificates?"
resource_class = "light"
uses_common_crawl = false
retention_days = 365
stages = ["frame", "dns", "tls"]
checks = ["spf", "dmarc", "tls"]

[frame]
source = "file"
path = "frames/sites.txt"

[schedule]
every = "monthly"
start = "2027-01-01"

[output]
dir = "results/email-security-demo"
formats = ["parquet", "csv", "html", "text"]
```

[Job files](Job-Files) explains every key. Check the file before you run anything:

```text
$ nosyjackdaw job validate jobs/email-security-demo.toml
ok: jobs/email-security-demo.toml (email-security-demo)
```

## 3. Run the stages

`job run` runs the stages in order. Because this job has a schedule, each run is a dated **wave**, so next month's run sits beside this one instead of over it.

```text
$ nosyjackdaw job run jobs/email-security-demo.toml --data-dir data
wave 2026-12-14 (frame frozen at data/email-security-demo/frame)
rows=10 parts=1
rows=10 parts=1
rows=10 parts=1
```

The three lines are the frame, the DNS records and the TLS handshakes. You can also run each stage on its own with `frame build`, `dns run` and `tls run`.

## 4. Look at the data

Every stage is a Parquet dataset. Ask it questions in SQL with `analyze query`. Name each dataset as `NAME=JOB/STAGE`, or `NAME=JOB@YYYY-MM-DD/STAGE` for one wave:

```text
$ nosyjackdaw analyze query --data-dir data \
    --dataset tls=email-security-demo@2026-12-14/tls \
    --sql "SELECT host, status, protocol, issuer_org, days_left FROM tls ORDER BY host"
host	status	protocol	issuer_org	days_left
books.toscrape.com	ok	TLSv1.3	Let's Encrypt	70
example.com	ok	TLSv1.3	SSL Corporation	70
example.org	ok	TLSv1.3	SSL Corporation	70
github.com	ok	TLSv1.3	Sectigo Limited	44
ndcompany.in	ok	TLSv1.3	Google Trust Services	43
python.org	ok	TLSv1.3	GlobalSign nv-sa	61
quotes.toscrape.com	ok	TLSv1.3	Let's Encrypt	70
rust-lang.org	ok	TLSv1.3	Let's Encrypt	66
toscrape.com	ok	TLSv1.3	Let's Encrypt	70
wikipedia.org	ok	TLSv1.3	Let's Encrypt	79
```

## 5. Save the questions in a study file

`studies/email-security-demo.toml` keeps the datasets and queries together, so the analysis can be run again on the next wave:

```toml
name = "email-security-demo"

[[dataset]]
name = "dns"
job = "email-security-demo"
wave = "2026-12-14"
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
name = "dmarc-by-policy"
sql = "SELECT coalesce(dmarc_policy, 'no DMARC') AS policy, count(*) AS sites FROM dns GROUP BY 1 ORDER BY 2 DESC"

[[query]]
name = "certificate-issuers"
sql = "SELECT coalesce(issuer_org, 'none') AS issuer, count(*) AS sites FROM tls GROUP BY 1 ORDER BY 2 DESC"
```

```text
$ nosyjackdaw analyze run studies/email-security-demo.toml --data-dir data --out-dir analysis
spf-by-policy: 3 rows
dmarc-by-policy: 4 rows
certificate-issuers: 5 rows
```

Each query becomes a CSV file in `analysis/`.

## 6. Build the report

`reports/email-security-demo.toml` turns those CSV files into a page with charts:

```toml
title = "Email security of ten well-known sites"
intro = "SPF, DMARC and certificate issuers for a small demo list, collected by NosyJackdaw on 14 December 2026."

[[section]]
heading = "SPF policy"
text = "How each site's SPF record ends: -all rejects mail from servers it does not list, ~all only marks it."
query = "spf-by-policy"
chart = "bar"
label_col = "policy"
value_col = "sites"

[[section]]
heading = "DMARC policy"
text = "What each site's DMARC record asks receivers to do with mail that fails."
query = "dmarc-by-policy"
chart = "bar"
label_col = "policy"
value_col = "sites"

[[section]]
heading = "Certificate issuers"
text = "The organisation that issued each site's TLS certificate."
query = "certificate-issuers"
chart = "bar"
label_col = "issuer"
value_col = "sites"
```

```text
$ nosyjackdaw report build reports/email-security-demo.toml --analysis-dir analysis --out-dir reports/email-security-demo
reports/email-security-demo/spf-by-policy.csv
reports/email-security-demo/dmarc-by-policy.csv
reports/email-security-demo/certificate-issuers.csv
reports/email-security-demo/report.html
reports/email-security-demo/summary.txt
```

Open `report.html` in a browser. It has one bar chart and one table per section, drawn as plain SVG with no scripts.

In this list, 4 sites end their SPF record with `~all`, 2 with `-all` and 4 publish no SPF record. 3 sites ask receivers to reject mail that fails DMARC, 1 to quarantine it, 3 publish a `none` policy and 3 publish no DMARC record. Let's Encrypt issued 5 of the 10 certificates.

## Where to go next

- Study real websites with a crawl: [Crawl](Crawl), then [Classify](Classify) and [Hand checks](Hand-Checks).
- Build a list of sites from OpenStreetMap, Common Crawl or a package registry: [Frames](Frames).
- Run studies every month without touching them: [Running jobs, waves and gates](Running-Jobs-and-Waves) and [The queue](Queue).
