<p align="center">
  <a href="https://scrapfly.io/blog/posts/how-to-scrape-loopnet"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="LoopNet Scraper for Python. Commercial property listings." width="100%">
  </picture></a>
</p>

# LoopNet Scraper for Python

Use `scrape_search` to list properties for a market. You can also send a shortlist of listing URLs directly to `scrape_listings`.

[Guide](https://scrapfly.io/blog/posts/how-to-scrape-loopnet) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/loopnet-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [loopnet.py](loopnet.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_listings` | `urls` | None |
| `scrape_search` | `search_url` | `max_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_search '{"search_url": "SEARCH_URL", "max_pages": 1}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/loopnet-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
