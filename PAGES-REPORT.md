# Astral Almanac — public pages report

Written 2026-12-30. Repo and live site were created and verified in the same session.

## Repo and URLs

- Repository: https://github.com/di5cip1e/astral-almanac (public)
- Local checkout: `/opt/data/esoteric-pages` (branch `main`)
- Pages source: branch `main`, root (`/`), enabled via `POST /repos/di5cip1e/astral-almanac/pages` → HTTP 201
- Live base: **https://di5cip1e.github.io/astral-almanac/**

| Page | Live URL | HTTP | Byte check |
|---|---|---|---|
| Landing | https://di5cip1e.github.io/astral-almanac/ | 200 | `cmp` identical |
| Privacy | https://di5cip1e.github.io/astral-almanac/privacy.html | 200 | `cmp` identical |
| Terms | https://di5cip1e.github.io/astral-almanac/terms.html | 200 | `cmp` identical |
| Data deletion | https://di5cip1e.github.io/astral-almanac/delete-account.html | 200 | `cmp` identical |
| `robots.txt` | https://di5cip1e.github.io/astral-almanac/robots.txt | 200 | served |
| `sitemap.xml` | https://di5cip1e.github.io/astral-almanac/sitemap.xml | 200 | served |
| `llms.txt` | https://di5cip1e.github.io/astral-almanac/llms.txt | 200 | served |
| `README.md` | https://di5cip1e.github.io/astral-almanac/README.md | 200 | served |

Verification method (unauthenticated curl, no credentials):

```
for p in privacy.html terms.html delete-account.html; do
  curl -s -o /tmp/served-$p -w '%{http_code}' https://di5cip1e.github.io/astral-almanac/$p
  cmp /tmp/served-$p /opt/data/esoteric-pages/$p
done
```

Build propagation: three polls, 404 → 404 → 200, then `cmp` clean on the landing page and every subpage. Unique probe string `astral-almanac-pages v1` is present in each page's head comment.

## Files created

| File | What it is |
|---|---|
| `index.html` | Landing: dark indigo/gold, CSS-only (no images, no JS). Six features (sky dashboard, planetary hours, Picatrix-style planner, sky-aware journal, daily tarot, numerology), a sample day/planner table labelled illustrative, "Honest limits", privacy strip, FAQ. Google Play badge is a non-clickable `<span>` — **no dead link**, no Play URL exists yet. No waitlist form: a static mailto-only form would be a fake, so it was omitted. |
| `privacy.html` | Local-first policy: no account/server/network calls/ads/analytics; full on-device data inventory (profile, journal + sky snapshot, activities, tarot draws); deletion via in-app "Delete all data", uninstall, or Clear storage; states future sync/subscription features would require a policy rewrite first. |
| `terms.html` | Reflection/entertainment disclaimer, no guaranteed predictions, not medical/mental-health/legal/financial advice, approximate ephemeris (~1°), no purchases in v1, billing + refund sections explicitly marked pending, liability/governing law (Missouri) flagged as owner-review wording. |
| `delete-account.html` | No account exists in v1; in-app "Delete all data", uninstall, Clear storage, what is deleted, no subscriptions to cancel, contact route. |
| `llms.txt` | What the app is and is not, for AI crawlers. |
| `robots.txt` | Allow all, sitemap pointer. |
| `sitemap.xml` | Four page URLs, `lastmod` 2026-12-30. |
| `.nojekyll` | Serve files verbatim. |
| `README.md` | File map, how to publish, pre-submission checklist. |
| `PAGES-REPORT.md` | This file. |

## Compliance notes carried over from PLAN-ANDROID §B

- **Health / money wording scrubbed.** The prototype's "Health & Vitality" and "Abundance & Money" categories are not used as feature copy on the landing page; the planner is described as "nine traditional electional categories" with study, writing, travel, creativity, love, career, courage, release named. No medical claims, no investment framing, no "predicts/guarantees/best/attracts".
- **Ephemeris not over-claimed.** Copy says "approximate (to roughly a degree)", "not observatory-grade", "not for navigation" — matching §B.5.2 rule 4.
- **Privacy policy matches Variant B (local-first).** The Data safety form should be answered "No data collected"; the only in-app obligation is the privacy-policy link plus the in-app "Delete all data" control, which the policy already documents.
- **CSAE page: DEFERRED, deliberately.** §B.4.9 concludes Child Safety Standards apply to anonymous/random chat and social/dating apps, and Astral Almanac is none of those (no chat, no other users, no UGC sharing, 18+ audience). Publishing a CSAE page would be an over-claim and, per the plan, "an over-claiming page is itself a review failure." If Play Console still shows a child-safety declaration question, answer it as an app without user-to-user interaction; only add a CSAE page if Console actually requires one.
- No testimonials, user counts, prices, or screenshots were invented. The landing page uses text and CSS only — no images, no external fonts, no third-party resources (checked: the only `<script>` is JSON-LD, the only external URLs are the canonical page URL and schema.org).

## TODO for Derek (owner)

1. **Confirm the support email.** Every page uses `support@astralalmanac.app`, which is a **placeholder** — no such mailbox is known to exist. It appears in the landing footer, privacy §10, terms §11, delete-account contact, and `llms.txt`. It is marked with visible `TODO(owner)` notes on the pages. Replace globally when confirmed, and update `llms.txt`.
2. **Review the legal wording.** These clauses are drafted, not settled:
   - Terms §9 (warranties, limitation of liability, data-loss wording) and §10 (Missouri governing law / venue).
   - Terms §6–7 (billing and refunds are placeholders — must be rewritten with real price, renewal, cancellation and refund mechanics before any paid tier ships).
   - Privacy §9 (future sync/subscription clause) — must be rewritten if any such feature ships; the policy is only truthful for a build with no network calls.
   - Confirm 18+ minimum age and the "not a medical device" language match the in-app About screen.
3. **Decide the CSAE question** if Play Console asks for it (see above).
4. **Add the Google Play link** when the listing exists: replace the disabled badge on `index.html` with the store link and remove the "no Play listing yet" notes. Currently there is deliberately no `play.google.com` URL anywhere on the site.
5. **Optional:** add a real mailing or contact address and, if wanted, a changelog page (ContextIQ has one; Astral Almanac does not need one pre-launch).

## What remains before Play submission

- **In-app links** to `privacy.html` (required in-app *and* on the listing) and to `delete-account.html`, once the APK ships. Verify the in-app links open the live URLs, not local assets.
- **Privilege/truth check on the shipped binary** before ticking "No data collected": grep the packaged assets for `http`, confirm no `loadUrl("https://…")`, no analytics/crash SDK, no billing library. If anything is added, `privacy.html` §3/§5 and the Data safety answers must change first.
- **In-app "Delete all data"** must exist in the built app for the Data safety deletion answer to be "Yes"; the policy and the deletion page both point at it.
- Store listing copy can reuse `llms.txt` / the landing paragraphs — keep the banned-claim rules in §B.5.2.
- After any edit: re-push, wait for the Pages build, and re-verify with `cmp` before entering URLs in Play Console.
