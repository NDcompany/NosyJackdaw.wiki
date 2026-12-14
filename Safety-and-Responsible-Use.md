# Safety and responsible use

NosyJackdaw studies other people's websites, so it is built to be a polite visitor. This page lists what it does for you and what is still your job.

## What NosyJackdaw does

- **robots.txt is always obeyed.** Crawls and archive fetches run through ShoutingToad, and NosyJackdaw never passes its option to ignore robots.txt. There is no setting to switch this off.
- **It names itself.** Requests to the OpenStreetMap and list APIs identify as `NosyJackdaw/0.1 (+https://github.com/NDcompany/NosyJackdaw)`, so an operator can see who is asking and how to reach us.
- **It goes slowly.** Sites are crawled one after another with two threads each. DNS lookups and TLS handshakes have a concurrency limit and a rate limit. OpenStreetMap queries wait 10 seconds between requests by default, list APIs 1 second, and the Wayback Machine is read by one reader at 20 index requests a minute.
- **It backs off.** Busy answers (429, 502, 503, 504) and dropped connections are retried after growing waits, never hammered.
- **It does not dodge blocks.** No rotating addresses, no browser disguises, no bot-check or CAPTCHA solving. A site that blocks it is recorded as `blocked` and left alone.
- **It asks once.** Answers from OpenStreetMap and list APIs are cached, HTML is stored by hash, and every stage resumes, so a crash does not mean fetching everything again.
- **It keeps analysis read-only.** SQL, from you or from an AI agent over [MCP](MCP-Server), cannot change data, write files or reach outside the datasets.

## What is your job

- **Have a reason.** Write the research question in the job file and keep the study to it. Collect what you need, not everything you can.
- **Personal data.** Website text can include names, phone numbers and email addresses. If your study keeps page text, treat it as personal data under the law that applies to you (for example the GDPR in the EU or the DPDP Act in India): store it securely, keep it only as long as `retention_days` says, and publish figures, not pages.
- **Respect terms of use.** Some data sources have their own rules. OpenStreetMap data is under the [Open Database License](https://www.openstreetmap.org/copyright), Common Crawl has [terms of use](https://commoncrawl.org/terms-of-use), and many APIs limit how fast and how much you may ask.
- **Public servers are shared.** The Overpass and Wayback Machine servers are run for everyone. Keep the default waits, split big studies over days, and use the [queue](Queue) so only one job reads Common Crawl at a time.
- **Check before you publish.** Rules misclassify. Run [hand checks](Hand-Checks) and publish only classes that passed, with the sample size and method beside the figures.
- **Do not use it to attack.** Mapping weak DNS or TLS settings is useful research when the results are aggregated. Using a list of weak sites to target them is not, and is illegal in most places.

## Reporting a problem

If NosyJackdaw misbehaves against your site, or you found a security issue, open an issue at [github.com/NDcompany/NosyJackdaw/issues](https://github.com/NDcompany/NosyJackdaw/issues) or write to N&D Co. through [ndcompany.in](https://ndcompany.in).
