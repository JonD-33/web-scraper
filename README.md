# Quotes Web Scraper (Python)

A small Python script that downloads the first page of [quotes.toscrape.com](https://quotes.toscrape.com/), a site built for scraping practice, and prints each quote with its author.

## What it does

`web-scraper.py`:

1. Sends a GET request to https://quotes.toscrape.com/ with a 5 second timeout
2. Stops with a readable error message if the request fails or returns an error status
3. Parses the HTML with BeautifulSoup and finds every quote block
4. Prints the quotes as a numbered list, each followed by its author
5. Prints the total number of quotes found

If a quote's text or author is missing, it prints a placeholder instead of crashing. It reads the first page only; it doesn't follow the "Next" links.

## Tech used

- Python 3
- [requests](https://requests.readthedocs.io/) for the HTTP request
- [Beautiful Soup 4](https://www.crummy.com/software/BeautifulSoup/bs4/doc/) for parsing HTML

## Getting started

```bash
git clone https://github.com/JonD-33/web-scraper.git
cd web-scraper

python -m pip install requests beautifulsoup4
```

## Running it

```bash
python web-scraper.py
```

The output has this shape:

```
Simple Web Scraper: Quotes
==========================
Fetching quotes from: https://quotes.toscrape.com/

Quotes on the first page:
--------------------------
1. <quote text>  - <author>
2. <quote text>  - <author>
...

Total quotes scraped: <number found>
```

## Project structure

```
.
├── web-scraper.py   # the scraper
├── LICENSE.txt
└── README.md
```

## What this project demonstrates

- Making HTTP requests with a timeout and handling network errors
- Parsing HTML and selecting elements by tag and class
- Writing defensive code for missing data

## License

MIT. See [LICENSE.txt](LICENSE.txt).
