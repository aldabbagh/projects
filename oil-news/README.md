# Public oil news collector

Collect oil-market headlines, source summaries when available, timestamps and article links with Python 3.10+. All default inputs are free public RSS endpoints and require no API key.

```sh
python public_oil_news.py --database oil_news.sqlite --output oil_news.csv
python -m unittest -v
```

Run the first command daily or more often. Keep the same database between runs. Feeds expose rolling windows and can miss stories between polls. The CSV contains the accumulated archive. Repeating `--feed` selects individual inputs. Partial feed failures preserve successful results and exit with status 1. A total feed failure exits with status 2.

| Source | How it is collected |
|---|---|
| Reuters | Bing News RSS scoped to Reuters and crude oil. The collector extracts the Reuters article URL and validates its domain. |
| Bloomberg | Bloomberg's public Markets RSS, supplemented by Bing News RSS scoped to Bloomberg and crude oil. |
| Oilprice.com | Public Oilprice.com RSS. |
| Rigzone | Public Rigzone industry-news RSS. |
| EIA Today in Energy | Public EIA RSS filtered for oil and fuel coverage. |

The `feed` field identifies the endpoint family. `Bloomberg via Bing` rows can overlap the Bloomberg feed. To count distinct stories, deduplicate by normalized article URL. RSS cannot guarantee complete daily coverage. The keyword filter can include some adjacent energy stories. Summaries are excerpts supplied by the feed and can be empty or headline-only.

## Publication time and price attribution

`feed_published_at_utc` stores RSS `pubDate` converted to UTC when a timezone is present. `timestamp_status` distinguishes publisher RSS timestamps, search-index timestamps and missing times. The Reuters and Bloomberg-via-Bing dates are search-feed values. They can disagree with an original publisher timestamp. All RSS publication times are unverified for revision history.

`first_seen_at_utc` is when the collector fetched the snapshot. SQLite keeps the first stored headline, summary and timestamps for each feed and URL. This preserves what the collector saw and can still be later than the first public version. For a price join, require independent evidence of the original publication time and retain the headline or summary from that version. Keep any revision at its own verified timestamp. Apply the settlement cutoff of the price series.

The earlier public search/extraction CLI is retained in `oil_news_live_scraper.py`. The optional attribution utility and EIA/IEA calendar tests are documented in [ATTRIBUTION.md](ATTRIBUTION.md).
