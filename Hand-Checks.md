# Hand checks

A class is only worth reporting if it is right. A hand check measures that: you draw a random sample of sites from each class, look at each one yourself and mark it right or wrong. NosyJackdaw scores the marks against a pass mark and only lets the study go on once every class passes.

The three commands:

```sh
nosyjackdaw handcheck draw  JOB.toml --data-dir data --seed 2026 --out check-1.csv
nosyjackdaw handcheck score JOB.toml --data-dir data --check check-1.csv
nosyjackdaw handcheck apply JOB.toml --data-dir data --verdict check-1.csv
```

## 1. Draw a sample

```text
$ nosyjackdaw handcheck draw jobs/practice-sites.toml --data-dir data --seed 2026 --n 25 --out check-1.csv
drew 3 rows (seed 2026) into check-1.csv
```

It draws up to `--n` sites per class (default 25) from the [classify](Classify) results. The same seed always gives the same sample, so a check can be repeated; use a new seed for each later draw (2026, then 2027, then 2028).

The CSV has one row per site:

| Column | What it holds |
|---|---|
| `class` | The class the rules gave |
| `host` | The site |
| `ident` | Title, description and first h1 |
| `text` | The start of the page's text |
| `correct` | Empty. You fill it in. |

## 2. Judge it

Open the CSV in a spreadsheet. For each row, decide whether the site really belongs in its class, opening the site when the text is not enough, and put `y` or `n` in `correct` (`yes`, `no`, `1`, `0`, `true` and `false` work too). Save it as CSV.

Judge what the site is, not whether the rule was reasonable. A wedding venue caught by a "ballroom dancing" rule is wrong, however understandable the mistake.

## 3. Score it

```text
$ nosyjackdaw handcheck score jobs/practice-sites.toml --data-dir data --check check-1.csv
agency	1/1 judged	1 correct (need 1)	pass
bookshop	1/1 judged	1 correct (need 1)	pass
quotes	1/1 judged	1 correct (need 1)	pass
all 3 classes passed: gate opened (data/practice-sites/handcheck.done)
```

A class passes when every drawn site is judged and enough are correct. The pass mark is 22 of 25 by default (`--pass 22 --of 25`), scaled to the sample: a class with only 15 sites needs 14, rounded up.

When every class passes, `score` writes the job's gate file (see [Running jobs, waves and gates](Running-Jobs-and-Waves)) and the study can go on. Otherwise it exits with code 1 and prints which classes failed.

## When a class fails

1. Read the wrong rows. Usually one word pulls in the wrong trade.
2. Fix the rule (`not`, `need` or `siblings`) and run `classify run` again. No new crawl is needed.
3. Draw a fresh sample with a new seed, leaving out the sites you already judged:

   ```sh
   nosyjackdaw handcheck draw JOB.toml --data-dir data --seed 2027 \
     --exclude check-1.csv --out check-2.csv
   ```

   `--exclude` takes earlier check CSVs; `--exclude-list` takes plain text files with one URL or host per line. Sites are matched by registered domain, so no site is judged twice.

4. Score all the files together, oldest first. For each class, the last file that holds it decides:

   ```sh
   nosyjackdaw handcheck score JOB.toml --data-dir data --check check-1.csv --check check-2.csv
   ```

If a class keeps failing, check it in full instead of sampling it:

```sh
nosyjackdaw handcheck draw JOB.toml --data-dir data --seed 2028 --full solar --out check-solar.csv
```

`--full CLASS` writes every site of that class (judged sites included), so you can judge the lot.

Classes in a check file that this classify run no longer produces are listed as "not in this classify run, not gating" and do not block the gate.

## 4. Apply the verdicts

```text
$ nosyjackdaw handcheck apply jobs/practice-sites.toml --data-dir data --verdict check-1.csv
confirmed=3 dropped_as_wrong=0 into data/practice-sites/confirmed
```

`apply` writes the **confirmed** set, `<data>/<job>/confirmed/` (`host`, `url`, `class`): every classified site except the ones a check judged wrong. Where several files judge the same site, the last one decides. Studies then use `confirmed` instead of `classify`, so no site you marked wrong is counted.

Check files from other tools work too, as long as they have a class column (`class` or `industry`), a site column (`host` or `site`) and `correct`.

## Gating a job on the check

Add a gate to the job so its later stages wait for the check:

```toml
[gate]
file = "practice-sites/handcheck.done"
before = "analyze"
```

```text
$ nosyjackdaw job run jobs/practice-sites.toml --data-dir data
frame already done
rows=9 parts=1
WAITING ON A HUMAN: practice-sites stops before Analyze until data/practice-sites/handcheck.done exists
```

`handcheck score` writes that file once every class passes. See [Running jobs, waves and gates](Running-Jobs-and-Waves#gates).

## Why this matters

In our 2026 industries study, rules that looked sensible failed their first checks: "mechanical" pulled other trades in with mechanics, "ballroom" pulled event venues into the wrong class, and civil-law notaries had to be tried before lawyers. The checks found what reading the rules never did.
