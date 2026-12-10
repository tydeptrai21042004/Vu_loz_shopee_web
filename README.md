# FoodMatch Lite 2 — frontend + live collection API

Single Vercel repository. Vanilla HTML/CSS/JS frontend, Node.js 22 serverless backend, BM25 + rule-based Vietnamese aspects. No database, API key, external npm dependency, Python, GPU, or model training.

## Deploy

1. Upload the contents of this folder to a GitHub repository.
2. Import it into Vercel. Root directory `./`, Framework Preset `Other`. Configuration in `vercel.json`: `npm run build`, output `dist`, Node.js 22 (package.json), `npm install --ignore-scripts`. API routes at root `api/` are deployed as Node.js functions alongside the static frontend. Collector maxDuration 60 seconds.
3. Deploy. No environment variable required for OpenStreetMap. Open the website, choose a collection area and click **Thu thập dữ liệu**. The default build intentionally has an empty snapshot, so deployment does not depend on external data availability. On-demand API collection is the normal workflow.
4. OPTIONAL: only after verifying rights to reuse and display the third-party historical customer reviews, set `DATA_REUSE_CONFIRMED=1` in Vercel Environment Variables and redeploy. This enables both historical review sources in the website. The flag is not a license or an API credential.
5. OPTIONAL: also set `BUILD_REVIEW_SNAPSHOT=1` to automatically download a historical snapshot during deployment. Both flags are required for this mode; it intentionally fails if no usable historical reviews are found. Runtime collection works without snapshot mode.

## Local development (Windows / WSL / Linux)

Node.js 22 required. From repository root:

```bash
npm install --ignore-scripts
npm test
npm run dev
```

Open http://localhost:8000. Local server routes `/api/collect` and `/api/health` to the same handlers used by Vercel. For authorized historical import in WSL/Linux: `DATA_REUSE_CONFIRMED=1 npm run dev`. For a build snapshot: `DATA_REUSE_CONFIRMED=1 BUILD_REVIEW_SNAPSHOT=1 npm run dev`. `npm run build:snapshot` is a shell convenience for Unix/WSL, not required on Vercel.

## Real data sources and limits

| Source | Method | What is available |
|---|---|---|
| OpenStreetMap | Overpass API, one fixed 3 km area per request | Names, coordinates, mapped category, optional address/opening hours/cuisine. No customer reviews. |
| ShopeeFood | Public historical repository `baothaihuynh/Crawl_Data_from_ShopeeFood` | Linked restaurant/review tables, subject to verified rights and source availability. Not a live ShopeeFood scrape. |
| Foody | Public historical repository `InventN/foody_API_data` | Nested review/metadata CSV or JSON, subject to verified rights and source availability. Not a live Foody scrape. |

- OSM attribution: © OpenStreetMap contributors, https://www.openstreetmap.org/copyright (ODbL). Export retains source URLs and attribution link. OSM map data is not a verification of operating status or rating.
- Historical dataset reuse is disabled by default. Public access does not establish permission. Never infer or generate customer reviews from OSM tags. No login bypass, private API or CAPTCHA circumvention.
- Runtime batches are limited to 400 venues, five excerpts per historical venue, up to four source files and 3 MiB JSON output. Large CSV downloads are sampled at complete row boundaries (up to 24 MiB Foody / 12 MiB ShopeeFood per file). The first records are not a statistically representative sample. Large JSON files may be rejected. Source layout, network availability and rates may cause import failure. Snapshot mode uses the original larger-data build path.
- OSM requests time out after 25s; historical requests share a 45s timeout. Successful API responses cache for 5 minutes in the browser / 1 hour on shared CDN; browser localStorage attempts to cache batches for one hour. Errors are not cached. Public endpoints are for low-volume demonstrations; at larger scale use an authorized provider and persistent rate limiting/cache. Do not repeatedly poll Overpass.
- Runtime collection replaces the active batch, not the deployed snapshot. Use **Dữ liệu lúc build** to switch back, **Xuất JSON** to save a batch. No shared permanent storage or cross-device sync. Vercel functions cannot persistently rewrite deployed static files; this design avoids database setup.

## API

- `GET /api/health` — backend status and historical-source enablement.
- `GET /api/collect?source=osm&area=central` — collect current OSM venue metadata.
- `GET /api/collect?source=shopeefood&area=central` — authorized historical import (area ignored for reviews).
- `GET /api/collect?source=foody&area=central` — authorized historical import (area ignored for reviews).
- Allowed areas: central, binhthanh, bachkhoa, thuduc, govap, tanbinh, phunhuan, district7. Fixed upstream URLs, no user-defined URL fetch. HTTP 400 invalid inputs, 403 disabled source, 405 method, 502 upstream failure. No fake fallback.

## Recommendation

The browser worker constructs a BM25 index on a newly collected batch. It combines lexical match, signed aspect signals, log-scaled review support and optional Haversine proximity. OSM-only results have zero review support and no review evidence. The UI explicitly distinguishes these from customer review results. Query filters and favorites remain client-side. Extractive summarization selects original excerpts; it does not generate new statements. Ranking weights are heuristics, not probabilities or a trained model.

## Tests and limitations

`npm test` checks synthetic fixtures for CSV/JSON parsing, OSM mapping, historical join and nested comments, LFS fallback, ranking, input validation, caching and upstream failure. Default static build works without internet. External DNS in the development container is unavailable; live upstream downloads and deployment on a real Vercel project are not independently verified. No synthetic fixtures are deployed.
