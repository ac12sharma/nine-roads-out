# Nine Roads Out

[![CI](https://github.com/ac12sharma/nine-roads-out/actions/workflows/ci.yml/badge.svg)](https://github.com/ac12sharma/nine-roads-out/actions/workflows/ci.yml)

The most beautiful day drives from Dublin, as a fast static website that is ready for ads and affiliate links.

- 29 pages: home, nine drive pages, four theme pages (coastal, mountain, historic and short drives), five long-form guides (the Newgrange solstice, the best time of year for each drive, and walks at Glendalough, Loughcrew and Hook Head), a car hire guide, a no-car guide, Your Ireland, a driving guide, About, Advertise, Contact, Privacy and cookies, Terms, and a 404 page.
- A trip planner chat on every page ("Where do you want to go?") that suggests drives by scenery, drive time or place, and finds places to eat by type and cuisine. It runs in the visitor's browser from the site's own data, so it costs nothing to run. You can optionally let it pass harder questions to Claude.
- Places to eat on every drive (30 cafés, pubs, restaurants and fine dining rooms), with filters for type and cuisine.
- Traveller levels: visitors tick off drives and tap counties on a map of Ireland to see what percentage of the Republic's 26 counties they've driven, and whether they're a Level 1, 2 or 3 traveller. Progress is saved only in their own browser, and results can be shared.
- Every page is plain HTML generated at build time, so it loads fast, ranks well and works without JavaScript.
- Search-ready: unique titles of 70 characters or fewer, descriptions, canonical links, share cards (Open Graph images) for every drive, structured data (TouristTrip, ItemList, BreadcrumbList, Article, FAQPage) checked against the schema.org vocabulary, `sitemap.xml` and `robots.txt`.
- Money-ready: reserved ad spaces that switch on when you add your Google AdSense ID; a "Plan this trip" box on every drive with car hire, stays and tour links; a car hire guide and a no-car guide written for people ready to book; labelled featured listings you can sell to local businesses; and a newsletter sign-up that switches on when you connect a provider.
- A printable route card and a GPX file of verified stops for every drive, and photo galleries: 12 credited Wikimedia Commons photos so far, ready for your own.
- Fact-checked: every drive's practical details are checked against official sources, with the date shown on the page ([docs/fact-check.md](docs/fact-check.md)).
- GDPR-friendly by default: fonts, images and scripts are self-hosted, analytics is cookieless, and ad consent is handled by Google's own certified consent message. The Privacy page is generated from the config, so it describes only what's switched on.
- Tested: 90 tests, including a 124-question trip planner evaluation (121 correct); type-checked with `tsc`; HTML validated; 0 axe-core WCAG 2.2 AA issues across 90 page views. On GitHub's CI runners, Lighthouse mobile performance is 92 on the home page and 97 to 99 on the other key pages, with 100 for accessibility, best practices and SEO ([docs/metrics.md](docs/metrics.md)).

## Commands

You need Node 18 or newer. There are no runtime dependencies.

| Command | What it does |
| --- | --- |
| `npm run build` | Builds the site into `dist/`. Deploy this folder. |
| `npm run preview` | Builds a copy into `preview/` with relative links and visible ad placeholders. |
| `npm run images` | Re-renders the scene pictures, share cards and icons (needs `npm i` and `npx playwright install chromium` first). |

### Checks

Install the dev tools once with `npm ci`, plus `npx playwright install chromium` for the browser checks. CI runs all of these on every push (see `.github/workflows/ci.yml`).

| Command | What it checks |
| --- | --- |
| `npm test` | Content validation, level maths, the built site's links, ids and sitemap, and the trip planner evaluation (fails under 90% correct). |
| `npm run eval` | Just the planner evaluation, listing every wrong answer. See [docs/planner-eval.md](docs/planner-eval.md). |
| `npm run typecheck` | `tsc --checkJs` over the JavaScript, with strict mode for `src/shared/`. |
| `npm run validate-html` | Every built page against html-validate's recommended rules (run `npm run build` first). |
| `npm run audit` | Every page in Chromium at 320, 390 and 1280 px: axe-core WCAG 2.2 AA, console errors, overflow, keyboard traps, the planner and map keyboard behaviour. Add `--dark` for the dark colour scheme. |
| `npm run lighthouse` | Lighthouse on six key pages, median of three runs. CI uses `lighthouserc.json`, which fails under 90 for mobile performance and 95 for accessibility, best practices and SEO. |
| `npm run page-weight` | Bytes and requests for every page as a phone loads it. |
| `npm run check-links` | Every external link (CI runs it weekly, as other sites go down). |
| `npm run check-seo` | Structured data against the schema.org vocabulary, Google's required fields, canonical URLs against the sitemap, robots.txt and Open Graph images (run `npm run build` first). |
| `node scripts/geocode-stops.mjs` | Rebuilds `src/content/coords.json` for the GPX files: keeps a stop's position only where OpenStreetMap and Wikidata agree within 1.5 km. |
| `node scripts/commons-shortlist.mjs` | Lists Wikimedia Commons photos per drive that meet the licence and size rules. Downloads nothing; every photo needs checking and approving by hand. |

Results and history are in [docs/metrics.md](docs/metrics.md) and [docs/accessibility.md](docs/accessibility.md). Every fact checked against an official source, and what changed, is in [docs/fact-check.md](docs/fact-check.md).

## Where things live

| File | What to change there |
| --- | --- |
| `site.config.mjs` | Domain, your name, contact email, AdSense ID and ad slots, analytics, affiliate links. Start here. |
| `src/content/trips.mjs` | All drive content: stops, roads, tips, links, search descriptions, scenery tags, the counties each drive passes through, and the place names the planner recognises. |
| `src/content/restaurants.mjs` | Places to eat on each drive. Add `featured: true` to a listing someone has paid for. |
| `src/content/guides.mjs` | The theme pages (coastal, mountain, historic, short) and the no-car guide. |
| `src/content/photos.mjs` | Your own photos for each drive (see "Adding your photos"). |
| `src/content/ireland-map.json` | County outlines for the Your Ireland map (Natural Earth, public domain). |
| `src/assets/app.js` | Everything interactive: the trip planner, traveller levels, the map, filters and the drive-time dial. |
| `src/functions/chat.js` | Template for the optional AI back end (see below). |
| `src/pages.mjs` | Page templates, including the driving guide, car hire guide, About, Advertise, Privacy and Terms text. |
| `src/assets/site.css` | All styling. |
| `src/assets/scenes.js` | The illustrated scenes. |
| `public/` | Fonts, icons, pre-rendered images and hosting headers, copied into the build as they are. |

## Launch checklist

The site is hosted on Cloudflare Pages, built from GitHub, so every push to `main` redeploys it. Pages Functions (click events, AI answers) need the Git integration, so don't upload `dist` by hand.

Every step that needs your account or a payment, in order, with the exact click paths and how each is checked: [docs/launch-checklist.md](docs/launch-checklist.md). Cloudflare Pages build settings: framework preset **None**, build command `npm run build`, build output directory `dist`. Node 22 comes from `.nvmrc`.

## Earning from the site

In roughly the order they start paying:

1. **Car hire affiliate.** The best fit for a road-trip site. Discover Cars pays a share of its profit on each booking and tracks clicks for a year. The links are on every drive page, the car hire guide, the no-car guide and the driving guide.
2. **Tours and stays.** GetYourGuide links appear on the drives where tours from Dublin exist and in the no-car guide; Booking.com links on every drive page. Swap in your tracked links.
3. **Featured listings.** Once you have a few thousand visitors a month, offer cafés, pubs, restaurants and places to stay on each route a featured spot (see `/advertise/`). Add `featured: true` to their entry in `src/content/restaurants.mjs`: they move to the top of that drive's list with a "Featured partner" label, their website link is marked sponsored, and the planner labels them too. Always label paid placements; it's required under Irish advertising rules and by Google.
4. **Newsletter sponsorship.** A labelled mention in the monthly email, once the list is worth something.
5. **Display ads (AdSense).** They pay per thousand views, so they only add up once traffic grows. Apply once the site has some search traffic.

What grows all of these is search traffic, and what grows that is more useful pages and your own photos. Good next pages: a drive-by-season guide, Newgrange solstice and booking tips, and a page for each drive's best walk.

## Adding your photos

Your own photos from the drives are the best upgrade you can make: they're original, Google rewards first-hand travel content, and they show up in image search.

1. Put the files in `public/photos/<drive id>/`, for example `public/photos/glendalough/upper-lake.jpg`. JPG, PNG or WebP, about 1600 px on the long side and under 400 KB each.
2. List them in `src/content/photos.mjs` with a description (`alt`) and, if you like, a caption and credit.
3. Run `npm run build`. A gallery called "On the road" appears on that drive's page. The build reads each photo's size and stops with a clear message if a listed file is missing.

## The trip planner, levels and places to eat

### How the planner works

The planner is the "Plan a trip" button in the corner of every page. It understands scenery ("the coast", "mountains", "castles"), drive times ("under an hour", "2 h 30"), places and stops ("anything near Kells", "Hook Head"), food ("lunch", "seafood", "fine dining", "vegan") and practical questions (tolls, speed limits, daylight, weather, car hire, levels). It runs entirely in the browser from a small data file the build generates, so there is no server, no cost and nothing to break.

To teach it a new place name, add it to that drive's `WORDS` list in `src/content/trips.mjs`.

### Traveller levels

Levels are based on how many of the Republic's 26 counties someone has driven in:

| Level | Name | Counties | Share |
| --- | --- | --- | --- |
| 1 | Day-tripper | 1 to 8 | up to 31% |
| 2 | Road-tripper | 9 to 17 | 35% to 65% |
| 3 | Grand tourer | 18 to 26 | 69% to 100% |

Ticking off a drive counts every county it passes through (listed in `COUNTIES` in `src/content/trips.mjs`). All nine drives together cover 14 counties, which is Level 2, so reaching Level 3 means driving further afield and tapping those counties on the map. Progress is stored in the visitor's own browser (`localStorage`) and is never sent anywhere.

### Places to eat

Listings are independent and unpaid unless marked `featured: true` (see "Earning from the site"). Each one links to a Google Maps search rather than a fixed address, so it keeps working if a place moves. Restaurants close and change hands more often than anything else on the site, so check `src/content/restaurants.mjs` whenever you re-check the drives.

### Optional: AI answers for questions the planner can't handle

By default the planner answers from the site's data and, when it doesn't understand a question, offers suggestions. You can let it pass those questions to Claude instead. It costs a small amount per question, paid to Anthropic.

1. Host on Cloudflare Pages with the Git integration (step 2 above), or deploy with `npx wrangler pages deploy dist` from this folder. Uploading the `dist` folder by drag and drop does not include the back end.
2. Create an API key in the [Claude Console](https://console.anthropic.com) and set a monthly spend limit there.
3. In the Cloudflare Pages project, open **Settings > Variables and Secrets** and add a secret called `ANTHROPIC_API_KEY` with the key. Optionally add `CHAT_MODEL` to use a different model.
4. Set `chat.ai` to `true` in `site.config.mjs` and push. The build generates `functions/api/chat.js` with the site's drives and restaurants built in, and Cloudflare serves it at `/api/chat`.
5. The function limits AI answers per visitor (5 a minute) and, with a KV binding called `CHAT_LIMITS`, per visitor per day and for the whole site per day. Set the limits in `chat.limits`. For a hard limit at the edge as well, add a rate limiting rule in Cloudflare (**Security > WAF > Rate limiting rules**) for `/api/chat`.

Full setup, costs and what's tested: [docs/ai-planner.md](docs/ai-planner.md).

The back end only accepts requests from your own domain, sends at most the last eight messages, and keeps replies short. Claude is told to recommend only the drives and places on the site and not to invent opening hours or prices. When it's on, the Privacy page automatically says that unanswered planner questions are sent to Anthropic to generate a reply.

## Keeping it accurate

Opening times and access change. Each drive's "Know before you go" list links to its official sources. Re-check those every few months, update `src/content/trips.mjs`, `src/content/guides.mjs` (bus and tour details change too) and `src/content/restaurants.mjs`, and change `checked` in `site.config.mjs`.

## Licences

Archivo and Newsreader are used under the SIL Open Font License. The licence files are in `public/fonts/`. County boundaries are from [Natural Earth](https://www.naturalearthdata.com), which is in the public domain.
