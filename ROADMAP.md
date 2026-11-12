# Roadmap

Where the project stands and the work ahead, roughly in the order I plan to do it.
Hour figures are my own estimates.

## Where it is today

| Piece | State |
|---|---|
| Chrome extension (hover widget, popup, 5-minute result cache) | Working against a local backend |
| FastAPI backend, `/check` endpoint, response model | Working |
| AAOIFI rule engine (debt, cash, non-halal revenue, sector) | Working, but fed **mock data** for 5 tickers |
| Muslim Xchange source | Works by reading page text; brittle |
| Zoya and Musaffa sources | Placeholders that always return nothing |

## Known bugs

- [ ] **Unknown tickers come back "compliant".** Any ticker without mock data gets
      made-up default numbers that pass every rule. It should return `unknown`
      instead of a verdict. *(~1h)*
- [ ] **Ordinary words register as tickers.** The hovered word is uppercased before
      the ticker test, so any 3–4 letter word ("this", "with") counts as a match.
      Needs case-sensitive matching plus a cashtag (`$AAPL`) mode. *(~3h)*
- [ ] Tickers with a class suffix (`BRK.B`, `BF-B`) are rejected by validation. *(~1h)*
- [ ] `NOW` (ServiceNow) is in both the known-ticker list and the excluded-word list. *(~0.5h)*

## Phase 1: Make the verdict real (~18h)

- [ ] Replace mock financials with real filings from SEC EDGAR's free XBRL
      `companyfacts` API (total debt, cash and interest-bearing securities, revenue). *(~6h)*
- [ ] Use a trailing average market cap as the denominator, as AAOIFI-style screens do,
      rather than a single day's price. *(~3h)*
- [ ] Map EDGAR SIC codes to the prohibited-sector list instead of matching sector strings. *(~3h)*
- [ ] Non-halal revenue: use segment data where it exists; mark the result `doubtful`
      when it can't be determined, instead of guessing. *(~4h)*
- [ ] Replace HTML scraping with providers' official APIs where they offer one, and
      drop any source whose terms don't allow automated access. *(~2h)*

## Phase 2: Quality (~10h)

- [ ] pytest suite for the rule engine (threshold edges, missing data) and the API. *(~4h)*
- [ ] Unit tests for ticker detection in the content script. *(~2h)*
- [ ] GitHub Actions CI running both. *(~1h)*
- [ ] Swap `print` for structured logging; move the API URL and CORS origins into
      config, and limit CORS to the extension's origin. *(~2h)*
- [ ] Server-side TTL cache, so repeated lookups don't refetch filings. *(~1h)*

## Phase 3: Features (~13h)

- [ ] Methodology switch: AAOIFI, S&P Shariah and MSCI thresholds side by side. *(~4h)*
- [ ] Watchlist in `chrome.storage`, flagged when a status changes. *(~3h)*
- [ ] Screen a whole portfolio from a pasted list of tickers. *(~3h)*
- [ ] Dividend purification calculator (the share of a dividend to give away, based on
      non-halal revenue). *(~3h)*

## Phase 4: Ship it (~6h)

- [ ] Deploy the backend to a free host and point the extension at it. *(~2h)*
- [ ] Icons, store screenshots and a privacy policy (the extension stores nothing
      about the user off-device). *(~2h)*
- [ ] Publish to the Chrome Web Store. *(~2h)*

**Total: about 50 hours.**
