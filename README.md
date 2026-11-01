# NewsScrapper

Research notes and feasibility analyses for scraping 11 international news and anime websites with **Python, Requests and BeautifulSoup**. Each script in `analysis/` documents one site: URL patterns, tech stack, meta tags and schema markup, image/CDN handling, RSS or API availability, a difficulty rating, and a ready-to-adapt scraper class.

![Overview](docs/images/overview_table.png)

## Results at a glance

### Scraping difficulty
Most sites are easy to scrape with static HTML parsing. The Guardian is rated HIGH because it renders client-side; its free official API is the recommended route.

![Scraping difficulty](docs/images/scraping_difficulty.png)

### Best data access method and frontend stack

| Access method | Frontend technology |
|:---:|:---:|
| ![Access methods](docs/images/access_methods.png) | ![Frontend tech](docs/images/frontend_tech.png) |

## Sites analysed

| Site | Script | Difficulty | Best access |
|---|---|---|---|
| [Al Jazeera](https://www.aljazeera.com) | `aljazeera_analysis.py` | Medium | RSS (`/xml/rss/all.xml`) |
| [Anime News Network](https://www.animenewsnetwork.com) | `anime_news_network_analysis.py` | Low | HTML |
| [Bangkok Post](https://www.bangkokpost.com) | `bangkok_post_analysis.py` | Low | RSS |
| [Firstpost](https://www.firstpost.com) | `firstpost_analysis.py` | Medium-High | HTML |
| [Korea Herald](https://www.koreaherald.com) | `korea_herald_analysis.py` | Low | RSS (`/rss/newsAll`) |
| [Mainichi Shimbun](https://mainichi.jp) | `mainichi_analysis.py` | Low | HTML |
| [MyAnimeList](https://myanimelist.net) | `myanimelist_analysis.py` | Low | RSS (`/rss/news.xml`) |
| [NHK News](https://www3.nhk.or.jp/news) | `nhk_analysis.py` | Low | HTML |
| [The Guardian](https://www.theguardian.com) | `the_guardian_analysis.py` | High | Official API |
| [WION](https://www.wionews.com) | `wion_analysis.py` | Medium-High | HTML |
| [Yonhap News](https://www.yna.co.kr) | `yonhap_analysis.py` | Low | HTML |

`analysis/deep_analysis.py` is a combined write-up with cross-site recommendations and the limits of BeautifulSoup (no JavaScript execution, no infinite scroll, and so on).

## Repository structure

```
NewsScrapper/
├── analysis/                 # One analysis script per site + combined deep_analysis.py
└── docs/
    ├── generate_charts.py    # Rebuilds the charts above
    ├── capture_screenshots.py# Captures live homepage screenshots
    ├── images/               # Chart outputs used in this README
    └── screenshots/          # Created by capture_screenshots.py
```

## Getting started

```bash
pip install requests beautifulsoup4 lxml matplotlib
```

Each analysis file embeds a scraper class (for example `AlJazeeraScraper`) in its docstring. Copy it out and run it:

```python
scraper = AlJazeeraScraper()
for item in scraper.get_home_news():
    print(item["title"], item["link"])
```

### Regenerate the charts
```bash
python docs/generate_charts.py
```

### Capture live webpage screenshots
```bash
pip install playwright && playwright install chromium
python docs/capture_screenshots.py
```
Images are written to `docs/screenshots/<site>.png` (1440x900), for example `docs/screenshots/aljazeera.png`. Once generated, embed them with `![Al Jazeera](docs/screenshots/aljazeera.png)`.

## Scraping best practices

- Prefer **RSS** or an **official API** over HTML parsing where available.
- Send a realistic `User-Agent` and wait 2-5 seconds between requests.
- Cache responses and respect each site's `robots.txt` and terms of service.
- Use Playwright or Selenium for JavaScript-rendered pages (Firstpost, WION, The Guardian).

## Notes

The analysis scripts are dated 2026-04-10. Site structures change often, so re-verify selectors before relying on them.
