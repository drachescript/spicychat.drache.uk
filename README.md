# spicychat.drache.uk

Static GitHub Pages site for Dragon's SpicyChat bot collection.

## Main pages

- `/` — home
- `/chatbots/` — bot collection
- `/requests/` — 18+ character request page + custom request form
- `/chatbots/stats/` — compact stats overview
- `/chatbots/stats/creator/` — browser-local viewer for the native creator CSV and optional saved daily chart HTML (no uploads or persistence)
- `/chatbots/stats/trending/` — recent growth / popularity
- `/chatbots/stats/history/` — saved stats update history
- `/chatbots/stats/activity/` — milestones and collection activity
- `/chatbots/stats/quiet/` — low-movement bots
- `/chatbots/stats/bot/?bot=<slug>` — reusable detailed page for one bot
- `/changelog/` — site changelog

Bot/content data stays under `assets/data/`. Local import tools stay under `tools/` and are gitignored.

## Collection badges

- `New` lasts 7 days. Public bots count from their public date; unlisted bots count from their made date.
- `Hot` is based on the strongest visible 24-hour message growth from saved stats history.

## Requests

- Request status, Discord link, Worker endpoint and public preference lists live in `assets/data/requests.json`.
- The 18+ gate is remembered per browser using the configured gate version.
- Website submissions post to the Cloudflare Worker; the Discord webhook itself never lives in this repo.
- The form also has a copy-for-Discord fallback.

## Analytics separation

Public stats use the existing saved message-count history and exact observations when available. The overview can export its filtered rows as CSV. The local creator analytics viewer imports native analytics into browser memory only; native requests are not lifetime messages, per-character users are not deduplicated across characters, and names are not stable IDs. Do not commit raw creator analytics CSV/HTML, private creation backups or chat exports to this public repository.

### Native analytics comparisons and Archive enrichment

The local viewer supports explicit owner-confirmed UUID mapping to the existing collection (name matches are suggestions, never applied automatically), request ratios, rating coverage, minimum evidence filters, tag/category/release cohorts, portfolio concentration and two-export comparisons. A baseline is retained in tab memory only; comparisons require equal-length non-overlapping owner-entered requested periods and confirmed UUIDs in both exports. CSV actual coverage remains unknown, and before/after changes do not establish causal effects. Daily HTML observations have independent requested ranges and actual returned dates, with gaps shown rather than interpolated. File modification timestamps are not observation timestamps. No account-wide deduplicated user count is derived from per-bot users.

Public bot details optionally query Archive's `archive-reference-metadata-v1` endpoint only after an explicit click, for an existing public UUID only. No private analytics, account data, credentials or unlisted bot identifiers are sent. Source-attributed raw values and bounded sparse historical observations are displayed separately, without replacing the website's saved public history. Full Archive charts and creator history are linked rather than duplicated. No-public-evidence is not deletion; raw ratings are not vote percentages. See [Archive contract](https://github.com/drachescript/spicychat-archive/blob/main/docs/reference-metadata-api.md) and [metric history](https://github.com/drachescript/spicychat-archive/blob/main/docs/public-metric-history.md).
