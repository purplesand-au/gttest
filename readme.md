#  12-Redan-Road


# Good Turtle — Client Portal System

One template, one theme, one command. Every client's page — renders,
videos, documents/floorplans, reports, budget — is generated from a
single JSON config file, so onboarding a new client is: copy a config,
fill it in, run the generator. No more hand-editing HTML per client.

```
goodturtle-system/
  generate.py              The generator — run this
  requirements.txt
  templates/
    page.html.j2           The ONE page template every client is built from
  assets/css/style.css     The ONE shared theme — edit here, every client updates
  clients/
    _example.json           Reference config showing every available field
    12-redan-road.json       Real: land sale, no budget section
    436-hawthorn-road.json   Real: off-the-plan apartments, floorplan-heavy
  dist/                     Generated output — one folder per client, ready to deploy
```

## Quick start

```bash
pip install -r requirements.txt

python3 generate.py --list       # see what's configured
python3 generate.py              # build every client into dist/
python3 generate.py --slug 12-redan-road   # rebuild just one
```

Each client comes out as `dist/<slug>/index.html` plus its own
`assets/css/style.css` (a fresh copy of the shared theme) and empty
`assets/{img,docs,video}/` folders for anything you want to host
locally instead of hotlinking.

## Onboarding a new client

1. `cp clients/_example.json clients/new-client-slug.json`
2. Fill in the fields (see reference below). Delete any section you
   don't need — **leaving `videos`, `documents`, `reports`, or `budget`
   out entirely (or `null`/`[]`) removes that whole section and its nav
   link.** That's what lets 12 Redan Road skip Budget entirely while
   436 Hawthorn Road skips it too but leans hard on Documents-as-floorplans.
3. `python3 generate.py --slug new-client-slug`
4. Upload `dist/new-client-slug/` to that client's subdomain.

## Config field reference

| Field | Required | Notes |
|---|---|---|
| `subdomain` | for your records | not used in the HTML, just documents intent, e.g. `client1.tools.goodturtle.com.au` |
| `project_name` | yes | page title + H1 |
| `client_name` | yes | shown in the confidential tag + footer |
| `tagline` | no | one line under the H1 |
| `listing_url` / `listing_label` | no | adds the "View Listing ↗" button |
| `renders[]` | no | `{url, caption, alt?}` — omit the whole array to hide the section |
| `videos[]` | no | `{type:"youtube", id, caption}` or `{type:"instagram", url, caption}` |
| `documents_title` | no | defaults to "Documents" — set to "Floorplans" etc. per client |
| `documents[]` | no | `{icon?, title, meta?, description?, badge?, badge_class?, url, cta_label?, extra_links?}`. `url: null` renders as a greyed-out "pending" button |
| `reports[]` | no | same shape as `documents`, separate section — use for Progress/Budget Report PDFs |
| `budget` | no | `{as_of?, currency?, approved, spent, categories:[{name,approved,spent,status}]}` — omitting this hides Budget entirely |
| `footer_note` | no | overrides the default confidentiality line |

Full worked example with every field: `clients/_example.json`.

## Keeping the brand in sync

All five brand colours, fonts, and every component style live in the
one file `assets/css/style.css`. Change a colour there, run
`python3 generate.py`, and every client's `dist/<slug>/assets/css/style.css`
updates together. You should never need to touch a client's CSS
individually.

Current palette (swap here if you get an official brand guideline):
- Sunset coral `#F2643D` — primary accent
- Sunset gold `#F5A947` — secondary accent
- Turtle teal `#146960` — secondary UI
- Deep ocean navy `#0E2A38` — headings, dark text
- Warm sand `#FBF5EC` — page background

The logo is hot-linked from goodturtle.com.au's own media library across
every client (see `templates/page.html.j2`) — one place to change if you
ever want to self-host it instead.

## Deploying to subdomains

**Architecture:** one private GitHub repo (this one) → GitHub Actions builds
every client on push → each client deploys to its own Cloudflare Pages
project → each project has its own `*.tools.goodturtle.com.au` custom
subdomain → Cloudflare Access sits in front of each subdomain and requires
login before anything (HTML, renders, PDFs) is served.

```
GitHub repo (private)
  clients/436-hawthorn-road.json  ─┐
  templates/, assets/css/          ├─► generate.py ─► dist/436-hawthorn-road/
  .github/workflows/deploy.yml    ─┘         │
                                              ▼
                          pulls that client's renders/videos/PDFs
                          from Cloudflare R2 (goodturtle-client-assets/436-hawthorn-road/)
                                              │
                                              ▼
                    Cloudflare Pages project "436-hawthorn-road"
                    → besserhomes.tools.goodturtle.com.au
                    → gated by Cloudflare Access
```

### Why files live in R2, not in this repo

Renders, videos and PDFs are large binaries — committing them to Git bloats
the repo and GitHub hard-blocks anything over 100MB. They live instead in a
Cloudflare R2 bucket (`goodturtle-client-assets`), one folder per client:

```
goodturtle-client-assets/
  12-redan-road/       img/  docs/  video/
  436-hawthorn-road/   img/  docs/  video/
```

The CI workflow syncs `goodturtle-client-assets/<slug>/` straight into that
client's built site during deploy, so the final result is a normal static
site — no runtime dependency on R2, and every file is served from
`<slug>.tools.goodturtle.com.au`, which means **Cloudflare Access protects
the downloads too, not just the HTML page.** This is why hotlinking to a
third-party site (as the two example configs currently do, for speed while
prototyping) isn't appropriate for confidential material — a file hosted on
someone else's domain is outside Access's reach no matter what you lock
down on your own subdomain.

To use R2 assets instead of a hotlink, reference a relative path in the
config and upload the matching file to R2 under that client's prefix:

```json
{ "url": "assets/img/render-01.jpg", "caption": "Exterior — View 1" }
```
→ upload the file to `goodturtle-client-assets/436-hawthorn-road/img/render-01.jpg`

Non-engineers can upload directly through the Cloudflare dashboard
(R2 → bucket → drag and drop) — no Git required for day-to-day asset drops.

### One-time setup (per client, when onboarding)

1. `wrangler pages project create <slug>` — creates the Cloudflare Pages
   project. Must be named exactly the same as the client's JSON filename
   (e.g. `436-hawthorn-road`), since the workflow deploys to
   `--project-name=<slug>`.
2. In the Cloudflare dashboard, attach that client's custom domain
   (e.g. `besserhomes.tools.goodturtle.com.au`) to the new Pages project.
3. In Cloudflare Zero Trust → Access, add an Access policy for that
   hostname (who's allowed to log in — email OTP, Google SSO, etc.).
4. Upload any renders/videos/PDFs for the client into R2 under
   `goodturtle-client-assets/<slug>/`.
5. Push the client's `clients/<slug>.json` to `main` — the workflow builds
   and deploys it automatically from here on.

### One-time setup (whole system, do once)

- Create the R2 bucket: `goodturtle-client-assets`.
- Generate an R2 API token (Cloudflare dashboard → R2 → Manage API Tokens)
  and a Cloudflare API token with Pages edit permission.
- Add these as GitHub repo secrets (Settings → Secrets and variables →
  Actions): `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_ENDPOINT`,
  `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`.

### Scaling past ~15–20 clients

Creating one Pages project per client is simple and keeps each client fully
isolated, but becomes admin-heavy at scale. The alternative — one Cloudflare
Worker that reads the subdomain from the request and serves the matching
client's files straight out of R2 — collapses this to a single deployment
regardless of client count, at the cost of writing and maintaining that
Worker. Not needed yet; worth it once project-per-client management starts
to hurt.
