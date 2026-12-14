# MCP server

NosyJackdaw can serve its jobs, queue and data to an AI agent over the [Model Context Protocol](https://modelcontextprotocol.io/) (MCP). The agent can list jobs, write a new job from a template, start and stop jobs, read logs, preview frames, run read-only SQL, draw hand-check samples and build reports. It cannot run arbitrary commands or write anywhere but the jobs folder and a job's report folder.

```sh
nosyjackdaw mcp --jobs-dir jobs --state-dir state --data-dir data
```

| Option | What it does |
|---|---|
| `--jobs-dir` | Job files the agent may see and start |
| `--state-dir` | The queue's state folder (see [The queue](Queue)) |
| `--data-dir` | Where job datasets live |
| `--templates-dir` | Job templates. Default: `<jobs-dir>/../templates` |
| `--reports-dir` | Report files. Default: `<jobs-dir>/../reports` |
| `--http [ADDR]` | Serve over HTTP instead of stdio, at `127.0.0.1:8787` unless you give an address |
| `--token-env VAR` | The environment variable holding the HTTP bearer token. Default `NOSYJACKDAW_MCP_TOKEN`. |

## Connect a client over stdio

Most MCP clients start the server themselves. Add an entry like this to your client's MCP settings, with absolute paths:

```json
{
  "mcpServers": {
    "nosyjackdaw": {
      "command": "/path/to/nosyjackdaw",
      "args": ["mcp",
               "--jobs-dir", "/path/to/research/jobs",
               "--state-dir", "/path/to/research/state",
               "--data-dir", "/path/to/research/data"]
    }
  }
}
```

On Windows, use the `.exe` path and either forward slashes or doubled backslashes.

## Serve over HTTP

To reach the server from another program on the same machine:

```sh
export NOSYJACKDAW_MCP_TOKEN="$(openssl rand -hex 32)"
nosyjackdaw mcp --jobs-dir jobs --state-dir state --data-dir data --http
```

- The endpoint is `http://127.0.0.1:8787/mcp`.
- Every request needs `Authorization: Bearer <token>`. The token must be at least 32 characters, or the server will not start.
- Requests from web pages on other sites are refused (an `Origin` header that is not `localhost`, `127.0.0.1` or `[::1]` gets a 403).
- Binding to an address other than the local machine prints a warning. Do not put it on the open internet.

## The tools

| Tool | What it does |
|---|---|
| `list_jobs` | Every job file with its validation result and queue state. `queue_state.waiting` is set while a job waits on a human gate. |
| `list_templates` | The job templates available |
| `create_job_from_template` | Writes and validates a new job from a template, filling in `{{id}}`, `{{question}}` and `{{owner}}` |
| `start_job` | Asks the queue to start a job on its next tick |
| `pause_job`, `resume_job`, `stop_job` | Queue controls for a running job |
| `job_status` | Queue state, running status and which datasets are complete |
| `tail_log` | The last lines of a job's log, 1 to 500 |
| `frame_preview` | The first hosts a job's frame source would give, without writing anything |
| `sql_query` | One read-only SQL query over completed datasets, up to 1,000 rows. The same rules as [`analyze query`](Analyze-and-Query#what-sql-is-allowed) apply. |
| `sample_for_hand_checks` | A seeded random sample of up to 100 rows from a completed dataset |
| `report` | Builds a report from `<data>/<job>/analysis` into `<data>/<job>/report` using a report file from the reports folder |

A template is an ordinary job file with placeholders:

```toml
id = "{{id}}"
owner = "{{owner}}"
question = "{{question}}"
resource_class = "light"
uses_common_crawl = false
retention_days = 730
stages = ["frame", "dns"]
checks = ["spf", "dmarc"]

[frame]
source = "file"
path = "frames/sample.txt"
limit = 10000

[schedule]
every = "monthly"

[output]
dir = "results/{{id}}"
formats = ["parquet", "html"]
```

## A real exchange

These are the server's actual answers, over stdio, on 14 December 2026 (long lines shortened).

Asking for the jobs:

```json
{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"list_jobs","arguments":{}}}
```

```json
{"jobs": [
  {"id": "email-security-demo", "file": "email-security-demo.toml", "valid": true, "errors": [],
   "owner": "N&D Co.",
   "question": "Do these sites publish SPF and DMARC records, and who issued their certificates?",
   "resource_class": "light", "schedule": {"every": "monthly", "start": "2027-01-01"},
   "queue_state": null},
  ...
]}
```

Asking a question of the data:

```json
{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"sql_query","arguments":{
  "sql":"SELECT dmarc_policy, count(*) AS sites FROM dns GROUP BY 1 ORDER BY 2 DESC",
  "datasets":[{"name":"dns","job":"email-security-demo","stage":"dns","wave":"2026-12-14"}]}}}
```

```json
{"columns": ["dmarc_policy", "sites"],
 "rows": [["none", "3"], ["", "3"], ["reject", "3"], ["quarantine", "1"]],
 "truncated": false}
```

## What an agent cannot do

- Run shell commands, or start a stage outside the queue
- Write SQL that changes anything, reads files directly or attaches databases
- Write a job file except through a template, and only after the result validates
- Read files outside the folders you gave it

You stay in charge of what the agent studies: it can only start jobs that are in the jobs folder, and every job still obeys robots.txt and the queue's limits.
