# Git snapshots

Many public datasets live in git repositories and change a little every month: lists of companies, registries, link collections. `snapshot git` saves some files of such a repository as they were at the end of each month, so you can study how they changed.

```sh
nosyjackdaw snapshot git --repo URL_OR_PATH --path FILE_OR_FOLDER \
  --from YYYY-MM --to YYYY-MM --out DIR
```

| Option | What it does |
|---|---|
| `--repo` | The repository's URL, or a local path |
| `--path` | A file or folder to keep. Repeat it for more. |
| `--from`, `--to` | The first and last month, both included |
| `--out` | The output folder |
| `--branch` | The branch to follow. Default: the repository's default branch. |

## A real run

The [country-codes dataset](https://github.com/datasets/country-codes) keeps one CSV of the world's country codes. Its first half of 2025, on 14 December 2026:

```text
$ nosyjackdaw snapshot git --repo https://github.com/datasets/country-codes \
    --path data/country-codes.csv --from 2025-01 --to 2025-06 --out snapshots/country-codes
2025-01	730efecba2b1	2025-01-06T12:28:07+05:00	saved
2025-02	730efecba2b1	2025-01-06T12:28:07+05:00	saved
2025-03	d2de39aba97a	2025-03-01T01:46:57Z	saved
2025-04	b6297ece36b1	2025-04-01T01:57:30Z	saved
2025-05	b6297ece36b1	2025-04-01T01:57:30Z	saved
2025-06	52552b8f600b	2025-06-01T02:12:11Z	saved
6 months into snapshots/country-codes
```

It took under four seconds. Each line is a month, the commit that was current at the end of that month, that commit's date, and what happened. February and May show the same commit as the month before because nothing changed in those months.

## What it writes

```text
snapshots/country-codes/
  repo.git/         a bare clone, kept for the next run
  2025-01.tar       the chosen paths as they were at the end of January
  2025-02.tar
  ...
  snapshots.csv     month, commit, commit_date, file
```

The repository is cloned once, bare (no working copy), and only fetched on later runs. Each month's files are written with `git archive` into a `.tar` file. A month that already has its file is skipped, so extending the range later costs only the new months:

```text
$ nosyjackdaw snapshot git ... --from 2025-01 --to 2025-07 --out snapshots/country-codes
2025-01	730efecba2b1	2025-01-06T12:28:07+05:00	already saved
...
2025-07	52552b8f600b	2025-06-01T02:12:11Z	saved
7 months into snapshots/country-codes
```

It needs `git` on your `PATH`.

## Tips

- Keep `--path` narrow. A whole repository per month adds up quickly.
- The end of a month is midnight UTC on the first of the next month, judged by commit date. Months before the repository's first commit are left out.
