# Jobs tab

The Jobs tab lists every job file in your jobs folder, with what the queue knows about it.

![The Jobs tab with practice-sites selected: its status reads WAITING ON A HUMAN, and the panel below shows the gate file as missing, four datasets that are done and the last lines of its log](images/app-jobs-waiting.png)

| Column | Shows |
|---|---|
| ID | The job's `id`. Click it to open the job's detail panel |
| Question | The job's `question` |
| Class | `light` or `heavy` (the [queue](Queue) runs one heavy job at a time) |
| Schedule | `manual`, or how often it runs and from when |
| Status | `valid`, or what is wrong with the job file; then `running`, `paused` or **WAITING ON A HUMAN** |
| Last result | `ok`, `failed` or `-` for a job that has not finished a run |
| Actions | Start, Pause, Resume and Stop, sent to the queue |

**Refresh** reloads the list. The tab also refreshes itself every 3 seconds.

## Waiting on a human

A job with a [gate](Running-Jobs-and-Waves#gates) stops before the gated stage until a person creates the gate file, usually by passing [hand checks](Hand-Checks). The queue then marks it as waiting, and the tab shows **WAITING ON A HUMAN** in red. Hover over it to see which file is missing and which stage waits for it. The queue tries the job again every hour, so you only need to create the file: score the hand checks on the [Classify tab](App-Classify-Tab) and it is written for you when every class passes.

## Job detail

Click a job's ID to see, under the list:

- **Gate**: the gate file, whether it is there, and the stage it holds back.
- **Wave**: for a job with a schedule, the newest dated wave. Its datasets are read from that wave; the frame is always the frozen one.
- **Stages**: one row per dataset: `frame`, `dns`, `tls`, `crawl`, `history`, and `classify` and `confirmed` once they exist. Each row shows the dataset folder, rows, parts and state: `done`, `in progress` or `missing`. Counts come from the Parquet file headers, so this stays quick on large datasets, and a running stage shows its rows growing.
- **Recent log**: the last lines of the job's log.

## Start, pause, resume, stop

The buttons write a request or a control for the [queue](Queue), the same as `nosyjackdaw queue request`, `pause`, `resume` and `stop`. Nothing happens until the queue picks it up on its next tick, so the queue must be running.
