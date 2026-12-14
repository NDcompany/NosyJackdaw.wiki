# Classify

Classification sorts each crawled homepage into a class, such as `dentist`, `bakery` or `agency`, using rules you write as regular expressions. It reads the HTML the [crawl](Crawl) stored, so you can fix a rule and run it again in seconds, with no new crawl.

```sh
nosyjackdaw classify run JOB.toml --data-dir data --rules rules.toml
```

## A rules file

```toml
# A class matches when its page pattern is in the title, description or h1,
# and its need pattern is in that or the opening text.
common_not = "lorem ipsum"

[[class]]
id = "bookshop"
page = "books?|bookshop"
need = "price|in stock|£"

[[class]]
id = "quotes"
page = "quotes?"

[[class]]
id = "agency"
page = "agency|brand|growth"
need = "seo|website|branding"
```

| Key | Where | What it does |
|---|---|---|
| `common_not` | top | Words that rule a page out of every class: directories, templates, "coming soon" pages. |
| `parked` | top | Words that mark a parked or for-sale domain. Optional: a built-in pattern covers the usual English, Dutch, German and French wording. |
| `id` | class | The class name written to the results. |
| `page` | class | Words that must appear in the page's **ident**: its title, meta description and first `h1`. Required. |
| `not` | class | Words in the ident that rule the class out ("dental supplies" for dentists). |
| `need` | class | Words that must also appear in the ident or the first 3,000 characters of the page's text. |
| `siblings` | class | Other classes to try first, in order, when this one is a candidate. For trades that share words: civil-law notaries before lawyers. |

Every pattern is matched as whole words and without regard to case: `page = "books?"` becomes `\b(books?)\b`. Write the alternatives with `|`. TOML's triple-quoted strings (`'''...'''`) save you from escaping backslashes.

## How a page is classified

1. If the ident matches `common_not`, or the first 300 characters of the text match `parked`, the page gets no class. Parked pages often keep a business-like title, so only their text gives them away.
2. The candidate classes are the site's frame label, split on commas. With no label, every class is a candidate, in file order.
3. For each candidate, its `siblings` are tried first, then the class itself. A class matches when `page` is in the ident, `not` is not, and `need` (if set) is in the ident or the opening text.
4. The first class that matches wins.

## A real run

The practice-sites job crawls two of the [toscrape.com](https://toscrape.com/) practice sites and our own site, then classifies them:

```text
$ nosyjackdaw classify run jobs/practice-sites.toml --data-dir data --rules rules.toml
rows=3 parts=1
$ nosyjackdaw analyze query --data-dir data --dataset c=practice-sites/classify \
    --sql "SELECT host, class, ident FROM c ORDER BY host"
host	class	ident
books.toscrape.com	bookshop	All products | Books to Scrape - Sandbox | All products
ndcompany.in	agency	N&D Co. | Web Design & SEO Agency for US and European Businesses | Brand and growth agency for businesses in the USA, Europe and the UAE: websites, SEO, branding, marketing and video, run from Kolkata, India. | We build brands that convert
quotes.toscrape.com	quotes	Quotes to Scrape | Quotes to Scrape
```

The results go to `<data>/<job>/classify/`:

| Column | What it holds |
|---|---|
| `host` | The site |
| `url` | The homepage that was read |
| `class` | The class, or empty when nothing matched |
| `ident` | Title, description and first h1, joined with a vertical bar |
| `text` | The page's visible text, spaces collapsed |

Keeping `ident` and `text` beside the class is deliberate: when a class looks wrong you can see why in the same row, fix the rule and run `classify run` again.

## From ShoutingToad crawl files

If you crawled the sites with ShoutingToad yourself, point `classify run` at its crawl files instead of crawling again:

```sh
nosyjackdaw classify run jobs/industries.toml --data-dir data --rules rules.toml \
  --from-shoutingtoad crawls/part-000.shoutingtoad \
  --from-shoutingtoad crawls/part-001.shoutingtoad
```

It reads `.shoutingtoad`, `.ndjson` and `.ndjson.gz` files and takes each site's homepage from them. Sites are keyed by registered domain, so `www.example.co.uk` and `example.co.uk` are one site. The frame's labels still give the candidate classes.

## The industries example

The repository ships the rules of our 2026 industries study in `examples/industries/`: 116 classes of local business in English, Dutch, German, French, Spanish and Italian, with the `not`, `need` and `siblings` rules that a hand check showed were needed. Run over the study's own ShoutingToad crawl files, `classify run` gave the same class for every one of 14,978 homepages as the study's original script.

Use it as a starting point, and check its classes on your own sites with [hand checks](Hand-Checks) before you trust them.

## Next

Rules are only as good as a hand check. Go on to [Hand checks](Hand-Checks).
