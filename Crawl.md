# Crawl

The crawl stage fetches each site's homepage, and optionally a few inner pages, and keeps the HTML. It is what [Classify](Classify) reads, and it is the input for any study of what sites say about themselves.

NosyJackdaw does not fetch pages itself. It runs [ShoutingToad](https://github.com/NDcompany/ShoutingToad), our open-source SEO spider, once per site, and reads back what ShoutingToad saved. Install ShoutingToad first and set `SHOUTING_TOAD_BIN` to its path, or put `shouting-toad` on your `PATH`.

## Run it

```sh
nosyjackdaw crawl run JOB.toml --data-dir data --max-pages 5
```

| Option | What it does |
|---|---|
| `--max-pages N` | Pages per site, homepage included. Default 5. `1` fetches only the homepage. |

The job must list `homepage` or `key_pages` in its `stages`. Inside `job run`, a job with `key_pages` gets 5 pages per site and a job with only `homepage` gets 1.

A real run over the three practice sites, on 14 December 2026, with `--max-pages 3`:

```text
$ nosyjackdaw crawl run jobs/practice-sites.toml --data-dir data --max-pages 3
rows=9 parts=1
```

It took 7.6 seconds.

## What it writes

`<data>/<job>/crawl/`, one row per page:

| Column | What it holds |
|---|---|
| `host` | The site |
| `url` | The page's address |
| `kind` | `homepage` for the first page, `key_page` for the others |
| `http_status` | The HTTP status code |
| `html_hash` | The SHA-256 of the page's HTML, which is its name in the HTML store |
| `status` | `ok`, or what went wrong for this site |
| `checked_at` | When the page was fetched |

```text
$ nosyjackdaw analyze query --data-dir data --dataset crawl=practice-sites/crawl \
    --sql "SELECT host, url, kind, http_status, status FROM crawl ORDER BY host, kind"
host	url	kind	http_status	status
books.toscrape.com	https://books.toscrape.com/	homepage	200	ok
books.toscrape.com	https://books.toscrape.com/index.html	key_page	200	ok
books.toscrape.com	https://books.toscrape.com/catalogue/category/books_1/index.html	key_page	200	ok
ndcompany.in	https://ndcompany.in/	homepage	200	ok
ndcompany.in	https://ndcompany.in/pricing	key_page	200	ok
ndcompany.in	https://ndcompany.in/book-a-call	key_page	200	ok
quotes.toscrape.com	https://quotes.toscrape.com/	homepage	200	ok
quotes.toscrape.com	https://quotes.toscrape.com/tag/books/	key_page	200	ok
quotes.toscrape.com	https://quotes.toscrape.com/tag/books/page/1/	key_page	200	ok
```

The HTML itself goes into `<data>/html/`, a store shared by every job: each page is gzip-compressed and saved under its hash, so a page that two jobs fetch, or that did not change between two waves, is stored once.

A site that cannot be fetched still gets a row, with its error in `status`, so the crawl never loses track of a site.

## Failures on our side

A site that is down is a result. A dropped line or a resolver that stopped answering is not, so NosyJackdaw keeps the two apart. When ShoutingToad exits with an error, writes nothing, or reports a local DNS failure for every page of a site, the crawl waits and tries that site again: after 1, 2, 5, 10 and 10 minutes, and each time only once `example.com` resolves again. If the line was up the whole time, it stops after two tries, since the fault is then the site's own. A site that still fails gets `temp_fail` in `status`, never an error that looks like a dead site. Count those apart, or crawl them again later.

## How ShoutingToad is called

For each site NosyJackdaw runs ShoutingToad in list mode on the homepage, in a temporary folder, with:

- two threads,
- no external links, no images, scripts or stylesheets, no sitemaps,
- inner pages, when asked for, chosen by ShoutingToad from the homepage's own links,
- robots.txt obeyed. NosyJackdaw never passes ShoutingToad's option to ignore it.

Sites are crawled one after another, so a crawl of 10,000 sites is slow on purpose. Run it from the [queue](Queue) and let it work overnight.

## Resuming

The crawl writes rows in parts. If it stops (a crash, a reboot, `queue stop`), the next run skips the sites already written and carries on. When every site is done it writes a `DONE` marker, and later runs do nothing.

## Reading ShoutingToad crawls you already have

If you crawled sites with ShoutingToad outside NosyJackdaw, you do not need to crawl them again to classify them: `classify run --from-shoutingtoad` reads ShoutingToad's crawl files directly. See [Classify](Classify#from-shoutingtoad-crawl-files).
