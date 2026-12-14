# TLS

The TLS stage opens one secure connection to each site and records its certificate and how the handshake went: who issued the certificate, when it expires, which names it covers, whether the chain is trusted and which protocol was used.

```sh
nosyjackdaw tls run JOB.toml --data-dir data
```

| Option | Default | What it does |
|---|---|---|
| `--concurrency` | 20 | Handshakes in flight at once |
| `--qps` | 20 | Handshakes started per second |
| `--port` | 443 | The port to connect to |

The job must list `tls` in its `stages`. `job run` runs it with the defaults.

## A real run

```text
$ nosyjackdaw tls run jobs/email-security-demo.toml --data-dir data
rows=10 parts=1
$ nosyjackdaw analyze query --data-dir data \
    --dataset tls=email-security-demo@2026-12-14/tls \
    --sql "SELECT host, status, protocol, issuer_org, days_left, name_matches FROM tls ORDER BY host"
host	status	protocol	issuer_org	days_left	name_matches
books.toscrape.com	ok	TLSv1.3	Let's Encrypt	70	true
example.com	ok	TLSv1.3	SSL Corporation	70	true
example.org	ok	TLSv1.3	SSL Corporation	70	true
github.com	ok	TLSv1.3	Sectigo Limited	44	true
ndcompany.in	ok	TLSv1.3	Google Trust Services	43	true
python.org	ok	TLSv1.3	GlobalSign nv-sa	61	true
quotes.toscrape.com	ok	TLSv1.3	Let's Encrypt	70	true
rust-lang.org	ok	TLSv1.3	Let's Encrypt	66	true
toscrape.com	ok	TLSv1.3	Let's Encrypt	70	true
wikipedia.org	ok	TLSv1.3	Let's Encrypt	79	true
```

Recorded on 14 December 2026.

## What it writes

`<data>/<job>/tls/` (or the wave's `tls` folder for a scheduled job), one row per site:

| Column | What it holds |
|---|---|
| `host` | The site |
| `status` | `ok`, `timeout`, `refused` or `failed` |
| `protocol` | The TLS version agreed, such as `TLSv1.3` |
| `cipher` | The cipher suite agreed |
| `issuer_cn`, `issuer_org` | The issuing certificate authority's name and organisation |
| `subject_cn` | The certificate's subject name |
| `sans` | Every name the certificate covers, as a JSON list |
| `name_matches` | Whether one of those names matches the host |
| `not_before`, `not_after` | The validity period, as Unix time stamps |
| `days_left` | Days until the certificate expires, on the day it was checked |
| `self_signed` | Whether the certificate signed itself |
| `key_algorithm` | The key type and size, such as `RSA-2048` or `EC-P256` |
| `chain_valid`, `chain_error` | Whether the chain leads to a trusted root, and why not when it does not |
| `error` | What went wrong, when `status` is not `ok` |
| `checked_at` | When the handshake happened |

The certificate is recorded even when the chain is not trusted, so a study can count expired, self-signed and mismatched certificates instead of losing those sites.

## Sites with several addresses

Many sites resolve to several IP addresses, and one of them is sometimes down. NosyJackdaw tries each address in turn, giving each 4 seconds to connect, before it records the site as failed, so one dead server does not make a working site look broken.

## Resuming

Rows are written in the frame's order. After a crash the next run skips the sites already written and carries on.
