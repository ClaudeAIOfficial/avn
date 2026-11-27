# AVN News

Breaking news 24/7: markets, economy, business, politics, world, war/terrorism, technology, crypto, sports and insights.

The whole site is one static file, `index.html`, with no build step. Open it in a browser or host it anywhere that serves static files (GitHub Pages, Vercel, Netlify, Cloudflare Pages).

## Publish with GitHub Pages

1. In this repo go to **Settings → Pages**.
2. Under **Build and deployment**, pick **Deploy from a branch**, then branch `main` and folder `/ (root)`.
3. Save. The site goes live at `https://<user>.github.io/avn/` within a minute or two.

## Editing content

Everything lives near the top of the `<script>` block in `index.html`:

| What | Where |
| --- | --- |
| Articles | `STORIES` array. Each story has `cat`, `d` (publish time, ISO), `by`, `t` (headline), `kw` (tags), `src` (sources as `[name, url]`), `body` (paragraphs) and `ph` (photo key). |
| Photos | `PHOTOS` map: Wikimedia Commons file name, author, license, license URL. Images load from Wikimedia at 960px wide. A story can also use its own photo with `img: "https://..."`. |
| Ticker | `TICKER` array: `[symbol, price, 24h %]`. |
| X profile | `X_URL`. Set it to your account, e.g. `https://x.com/yourhandle`. |

Categories: `markets`, `economy`, `business`, `politics`, `world`, `conflict` (shown as War/Terrorism), `technology`, `crypto`, `sports`, `insights`.

Stories are sorted newest first automatically. Times show as "x min ago" / "x hours ago", then as a date after 24 hours.

## Pages

All routes are hash links, so no server config is needed:

- `#home`, one per category (`#crypto`, `#sports`, ...)
- `#story-N` article pages, with sources, tags, share buttons, newer/older links and related news
- `#about`, `#contact`, `#terms`, `#privacy`, `#credits` (photo credits), `#rss` (copyable RSS feed)

## Photo licenses

Photos are from Wikimedia Commons under CC0, public domain, CC BY or CC BY-SA licenses. Each article credits its photo under the image, and `#credits` lists every photo with its author and license. Keep those credits if you swap or add photos.
