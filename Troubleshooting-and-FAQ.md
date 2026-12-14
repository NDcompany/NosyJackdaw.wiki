# Troubleshooting and FAQ

## Error messages

### `dataset is missing DONE marker: data/<job>/<stage>`

The stage has not finished, or you named the wrong place. Two common causes:

- **The stage is still running or stopped halfway.** Run it again; it resumes.
- **You named a wave that does not hold that stage complete.** List the waves with `ls data/<job>/waves`, or leave the wave out to read the newest complete one. See [Running jobs, waves and gates](Running-Jobs-and-Waves#waves).

### A query returns no rows

A stage can finish with zero rows: `count(*)` is then 0. For a frame, check the source: an OpenStreetMap `select` that matches nothing, an area code with a typo, or a list API range with no items. Use `frame preview` to see what the source returns.

### `ShoutingToad binary not found: set SHOUTING_TOAD_BIN or put shouting-toad on PATH`

The crawl, history and link-state work needs [ShoutingToad](https://github.com/NDcompany/ShoutingToad). Install it and set `SHOUTING_TOAD_BIN` to the program's full path. See [Installation](Installation#shoutingtoad-for-crawls).

### `WAITING ON A HUMAN: ... stops before ... until ... exists` and exit code 3

Not an error. The job has a [gate](Running-Jobs-and-Waves#gates) and its file does not exist yet. Finish the [hand check](Hand-Checks) (`handcheck score` writes the file when every class passes).

### `skipped: ... GB free, under the 40 GB floor`

The data disk is nearly full, so the run was skipped on purpose. Free some space, or pass a lower `--min-free-gb`.

### `heavy jobs may run at most weekly`

A `heavy` job cannot be `daily`. Make it `weekly` or less often, or make it `light` if it really is small.

### `statement must start with SELECT, WITH, FROM, DESCRIBE, SHOW or EXPLAIN` or `forbidden SQL keyword`

Analysis SQL is read-only. Bind datasets with `--dataset` instead of reading files in SQL, and run one statement at a time. See [Analyze and query](Analyze-and-Query#what-sql-is-allowed).

### `osm_skipped=` is more than 0

Some OpenStreetMap areas could not be fetched even after splitting and retrying. `<data>/<job>/osm-skipped.txt` lists each one with its box and reason. Run `frame build` again later, when the Overpass servers are less busy, or add a second server under `endpoints`; answers already fetched come from the cache.

### `list_api_capped=` is more than 0

A single day (or number) of the range holds more items than the API will list, so some items are missing. `<data>/<job>/list-api-capped.txt` names those days. Narrow the query (an extra filter in the URL) or accept the gap and say so in your report.

## Building

### The first build takes very long

DuckDB is compiled into NosyJackdaw from source. Expect 12 to 40 minutes the first time; later builds take seconds to minutes.

### The build runs out of memory

Limit parallel jobs: `CARGO_BUILD_JOBS=2 cargo build --release`.

### After stopping a build: "required to be available in rlib format"

A build that was killed can leave broken files behind. Run `cargo clean -p nosyjackdaw` (or delete `target/`) and build again.

### Windows says the program is from an unknown publisher

The release builds are not signed yet. Check the file against `SHA256SUMS.txt` from the release, then choose **More info** and **Run anyway**.

## FAQ

### How many sites can it handle?

The frame, DNS, TLS and classify stages stream rows to Parquet in parts and never hold a whole stage in memory, so the limit is disk space and time, not memory. Analysis runs in DuckDB under a memory limit (1 GB by default) and spills to disk beyond it. Our own studies run on a laptop with under 8 GB of memory.

### How long does a crawl take?

Sites are crawled one after another, on purpose. Plan on seconds per site; a frame of tens of thousands of sites is an overnight or multi-day job for the [queue](Queue).

### Can I make it crawl faster?

Not by ignoring robots.txt or dodging blocks; it will not do either. You can split a large frame into several jobs and run them on different days, or crawl with ShoutingToad separately and use `classify run --from-shoutingtoad`.

### Does it work on macOS?

There is no macOS build yet. It may build from source on macOS, but we have not tested it.

### Why Parquet?

Parquet files are compact, typed and readable by almost every data tool (DuckDB, pandas, R, spreadsheets with a plug-in), so your data is never locked into NosyJackdaw.

### Can I use the data in my own tools?

Yes. Every dataset is a folder of `part-*.parquet` files with a `schema.json` and a `DONE` marker. Point any Parquet reader at the parts.

### Is it free for commercial use?

It is licensed under the AGPL-3.0-or-later. You can use it for any purpose, including paid work. If you change NosyJackdaw and let others use your changed version over a network, you must offer them its source. Read the [licence](https://github.com/NDcompany/NosyJackdaw/blob/main/LICENSE) for the details.

### Who makes it?

[N&D Co.](https://ndcompany.in), a brand and growth agency in Kolkata, India. We built it for our own research and published it so others can check our methods and run their own studies.
