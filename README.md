# Jayscrape

A web-scraping workbench built on [Scrapy](https://scrapy.org/), Python's standard framework for crawling websites and pulling out data.
Right now it is a **fresh starter project**: the folder structure, polite default settings and a first spider (`quotes`) are in place,
but the spider does not extract anything yet. This guide shows how to run what exists and how to turn it into a working scraper.

| | |
|---|---|
| Version | 0.1.0 |
| Python | 3.12 (pinned in `.python-version`) |
| Main dependency | `scrapy >= 2.20.0` |
| Package manager | [uv](https://docs.astral.sh/uv/) (`uv.lock` is included) |
| Author | JayMeeks75 |
| Git | Not a git repo yet (see [Git](#git)) |

---

## 1. What is in the folder

```
Jayscrape/
  README.md                 this file
  JayScrape_Study_Guide.pdf study guide for learning Scrapy
  pyproject.toml            project name, Python version, dependencies, the `jayscrape` command
  uv.lock                   exact package versions (do not edit by hand)
  .python-version           3.12
  .gitignore                ignores .venv, __pycache__, build files
  .venv/                    the virtual environment (Python 3.12 + Scrapy)
  src/jayscrape/            the installable Python package (just a hello-world `main()` for now)
  collector/                the Scrapy project, where the scraping lives
    scrapy.cfg                tells Scrapy where the settings are. Run scrapy commands from THIS folder
    collector/
      settings.py             crawl behavior (speed, politeness, output)
      items.py                shapes of the data you collect (empty template)
      pipelines.py            clean/store data after it's scraped (empty template, not switched on)
      middlewares.py          hooks into requests and responses (templates, not switched on)
      spiders/quotes.py       the first spider: targets quotes.toscrape.com, `parse()` is still empty
```

**Two layers, two jobs.** `src/jayscrape/` is the Python package behind the `jayscrape` command.
`collector/` is the Scrapy project that does the crawling. Most of your work happens in `collector/`.

---

## 2. Install

You need Python 3.12 and, ideally, `uv`. The `.venv` already exists in this folder, so for day-to-day use you can skip straight to **Run it**.

### From scratch (new PC or broken venv)

```powershell
cd G:\WORKING-PROJECTS\Jayscrape
uv sync                        # builds .venv and installs everything in uv.lock
```

No `uv`? Use plain Python:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install scrapy
pip install -e .
```

If PowerShell refuses to run `Activate.ps1` (script policy), either run
`Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once, or skip activation and call the tools by path:
`.\.venv\Scripts\scrapy.exe ...`, `.\.venv\Scripts\python.exe ...`.

### From Project Dock

Open **Project Dock**, find **Jayscrape** under Tools, click **Terminal**. It opens PowerShell in this folder with the venv already active
(no script policy needed) and prints a hint line.

### Check the install

```powershell
jayscrape                      # prints: Hello from jayscrape!
scrapy version                 # prints the Scrapy version
```

---

## 3. Run it

### The `jayscrape` command
```powershell
jayscrape
```
Prints a hello message. It is a placeholder `main()` in `src/jayscrape/__init__.py`. Replace it with your own entry point when you want one command to run your scrapers.

### The quotes spider
```powershell
cd collector
scrapy crawl quotes
```
This visits `https://quotes.toscrape.com` (a practice site made for learning to scrape) and finishes with **0 items**,
because `parse()` in `spiders/quotes.py` is a stub (`pass`). That is expected. Section 5 fills it in.

---

## 4. Everyday Scrapy commands

Run these from the `collector/` folder (the one holding `scrapy.cfg`).

| Command | What it does |
|---|---|
| `scrapy list` | Lists the spiders in this project |
| `scrapy crawl <name>` | Runs a spider by its `name` |
| `scrapy crawl <name> -o out.json` | Runs and **appends** results to a file (format from the extension) |
| `scrapy crawl <name> -O out.json` | Runs and **overwrites** the file (capital O) |
| `scrapy crawl <name> -a key=value` | Passes an argument to the spider (becomes `self.key`) |
| `scrapy crawl <name> -s SETTING=value` | Overrides one setting for this run |
| `scrapy crawl <name> -L WARNING` | Quieter log (`DEBUG`, `INFO`, `WARNING`, `ERROR`) |
| `scrapy crawl <name> --nolog` | No log output |
| `scrapy shell "<url>"` | Interactive prompt with the page loaded, the best way to test selectors |
| `scrapy fetch "<url>"` | Prints the raw page as Scrapy downloads it |
| `scrapy view "<url>"` | Opens the page in your browser as Scrapy sees it (no JavaScript run) |
| `scrapy parse "<url>" --spider=<name>` | Tests your `parse()` on one page |
| `scrapy genspider <name> <domain>` | Creates a new spider file in `spiders/` |
| `scrapy runspider file.py` | Runs a single spider file without a project |
| `scrapy settings --get SETTING` | Shows the value of one setting |
| `scrapy check` | Runs spider contracts (if you write them) |
| `scrapy bench` | Quick speed test of your machine |
| `scrapy version -v` | Version plus library versions (good for bug reports) |

**Output formats** (decided by file extension): `.json`, `.jsonl` (one record per line, best for big crawls), `.csv`, `.xml`.

---

## 5. Build your first working scraper (quotes)

**Step 1: explore the page in the shell**

```powershell
cd collector
scrapy shell "https://quotes.toscrape.com"
```
At the `>>>` prompt:
```python
response.css("div.quote")                          # the list of quote blocks
q = response.css("div.quote")[0]
q.css("span.text::text").get()                     # the quote text
q.css("small.author::text").get()                  # the author
q.css("a.tag::text").getall()                      # all tags
response.css("li.next a::attr(href)").get()        # link to the next page
exit()
```

**Step 2: put it in the spider** (`collector/collector/spiders/quotes.py`)

```python
import scrapy


class QuotesSpider(scrapy.Spider):
    name = "quotes"
    allowed_domains = ["quotes.toscrape.com"]
    start_urls = ["https://quotes.toscrape.com"]

    def parse(self, response):
        for q in response.css("div.quote"):
            yield {
                "text": q.css("span.text::text").get(),
                "author": q.css("small.author::text").get(),
                "tags": q.css("a.tag::text").getall(),
            }
        next_page = response.css("li.next a::attr(href)").get()
        if next_page:
            yield response.follow(next_page, callback=self.parse)
```

**Step 3: run it**
```powershell
scrapy crawl quotes -O quotes.json
```
You get `quotes.json` with every quote across all pages.

---

## 6. Settings (`collector/collector/settings.py`)

These are on right now:

| Setting | Value | Meaning |
|---|---|---|
| `ROBOTSTXT_OBEY` | `True` | Respect each site's `robots.txt`. Leave on unless you have a good reason |
| `CONCURRENT_REQUESTS_PER_DOMAIN` | `1` | One request at a time per website (gentle) |
| `DOWNLOAD_DELAY` | `1` | Wait 1 second between requests to the same site |
| `FEED_EXPORT_ENCODING` | `utf-8` | Output files keep accents and symbols correctly |
| `FEED_MODE` | `create` | Feed-file behavior setting from project setup |
| `BOT_NAME` | `collector` | Name used for the project |

Handy settings to add when you need them:

| Setting | Example | Use |
|---|---|---|
| `USER_AGENT` | `"Jayscrape (you@example.com)"` | Tell sites who you are |
| `AUTOTHROTTLE_ENABLED` | `True` | Slow down automatically if a site gets slow |
| `RETRY_TIMES` | `3` | Retries for failed requests |
| `CLOSESPIDER_ITEMCOUNT` | `50` | Stop after 50 items (good for testing) |
| `HTTPCACHE_ENABLED` | `True` | Cache pages on disk while developing so you don't re-hit the site |
| `LOG_LEVEL` | `"INFO"` | Default log level |
| `ITEM_PIPELINES` | `{"collector.pipelines.CollectorPipeline": 300}` | Switch on a pipeline (see below) |

Set them in `settings.py` for every run, or per run with `-s`, e.g. `scrapy crawl quotes -s CLOSESPIDER_ITEMCOUNT=20`.

---

## 7. Features and extension points

| Piece | File | Status | Use it to |
|---|---|---|---|
| **Spiders** | `spiders/*.py` | `quotes` is a stub | Decide what to visit and what to pull from each page |
| **Items** | `items.py` | Empty `CollectorItem` | Give your data a fixed shape (fields) instead of plain dicts |
| **Pipelines** | `pipelines.py` | Template, **not enabled** | Clean, validate, drop duplicates, or save to a database. Enable via `ITEM_PIPELINES` |
| **Middlewares** | `middlewares.py` | Templates, **not enabled** | Change requests/responses (headers, proxies, retries). Enable via `SPIDER_MIDDLEWARES` / `DOWNLOADER_MIDDLEWARES` |
| **Selectors** | in spiders | Built in | CSS (`response.css`) and XPath (`response.xpath`) |
| **Follow links** | in spiders | Built in | `response.follow(...)` for pages, `response.follow_all(...)` for many |
| **Feed export** | command line | Built in | `-o` / `-O` to JSON, JSONL, CSV, XML |
| **Spider arguments** | command line | Built in | `-a category=books` and read `self.category` |

**Add a new spider quickly**
```powershell
cd collector
scrapy genspider books books.toscrape.com
scrapy crawl books -O books.json
```

---

## 8. Be a good citizen when scraping

- Keep `ROBOTSTXT_OBEY` on and keep the delay. Many sites block aggressive scrapers, and some forbid scraping in their terms of use.
- Practice on sites built for it: `quotes.toscrape.com`, `books.toscrape.com`.
- Don't scrape personal data, and don't log in to scrape accounts that aren't yours.
- Use `HTTPCACHE_ENABLED` and `CLOSESPIDER_ITEMCOUNT` while developing so you don't hammer a site.

---

## 9. Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| `scrapy` is not recognized | The venv isn't active | Use Project Dock's **Terminal** button, or `.\.venv\Scripts\Activate.ps1`, or run `.\.venv\Scripts\scrapy.exe` |
| `Activate.ps1 cannot be loaded because running scripts is disabled` | PowerShell script policy | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, or skip activation and call `.venv\Scripts\scrapy.exe` directly |
| `Unknown command: crawl` / `no active project` | You're not in the folder with `scrapy.cfg` | `cd G:\WORKING-PROJECTS\Jayscrape\collector` |
| `Spider not found: quotes` | Name mismatch, or you're in the wrong folder | `scrapy list` shows valid names. The name is the `name = "..."` line in the spider, not the file name |
| Crawl finishes with `item_scraped_count` missing / 0 items | `parse()` yields nothing (the stub just does `pass`) | Fill in `parse()` as in section 5 |
| Selector returns `None` or `[]` | Wrong CSS/XPath, or the content is added by JavaScript | Test in `scrapy shell`. If `view(response)` shows an empty page, the site needs a browser-based tool (Scrapy alone doesn't run JavaScript) |
| Log shows `Forbidden by robots.txt` | The site disallows that path | Respect it. Pick another source or ask the site owner. Only change `ROBOTSTXT_OBEY` if you have permission |
| `403` / `429` responses | The site is blocking or rate limiting you | Raise `DOWNLOAD_DELAY`, set a clear `USER_AGENT`, turn on `AUTOTHROTTLE_ENABLED`, reduce speed |
| Output file has duplicated or mixed old results | `-o` appends to an existing file | Use `-O` (capital) to overwrite |
| Odd characters in output | Viewer is guessing the encoding | Output is already UTF-8. Open the file as UTF-8 |
| `ModuleNotFoundError: No module named 'itemadapter'` or other missing package | venv is out of date | `uv sync`, or `pip install scrapy` inside the venv |
| Install fails building `Twisted` / `lxml` | Python version too new for prebuilt packages | Stay on Python 3.12 (`.python-version`) |
| `uv` not found | uv not installed | `pip install uv`, or use the plain `venv` + `pip` steps in section 2 |
| `jayscrape` command not found | Package not installed into the venv | `uv sync` or `pip install -e .` inside the venv |
| Changes to a spider don't show up | Running an old copy or the wrong folder | Confirm you're running from `Jayscrape\collector` and that `scrapy list` shows the spider |

When asking for help, include the output of `scrapy version -v` and the last 30 lines of the log.

---

## 10. Git

This folder is not a git repository yet. To put it under version control:

```powershell
cd G:\WORKING-PROJECTS\Jayscrape
git init
git add .
git commit -m "Initial Jayscrape scaffold"
```
`.gitignore` already skips `.venv`, caches and build output. Add scraped data files (like `*.json`) to `.gitignore` if you don't want to commit them.

---

## 11. Where to learn more

- `JayScrape_Study_Guide.pdf` in this folder
- Scrapy tutorial: https://docs.scrapy.org/en/latest/intro/tutorial.html
- Selectors guide: https://docs.scrapy.org/en/latest/topics/selectors.html
- Settings reference: https://docs.scrapy.org/en/latest/topics/settings.html
- Practice sites: https://quotes.toscrape.com and https://books.toscrape.com
