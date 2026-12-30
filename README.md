# Astral Almanac — public pages

Public landing and legal pages for the Astral Almanac Android app (publisher: Avant Garde Institute LLC, Poplar Bluff, Missouri). Static HTML/CSS only — no JavaScript, no analytics, no external assets.

Live at: https://di5cip1e.github.io/astral-almanac/

## Files

| File | Purpose |
|---|---|
| `index.html` | Landing page: what the app is, the six features, honest limits, privacy summary, FAQ. Google Play badge is disabled ("coming soon") until a listing URL exists. |
| `privacy.html` | Privacy policy. Truthful for the v1 local-first build: no account, no server, no network calls, no ads or analytics; full on-device data inventory; deletion steps. |
| `terms.html` | Terms of service: reflection/entertainment disclaimer, no guaranteed predictions, no medical/legal/financial advice, approximate ephemeris, billing section marked pending. |
| `delete-account.html` | Data deletion. No account exists in v1 — explains in-app "Delete all data", uninstall, and Clear storage, plus a contact route. |
| `llms.txt` | Plain-language summary for AI crawlers (what the app is and is not). |
| `robots.txt` | Allows crawling, points at the sitemap. |
| `sitemap.xml` | All pages with the live base URL. |
| `PAGES-REPORT.md` | Verification record: repo, live URLs, per-page 200/cmp proof, TODOs for the owner. |

## How it is served

GitHub Pages, branch `main`, root (`/`). To publish an edit:

```sh
cd /opt/data/esoteric-pages
git add -A && git commit -m "…"
HOME=/opt/data/home GIT_TERMINAL_PROMPT=0 git -c credential.helper=store push origin main
```

Then wait for Pages to rebuild and verify the served bytes (not by eye):

```sh
curl -s -o /tmp/served.html -w '%{http_code}\n' https://di5cip1e.github.io/astral-almanac/privacy.html
cmp /tmp/served.html /opt/data/esoteric-pages/privacy.html
```

## Before Play submission

- Confirm the support email (`support@astralalmanac.app` is a placeholder — see the TODO notes in the pages).
- Owner review of the legal wording: governing law, liability limitation, refund and billing sections are drafted, not settled.
- Add in-app links to these pages (Privacy Policy and data deletion are required in-app as well as on the listing).
- Re-check `privacy.html` against the shipped binary: if any network call, analytics, crash reporter or billing is added, the policy must be rewritten first.
