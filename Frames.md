# Frames

A frame is the list of sites a study looks at. It is always the first stage. Every later stage reads the frame, so a study is only as good as its frame.

```sh
nosyjackdaw frame preview JOB.toml --data-dir data --n 20   # print the first sites, write nothing
nosyjackdaw frame build   JOB.toml --data-dir data          # write the frame dataset
```

The frame is written to `<data>/<job id>/frame/` as Parquet with three columns:

| Column | What it holds |
|---|---|
| `host` | The site's host name, lower case, without scheme, port, path or trailing dot |
| `label` | An optional label: a candidate class, an OpenStreetMap area or a package name |
| `source` | Where the row came from: `file`, `past_results`, `common_crawl`, `osm` or `list_api` |

Hosts are de-duplicated. A frame that is already complete (it has a `DONE` marker) is not built again; delete the `frame` folder to rebuild it.

## From a file

```toml
[frame]
source = "file"
path = "frames/sites.txt"
limit = 10000          # optional
```

One site per line. A line may be a bare host (`example.com`) or a full URL (`https://Example.com:8080/page`); both become `example.com`. Blank lines and lines starting with `#` are skipped.

To carry a label, make the file tab-separated and name the label's column, counted from 1:

```toml
[frame]
source = "file"
path = "frames/practice.tsv"
label_column = 2
```

```text
books.toscrape.com	bookshop
quotes.toscrape.com	quotes
ndcompany.in	agency
```

```text
$ nosyjackdaw frame preview jobs/practice-sites.toml --data-dir data
books.toscrape.com	bookshop
quotes.toscrape.com	quotes
ndcompany.in	agency
$ nosyjackdaw frame build jobs/practice-sites.toml --data-dir data
rows=3 parts=1
```

A label can list several candidate classes separated by commas (`dentist,orthodontist`). [Classify](Classify) then only tries those classes for that site, which is how a frame built from business directories keeps a dentist from being read as a lawyer.

## From an earlier job

```toml
[frame]
source = "past_results"
job = "email-security-2026-12"
```

Reuses the frame of another job in the same data directory. Use it to study the same sites again with different checks.

## From Common Crawl

```toml
uses_common_crawl = true

[frame]
source = "common_crawl"
rules = "frames/cc-rules.toml"
limit = 50000
```

This source reads Common Crawl's host-level web graph: the vertex files (`.txt` or `.txt.gz`) list every host Common Crawl saw, written in reverse (`com.example.www`). Download them from Common Crawl yourself and pass them with `--graph`:

```sh
nosyjackdaw frame build jobs/nl-shops.toml --data-dir data \
  --graph cc-main-2026-oct-nov-dec-host-vertices.txt.gz --sample 20
```

`--sample 20` keeps roughly 1 host in 20, which makes a random sample of a very large list.

The rules file decides which hosts are kept:

```toml
[filter]
tlds = ["nl", "be"]        # keep only these top-level domains (optional)
min_labels = 2             # at least this many dot-separated parts (default 2)
exclude = ['^(www\.)?(google|facebook)\.']   # regexes of hosts to drop

[[rule]]
label = "shop"
patterns = ['winkel', 'shop', 'webshop']

[[rule]]
label = "bakery"
patterns = ['bakker', 'bakery']
```

A host must pass the filter. If there are `[[rule]]` blocks, it must also match one of them, and the first rule that matches gives its label. With no rules, every host that passes the filter is kept, without a label.

Common Crawl files are large. The queue runs only one job that reads Common Crawl at a time, so two readers never share one internet line.

## From OpenStreetMap

```toml
[frame]
source = "osm"
areas = ["ISO3166-1=LU"]
select = 'nwr(area.a)["shop"~"bakery|pastry"]["website"]'
endpoints = ["https://overpass-api.de/api/interpreter",
             "https://maps.mail.ru/osm/tools/overpass/api/interpreter"]
min_interval_secs = 10
```

