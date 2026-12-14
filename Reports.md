# Reports

`report build` turns the CSV files of an [analysis](Analyze-and-Query) into a report you can share: an HTML page with charts and tables, a copy of each CSV, and a plain-text summary.

```sh
nosyjackdaw report build REPORT.toml --analysis-dir analysis --out-dir reports/NAME
```

## A report file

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

| Key | Where | What it does |
|---|---|---|
| `title` | top | The report's heading |
| `intro` | top | An optional opening paragraph |
| `heading` | section | The section's heading |
| `text` | section | An optional paragraph under the heading |
| `query` | section | The CSV to show, by name without `.csv` |
| `chart` | section | `bar` (horizontal), `column` (vertical) or `none` (the default) |
| `label_col` | section | The column that names each bar |
| `value_col` | section | The column with the numbers |
| `table` | section | Show the data as a table too. Default `true`. |
| `max_rows` | section | How many rows the chart and table show |

## A real build

```text
$ nosyjackdaw report build reports/email-security-demo.toml --analysis-dir analysis --out-dir reports/email-security-demo
reports/email-security-demo/spf-by-policy.csv
reports/email-security-demo/dmarc-by-policy.csv
reports/email-security-demo/certificate-issuers.csv
reports/email-security-demo/report.html
reports/email-security-demo/summary.txt
```

![The demo report open in a browser: the title, the intro line and a bar chart of SPF policies with its table](images/report-html.png)

`report.html` is one file with the charts drawn in SVG and no scripts or outside requests, so it opens anywhere and can be attached to an email. The CSV files sit beside it for anyone who wants the numbers. `summary.txt` gives each section's heading and figures as plain text, ready to paste into a message. Its first section:

```text
SPF policy
How each site's SPF record ends: -all rejects mail from servers it does not list, ~all only marks it.
~all: 4 (40.0%)
no SPF: 4 (40.0%)
-all: 2 (20.0%)
Total rows: 3
```

## Tips

- Write the `text` of each section as what the chart shows, in a sentence a reader can check against the bars.
- Say when and how the data was collected in `intro`: the date, the list of sites and the method.
- Keep one report file per study, next to its study file, so a new wave needs only `analyze run` and `report build`.
