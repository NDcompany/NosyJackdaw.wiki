# Classify tab

The Classify tab runs [classification](Classify) and [hand checks](Hand-Checks) for a job, the same as `classify run` and the `handcheck` commands.

![The Classify tab for practice-sites: the rules file, confirmed counts of 1 each for agency, bookshop and quotes, the hand-check draw settings, one judged file, and a score table where all three classes pass, with a green line saying the gate file was written](images/app-classify.png)

## Run classify

1. Pick a job.
2. Choose a rules file with **Browse** (see [Classify](Classify) for the format).
3. Press **Run classify**.

By default it reads the job's crawl. To classify straight from ShoutingToad crawl files instead, add them under **ShoutingToad crawl files**, as `classify run --from-shoutingtoad` does.

**Confirmed classes** shows how many sites each class holds in the job's `classify` dataset.

## Draw hand checks

Set the sample size (**n**), the **seed**, and the output CSV, then press **Draw**. Optional:

- **Full check classes**: class names, separated by commas, whose sites are all drawn instead of a sample.
- **Exclude CSVs** and **Exclude text lists**: sites you have judged before, left out of the new draw.

Open the CSV in a spreadsheet and fill the `correct` column with `y` or `n` for each row.

## Score and apply

Add the judged CSVs under **Judged CSVs**, set the pass mark (**Pass** of **of**, 22 of 25 by default) and press **Score**. The table shows, per class, how many sites were drawn, judged and correct, how many correct answers were needed, and a green **pass** or red **fail**. When every class passes, the job's gate file is written and a green line says where, so a [waiting job](App-Jobs-Tab#waiting-on-a-human) can carry on.

**Apply verdicts** writes the job's `confirmed` dataset: the classified sites minus the ones you judged wrong. It shows how many were kept and dropped.
