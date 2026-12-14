# Query, Report, Log and Settings tabs

## Query

The Query tab runs read-only SQL over any job's datasets, like [`analyze query`](Analyze-and-Query).

![The Query tab with two datasets, classify and crawl from practice-sites, a SQL query that joins them, and a three-row result](images/app-query.png)

1. Press **Add dataset** for each table you need. Give it a view name, pick the job and the stage. The stage list shows `frame`, `dns`, `tls`, `crawl` and `history`, plus `classify` and `confirmed` when the job has them.
2. Write the SQL using the view names.
3. Set **Max rows** and press **Run**.

The same rules as on the command line apply: one statement, starting with `SELECT`, `WITH`, `FROM`, `DESCRIBE`, `SHOW` or `EXPLAIN`, and no file readers.

## Report

The Report tab builds a [report](Reports) from a job's analysis.

![The Report tab for email-security-demo with the email-security-report file selected, showing the text summary: SPF policy, DMARC policy and certificate issuers with counts and shares](images/app-report.png)

Pick the job and a report file from your reports folder (**Refresh specs** reloads the list), then press **Build**. The app reads the analysis results in `<data>/<job>/analysis` (write them there with `analyze run --out-dir`), writes the report to `<data>/<job>/report` and shows the text summary. **Open report folder** opens that folder, where `report.html` and the CSV files are.

## Log

Pick a job to see its log: the queue's log for each run of that job, with the start time of each run. It refreshes every 3 seconds; **Refresh** reloads it at once.

## Settings

![The Settings tab with the five folders, each with a Browse button, and Save](images/app-settings.png)

Set the jobs, state, data, templates and reports folders, then press **Save**. See [the desktop app](Desktop-App#folders) for what each holds and where the settings are stored.