This source asks the [Overpass API](https://wiki.openstreetmap.org/wiki/Overpass_API) for places in OpenStreetMap and keeps the website each one lists.

| Key | What it does |
|---|---|
| `areas` | One or more boundary areas as `key=value`, usually `ISO3166-1=<country code>` or `ISO3166-2=<region code>`. Each area becomes one query. |
| `select` | An Overpass QL statement that searches inside the area. It must contain `(area.a)`. |
| `endpoints` | Overpass servers to use, tried in turn. Default: `https://overpass-api.de/api/interpreter`. |
| `min_interval_secs` | Seconds to wait between requests. Default 10. Public Overpass servers are shared; please keep it there or higher. |
| `max_split_depth` | How many times an area may be cut into four when its query is too big. Default 4. |

The website is read from the `website`, `contact:website` or `url` tag. Links to social networks, link-in-bio pages, map and review sites are dropped, because they are not the business's own site.

A real run, on 14 December 2026:

```text
$ nosyjackdaw frame build jobs/luxembourg-bakeries.toml --data-dir data
rows=30 parts=1 osm_skipped=0
$ nosyjackdaw frame preview jobs/luxembourg-bakeries.toml --data-dir data --n 5
boulangeriebrisbois.lu	ISO3166-1=LU
www.bagelstein.com	ISO3166-1=LU
www.fischer.lu	ISO3166-1=LU
www.gerard.lu	ISO3166-1=LU
patisserie-hoffmann.lu	ISO3166-1=LU
```

When a query times out or the server says it is too big, NosyJackdaw looks up the area's bounding box and runs the query on each quarter, then on quarters of those, up to `max_split_depth` times. Network errors and busy servers are retried with waits that grow longer, up to 12 tries. Anything it still cannot fetch is written to `<data>/<job>/osm-skipped.txt` (area, box and reason) and counted in `osm_skipped=`, so a gap in the frame is never silent.

Every answer is cached under `<data>/<job>/osm-cache/`, so a run that stops halfway picks up without asking Overpass again.

## From a list API

```toml
[frame]
source = "list_api"
url = "https://packages.ecosyste.ms/api/v1/registries/crates.io/packages?created_after={lo}&created_before={hi_next}&page={page}&per_page={per_page}"
range = ["2026-12-01", "2026-12-07"]
per_page = 100
max_page = 10
items = "/"
url_field = "/homepage"
label_field = "/name"
min_interval_secs = 1
```

Many package registries and code hosts have an API that lists items between two dates or two numbers, a page at a time, but stops after a fixed number of pages. This source pages through such an API and, when a range hits the cap, cuts it in half and asks for each half, until every part fits.

| Key | What it does |
|---|---|
| `url` | The request address, with placeholders. It must hold `{lo}`, `{hi}` or `{hi_next}`, and `{page}`. |
| `range` | Two dates (`YYYY-MM-DD`) or two whole numbers: the first and last value to cover, both included. |
| `per_page` | Items asked for per page (default 100), filled into `{per_page}`. |
| `max_page` | The last page the API serves. A full last page means the range holds more than the API will list, so it is split. |
| `items` | A JSON pointer to the list inside each answer. `/` (the default) means the answer is the list. |
| `url_field` | A JSON pointer, inside each item, to the URL or host that becomes the frame's host. |
| `label_field` | An optional JSON pointer, inside each item, to its label. |
| `min_interval_secs` | Seconds between requests (default 1). |

Placeholders: `{lo}` and `{hi}` are the first and last value of the current part; `{hi_next}` is the day (or number) after `{hi}`, for APIs whose upper bound leaves the value itself out, such as `created_before`; `{page}` counts from 1.

A real run, on 14 December 2026, over crates published on crates.io in the first week of December:

```text
$ nosyjackdaw frame build jobs/new-crates.toml --data-dir data
rows=386 parts=1 list_api_capped=0
$ nosyjackdaw frame preview jobs/new-crates.toml --data-dir data --n 5
plumbset.app	plumbset-ifc
lettermint.co	lettermint-laravel
github.com	podvm-windows
legitphp.com	legit-hashes
jobjourney.me	jobjourney-mcp
```

It made 122 requests. Busy answers (429, 502, 503, 504) and dropped connections are retried up to 12 times, waiting a minute longer each time, up to 15 minutes. Answers are cached under `<data>/<job>/list-api-cache/`, and every item seen is kept in `<data>/<job>/list-api-items.ndjson.gz`. When a range is a single day or number and still fills every page, it cannot be split further: it goes into `list-api-capped.txt` with the number of items kept, and `list_api_capped=` counts it.

Hosts are de-duplicated, so many packages that name `github.com` as their homepage become one row. Point `url_field` at a field that holds each project's own site if you need one row per project.

## Tips

- Run `frame preview` before `frame build`. It shows what the source returns without writing anything.
- A scheduled job freezes its frame after the first run, so every wave studies the same sites. See [Running jobs, waves and gates](Running-Jobs-and-Waves).
- An empty frame (zero rows) is valid but leaves nothing to query. Check the area, the `select` statement or the range.
