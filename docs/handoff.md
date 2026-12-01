# Handoff

Where the project stands on 1 December 2026, partway through Phase 5 (launch), for whoever picks it up next.

- **Repository:** [github.com/ac12sharma/nine-roads-out](https://github.com/ac12sharma/nine-roads-out) (public).
- **Branches:** `main` is what gets deployed. Work happens on `launch` and reaches `main` through pull requests the owner merges.
- **CI:** green on `main`.

## Ground rules from the owner

These apply to every phase:

- **Never invent facts**, reviews, statistics, prices or opening hours. Check claims against an official source and record them in [fact-check.md](fact-check.md). Where no source exists, soften or remove the claim and say so.
- **Every paid or affiliate link** carries `rel="sponsored"` and a visible disclosure. A test enforces this.
- **No secrets** in the repository or in chat. Tell the owner which dashboard field a key goes in.
- **No personal details** beyond what the legal pages already need. The public contact is hello@nineroadsout.com. Commits use the owner's GitHub no-reply address, which is set in this repository's git config: keep it that way.
- **No runtime dependencies.** Dev dependencies for tests and checks are fine.
- **Small commits**, each building on its own.
- **Ask first** before buying anything, creating accounts, pushing, deploying, merging, or anything irreversible.

## What's done

| Phase | Done | Docs |
| --- | --- | --- |
| 1. Audit | Playwright, axe, link and Lighthouse scripts; baselines recorded | [metrics.md](metrics.md) |
| 2. Quality | Shared planner and level modules; 90 tests (content, levels, site output, planner evaluation, newsletter, events, AI back end, policies); `tsc --checkJs` with strict mode for `src/shared/`; html-validate; WCAG 2.2 AA audit at 320, 390 and 1280 px in light and dark mode; CI with a Lighthouse budget | [planner-eval.md](planner-eval.md), [accessibility.md](accessibility.md), [metrics.md](metrics.md) |
| 3. Content and SEO | Practical details on all nine drives fact-checked, with a "checked" date on each page; FAQs with FAQPage data; five 800-word sourced guides; GPX files of verified stops; at least three related links on every page; schema.org validation (`check-seo`); titles of 70 characters or fewer; 12 credited Wikimedia Commons photos | [fact-check.md](fact-check.md), [image-credits.md](image-credits.md) |
| 4. Money and privacy | Buttondown sign-up wired but off; affiliate programmes listed; cookieless click events (off); AI planner with per-visitor rate limits (off); Privacy and Terms rendered from the config, with tests | [newsletter-setup.md](newsletter-setup.md), [analytics.md](analytics.md), [ai-planner.md](ai-planner.md) |
| 5. Launch, so far | Node 22 pinned, caching headers, launch checklist and AdSense readiness written; repository created and pushed; commit author emails rewritten to the no-reply address before the first push; pull request #1 merged into `main`; first CI runs on GitHub; Netlify and Vercel config removed (the site is hosted on Cloudflare Pages) | [launch-checklist.md](launch-checklist.md), [adsense-readiness.md](adsense-readiness.md) |

CI found one real problem on its first run: on GitHub's runners, which draw canvases without a GPU, the home page's animated hero scored 63 to 65 on mobile. The scenes now draw at most 24 frames a second, and the film grain is a CSS overlay, so the home page scores 92 there ([metrics.md](metrics.md)).

Current numbers:
- **Lighthouse on GitHub's CI runners (mobile, median of three):** home 92, other key pages 97 to 99; accessibility, best practices and SEO 100.
- **axe:** 0 issues across 90 page views.
- **Planner evaluation:** 121 of 124 correct, and 25 of 28 on the held-out set.
- **External links:** 0 broken.

Every switch in `site.config.mjs` is **off**: AdSense, the newsletter, Cloudflare Web Analytics, click events and AI answers. The Privacy page follows whatever is switched on.

## What's next

**Phase 5, steps 3 to 9 of [launch-checklist.md](launch-checklist.md).** Each needs the owner's account. Give the click path, wait for the owner, check it worked, then move on. In order:

1. Cloudflare account
2. buy `nineroadsout.com`
3. Pages project from GitHub (production branch `main`, build `npm run build`, output `dist`)
4. custom domain, plus a `www` redirect (find Cloudflare's current way to do it first)
5. Email Routing for hello@
6. Web Analytics (then set `analytics.cloudflareDashboard: true`)
7. Search Console and the sitemap

After launch: run Lighthouse on the live site and record it in [metrics.md](metrics.md). **Don't** apply for AdSense ([adsense-readiness.md](adsense-readiness.md)).

**Phase 6, after launch.** Rewrite the README for a portfolio reader, and write `docs/case-study.md`, CV bullets and a 60-second walkthrough. The owner's CV is in `reference/` (git-ignored). `reference/target-roles.md` and `reference/cv.pdf` don't exist yet; ask for them.

## What needs the owner

1. **The Cloudflare steps above**, including buying the domain.
2. **Merging** each pull request from `launch` into `main`.
3. **Later:** the Buttondown account ([newsletter-setup.md](newsletter-setup.md)) and the affiliate applications ([launch-checklist.md](launch-checklist.md)), once the site is live.
4. **Optional:** a ShareAlike photo of the Rock of Cashel, if the owner approves a specific file, and a Loughcrew photo of their own.
5. **Worth doing:** move the project out of `~/Desktop` (see "Working notes").

## Known gaps

- **Not fact-checked yet:** the route descriptions (history and descriptions of stops), the theme pages and the driving guide. The restaurant listings were checked in October 2026, before this work.
- **Planner misses** on the held-out set: "how fast can I drive", "international driving permit", "shortest drive". Fix them by adding similar cases to the tuning set, never by editing the held-out set ([planner-eval.md](planner-eval.md)).
- **Not tested:** screen readers, forced colours and target size ([accessibility.md](accessibility.md)); live API calls for the AI planner; whether Cloudflare Pages deploys the Functions the build generates into `/functions`. Check that on the live site before switching on click events or AI answers.
- **No photo:** Loughcrew, and the Rock of Cashel itself.
- **Six GPX stops** have no verified position: Long Woman's Grave, The Cut, the Nine Stones, the Vee, the Metal Man and Clonea Strand.

## Working notes

- **Verify from a real clone.** `git clone --branch launch https://github.com/ac12sharma/nine-roads-out /tmp/x && cd /tmp/x && npm ci && npm test && npm run typecheck && npm run build && npm run validate-html && npm run check-seo`. Copying the folder instead hides files git doesn't track.
- **The Desktop folder is synced and offloaded by macOS.** Reads can stall or time out, and even `git fetch` can take minutes. Build and test in a clone under the scratchpad.
- **Author email:** the local branch `backup/launch-before-email` holds the history from before the rewrite. It was never pushed and can be deleted once the owner is happy.
- **Sources that block automated fetches:** Citizens Information and NDLS. Read them in a browser. carlowtourism.com sits behind a Cloudflare challenge.
- **Wikimedia and Nominatim** need a User-Agent with contact details. The scripts use the site's public address.
- **Lighthouse varies** by several points between runs, so the budget uses the median of three. GitHub's runners have no GPU, which is why canvas-heavy changes need checking there.
