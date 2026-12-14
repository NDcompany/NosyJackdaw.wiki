# The desktop app

`nosyjackdaw-app` is a window onto the same jobs, datasets and queue as the command line. You can run a whole study from it: watch jobs, look at a frame, classify sites, score hand checks, query the data and build a report. It ships in the release zip and tarball next to `nosyjackdaw`.

![The Jobs tab: four jobs with their schedule and status, one marked WAITING ON A HUMAN, and below them the selected job's stages with rows, parts and state](images/app-jobs-waiting.png)

## Start it

On Windows, run `nosyjackdaw-app.exe` from the folder you unzipped. On Linux, run `./nosyjackdaw-app` from the folder you extracted. To build it from source:

```sh
cargo build --release --features gui --bin nosyjackdaw-app
```

The app does not start jobs by itself. **Start** asks the [queue](Queue) to run a job, so keep `nosyjackdaw queue run` going (or its systemd unit, see [Unattended machines](Unattended-Machines)) with the same jobs and state folders.

## Folders

The app reads five folders. Set them on the [Settings tab](App-Query-Report-Log-Settings#settings).

| Folder | Holds | Default |
|---|---|---|
| Jobs | Job files (`*.toml`) | `<home>/NosyJackdaw/jobs` |
| State | Queue state, requests, controls and logs | `<home>/NosyJackdaw/state` |
| Data | Every job's datasets | `<home>/NosyJackdaw/data` |
| Templates | Job templates | `<home>/NosyJackdaw/templates` |
| Reports | Report files (`*.toml`) | `<home>/NosyJackdaw/reports` |

They are saved in `app.json`: `%APPDATA%\nosyjackdaw\app.json` on Windows, `~/.config/nosyjackdaw/app.json` on Linux (or under `$XDG_CONFIG_HOME`). Point them at the folders your queue uses, or the app will show nothing.

## Tabs

| Tab | What it does | Page |
|---|---|---|
| Jobs | Every job, its status and actions; a selected job's stages, gate, wave and log | [Jobs tab](App-Jobs-Tab) |
| Log | A job's log, refreshed every 3 seconds | [Query, Report, Log, Settings](App-Query-Report-Log-Settings#log) |
| Frames | A job's frame: row count, the first 200 sites and the top 50 labels | [Frames tab](App-Frames-Tab) |
| Classify | Run classify, see confirmed classes, draw, score and apply hand checks | [Classify tab](App-Classify-Tab) |
| Query | Read-only SQL over any job's datasets | [Query, Report, Log, Settings](App-Query-Report-Log-Settings#query) |
| Report | Build a report from a job's analysis | [Query, Report, Log, Settings](App-Query-Report-Log-Settings#report) |
| Settings | The five folders | [Query, Report, Log, Settings](App-Query-Report-Log-Settings#settings) |

Slow work (loading a frame, classifying, scoring, queries, reports) runs in the background, so the window stays responsive. Errors show in red next to the button that started the work.

## Scripted screenshots

The screenshots in this guide were taken by the app itself. Set `NOSYJACKDAW_SCRIPT` to a list of steps separated by `;` and the app runs them, saves PNG files and exits. It saves no settings while it does this.

```sh
NOSYJACKDAW_WINDOW=1440x900 \
NOSYJACKDAW_SCRIPT="view:jobs; select:practice-sites; shot:jobs.png; view:frames; job:luxembourg-bakeries; until:idle; shot:frames.png" \
  nosyjackdaw-app
```

`NOSYJACKDAW_JOBS_DIR`, `NOSYJACKDAW_STATE_DIR`, `NOSYJACKDAW_DATA_DIR`, `NOSYJACKDAW_TEMPLATES_DIR` and `NOSYJACKDAW_REPORTS_DIR` override the saved folders for that run.

| Step | What it does |
|---|---|
| `view:<tab>` | Opens a tab: `jobs`, `log`, `frames`, `classify`, `query`, `report` or `settings` |
| `select:<job>` | Selects a job on the Jobs tab |
| `job:<job>` | Picks a job in the current tab's job list |
| `rules:<path>` | Fills the Classify tab's rules file |
| `checks:<csv>,<csv>` | Fills the list of judged hand-check files |
| `score`, `draw` | Scores or draws hand checks |
| `bind:<view>=<job>/<stage>` | Adds a dataset to the Query tab |
| `sql:<text>` | Fills the Query tab's SQL |
| `run` | The tab's main button: Run classify, Run or Build |
| `click:x,y`, `move:x,y`, `scroll:dy`, `type:<text>`, `key:<Enter, Tab or Escape>` | Mouse and keyboard input |
| `theme:dark` or `theme:light` | Switches the theme |
| `wait:<frames>` | Waits that many frames |
| `until:idle` | Waits until no background work is running (30 seconds at most) |
| `shot:<png path>` | Saves a screenshot; after the last step's screenshot the app exits |
