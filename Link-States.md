# Link states

`linkstate` answers a simple question about a list of addresses: is each one still there? It sorts every URL into one state, from what [ShoutingToad](https://github.com/NDcompany/ShoutingToad) saw when it fetched the list, and follows redirects through the same files.

It was built for studies of public link lists, where "dead link" is not one thing: a domain that no longer exists, a parked page, a site that blocks bots and a resolver that hiccupped for a second all look alike in a raw status code.

## 1. Fetch the list with ShoutingToad

Put the URLs in a text file, one per line, and run ShoutingToad in list mode with only the `internal` export:

```sh
shouting-toad list urls.txt --out st --exports internal \
  --no-external --no-resources --no-sitemaps
```

`--no-external`, `--no-resources` and `--no-sitemaps` keep ShoutingToad to the addresses you listed (and their redirects) instead of crawling everything they link to.

## 2. Sort them

```text
$ nosyjackdaw linkstate --internal st/internal.csv --urls urls.txt --text-only-suffix .txt --out states
alive	6
error	1
gone	1
rows=8 into states
```

| Option | What it does |
|---|---|
| `--internal` | ShoutingToad `internal.csv` files. Repeat it to read several crawls together. |
| `--urls` | The URLs to report, one per line. Without it, every address in the files is reported. |
| `--text-only-suffix` | A URL ending that must be served as plain text, such as `.txt` for `llms.txt` or `robots.txt`. Repeatable. |
| `--out` | The folder for the result, a Parquet dataset |

## The states

| State | Meaning |
|---|---|
| `alive` | Answered with a 2xx status, after any redirects |
| `parked` | Answered 2xx, but the title says the domain is parked or for sale |
| `wrong_type` | A `--text-only-suffix` address answered with something other than plain text, usually a single-page app serving its HTML for every path |
| `gone` | No answer at all: the domain does not resolve or the connection failed |
| `blocked` | 401, 403, 429 or 503, a robots.txt refusal, rate limiting or a bot check |
| `temp_fail` | A temporary failure on our side, such as a DNS time-out or a local error. Rerun these; never count them as dead. |
| `error` | Any other status, such as 404 or 500, or more than 5 redirects |
| `redirect_off_list` | Redirects to an address that is not in the crawl files |
| `missing` | The URL is not in the crawl files at all |

The result has one row per URL: `url`, `final_url` (after redirects), `state`, `status_code` and `reason`. From the run above:

| url | state | status_code | reason |
|---|---|---|---|
| `http://github.com/` | alive | 200 | OK (final URL `https://github.com/`) |
| `https://ndcompany.in/llms.txt` | alive | 200 | OK |
| `https://books.toscrape.com/llms.txt` | error | 404 | Not Found |
| `https://this-domain-does-not-exist-nosyjackdaw.example/` | gone | 0 | No such host is known (`dns_nxdomain`) |

The dataset is plain Parquet, so any tool that reads Parquet can open it, DuckDB included:

```sql
SELECT state, count(*) FROM 'states/part-*.parquet' GROUP BY 1;
```

## Why temp_fail is its own state

We learned this in our December 2026 studies: when a resolver fails for a moment in the middle of a long crawl, every address fetched in that moment looks like a dead domain. ShoutingToad marks those errors as temporary, and `linkstate` keeps them apart, so you fetch them again instead of counting live sites as gone.
