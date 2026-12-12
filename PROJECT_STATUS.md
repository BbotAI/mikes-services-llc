# Mike's Services LLC — Project Status

**Last updated:** 2026-12-11 (Saturday hours are now 8 to 3 on every page and in the schema, live in 8b341a8). Before that, 2026-12-07 (winter push: demo and excavation first; see the 2026-12-07 entry)
**Live:** https://mikeservicesllc.com · Blog https://blog.mikeservicesllc.com
**Repo:** `BbotAI/mikes-services-llc`, branch `main`, deployed by GitHub Pages

Start here in a new session. This file reflects the site as it actually is.
`MIKES_PROGRESS.md`, `MIKES_FIXES_V3.md`, `MIKES_FIXES_V4.md`, `BLOGS_DATA.md`
and the `*_TEMPLATE.md` files all predate June 2026 and describe an earlier
build. **This file supersedes them.**

---

## 1. The client

Septic, excavation, land clearing, demolition and building-pad contractor in
Salina, Kansas. Owner-operated, works the equipment himself.

| | |
|---|---|
| Address | 481 E Euclid Ave, Salina, KS 67401 |
| Phone | 785-488-7925 |
| Email | mradams@twinvalley.net |
| Facebook | https://www.facebook.com/share/1j1hJFp5p7/ |
| Service area | Saline, Ottawa, Lincoln, Dickinson, Ellsworth, Cloud counties |
| Hours | Mon to Fri 8 to 5, Sat 8 to 3, 24/7 emergency septic (confirmed by Kaleb 2026-12-11, was Sat 8 to 12) |

**Commercial:** $800 setup (paid) + **$250/month** subscription, two months paid
as of 2026-09. **Stripe auto-invoices on the 15th of each month.** A monthly SEO
progress report is emailed the same day — see §6.

**Client temperature (2026-09):** good. Reports a lot of calls leading to
projects. Specifically called to say the monthly report was the first time a web
service had shown him what he was paying for. He also said that if it were his
choice he would "do septic all day, better money" — which is why the content
programme is now septic-led. Keep sending the report; it is the single thing he
has volunteered praise for.

---

## 2. Architecture

Plain static HTML. No framework, no build step, no backend.

- `index.html`, `about.html`, `contact.html`, `service-area.html`, `services.html`
- Service pages: `septic.html`, `excavation.html`, `land-clearing.html`,
  `demolition.html`, `building-pad.html`
- `blog.html` — cards linking out to the Blogger posts
- `styles.css`, `main.js`, `images/`
- Contact form posts to **Formspree** (`https://formspree.io/f/xrevelll`)

**Deploy = `git push origin main`.** GitHub Pages serves it, usually live within
a couple of minutes. `CNAME` holds `mikeservicesllc.com` — do not delete it.

### DNS

Nameservers are **Cloudflare** (`aurora` / `carmelo`), same account as the other
KPW client zones.

```
mikeservicesllc.com       -> Cloudflare proxied (104.21.x / 172.67.x) -> GitHub Pages
www.mikeservicesllc.com   -> same
blog.mikeservicesllc.com  -> CNAME ghs.google.com   (Blogger)
```

Apex and www are **orange-clouded (proxied)**, and that is correct here — GitHub
Pages is happy behind Cloudflare. Do not copy the DogeBeats rule about grey-
clouding; that applies to Railway-hosted origins, not this site.

### The blog is a separate site, and that matters

`blog.mikeservicesllc.com` is **Blogger**, on a subdomain. Google treats a
subdomain as a distinct site, so blog authority does **not** flow to
`mikeservicesllc.com` the way a `/blog/` subfolder would. Blogger cannot serve a
custom domain from a subfolder, so this is structural and not worth fighting.

The mitigation is internal linking in both directions, and it appears to work —
see §5.

---

## 3. Blog workflow

`BLOG_AGENT.md` is the operating manual. Read it before touching blog content.
Summary:

- Mike (or the KPW agency brain) publishes to Blogger.
- The sync reads the public feed, finds posts whose permalink is not yet a card
  in `blog.html`, and prepends cards newest-first with matching `BlogPosting`
  schema.
- Match on **permalink, never title** — titles get edited after publishing.
- Each post also gets a `<p class="blog-callout">` link from its service page.

**24 posts live as of 2026-09-05, 24 cards, 13 schema blocks.**

New posts written by KPW go in `blog-drafts/` as finished HTML and are pasted
into Blogger by hand. That folder is **gitignored** so drafts never deploy.

Claude Code's own credentials have **no Blogger write scope**. The Apps Script
project in `kpw-agency-brain` does — see §4.

---

## 4. Related systems

**`kpw-agency-brain`** (separate repo) — the Apps Script project that generates
and publishes content for every KPW client. Relevant pieces:

- `Content.gs` builds post HTML. Its image alt/title generation was **broken for
  every client** until 2026-09-05; fixed and deployed as v189 / version 208.
- `BlogLinkMaintenance.gs` — manual maintenance function that injects a service
  page link into existing posts. Not on a trigger. `blogLinkAudit()` dry-runs,
  `blogLinkApply()` writes. Idempotent, safe to re-run.
- **Apps Script version ceiling: 200, hard.** 33 slots left. Read the deployment
  rule in `kpw-agency-brain/CLAUDE.md` before any deploy. `clasp push` costs
  nothing; only `clasp version` consumes a slot.

**Photo sync (website photos from the client portal).** Mike picks one photo
per slot at portal.kansasprairiewebworks.com -> Website Photos. Each pick is
saved to his Clients row (`Image Library URLs`, `type: website`) and is live
immediately: there is no review step. `.github/workflows/photo-sync.yml` runs at
:15 and :45, asks the Agency Brain `getWebsitePhotos` endpoint for the current
URL per slot, and overwrites the file(s) mapped in
`.github/photo-sync.config.json`. The HTML never changes, only image bytes.
Slots come from two places: one per row in the **Services sheet**
(`hero-<service-slug>`), plus photo-only sub-page slots from `SUB_PAGE_SLOTS`
in `kpw-client-portal/index.html`. **A new page needs its own image file and a
slot in both of those places, never a borrowed `hero-service-N.webp`.** See
2026-10-15.

**`kpw_credentials`** (separate folder) — `gsc-service-account.json` grants
read access to all six Search Console properties. `kpw_monthly_report.js`
generates the monthly client report.

---

## 5. SEO — where it actually stands

**The site is young. First search impression ever: 2026-06-19.**

| Month | Clicks | Impressions |
|---|---|---|
| June (from the 19th) | 6 | 198 |
| July | 15 | 621 |
| August | **20** | **690** |

Growing every month, more than tripled since launch, **with no Google Business
Profile live**. That is a normal ramp, not a problem. Do not read the small
absolute numbers as failure.

### Page performance, 28 days to 2026-09-02

| Page | Impr | Clicks | CTR | Avg position |
|---|---|---|---|---|
| `/` | 121 | 6 | 5.0% | 10.5 |
| `/land-clearing.html` | 111 | 3 | 2.7% | 36.3 |
| `/demolition.html` | 103 | 2 | 1.9% | 43.2 |
| `/building-pad.html` | 88 | 0 | 0% | 63.2 |
| `/contact.html` | 75 | 0 | 0% | 27.1 |
| `/septic.html` | 69 | 3 | 4.3% | 16.7 |
| `/services.html` | 67 | 0 | 0% | 57.3 |
| `/excavation.html` | 58 | 1 | 1.7% | 39.8 |
| `/about.html` | 29 | 3 | 10.3% | 9.0 |

**The problem is position, not click-through.** Service pages sit at 36–63,
i.e. page 4 to 7. Rewriting titles will not help a page nobody scrolls to.

### Internal links track ranking

| Service page | Inbound blog links (before → after 2026-09-05) | Avg position |
|---|---|---|
| `septic.html` | 10 → 15 | **16.7** |
| `demolition.html` | 3 → 4 | 43.2 |
| `building-pad.html` | 3 → 6 | 63.2 |
| `land-clearing.html` | 2 → 3 | 36.3 |
| `excavation.html` | 1 → 3 | 39.8 |

Septic had 3× the internal links of anything else and ranked 2–4× better. On
2026-09-05 all 24 posts were given a link to their service page. **Watch
`excavation.html` and `building-pad.html` — they got the biggest proportional
boost. Give it 3–4 weeks before judging; a single week is noise.**

### Septic is the wedge

`/septic.html` is the best-positioned service page, has the best service-page
CTR, and went 0 → 3 clicks in August. Newly converting queries include
`mike's septic tank service` and `septic companies near me`. He ranks **position
1** organically for `septic pumping near me`, `septic companies near me` and
`who cleans out septic tanks near me`.

### Ignore these impressions

`water removal salina ks` (pos 47), `concrete lifting salina ks` (64),
`crawl space encapsulation salina ks` (73), `land clearing basehor` (49). The
site mentions none of those services and no city outside the six counties —
**verified**. Google is speculating, the results sit on page 5–8, nobody sees
them. They inflate impressions and depress headline CTR. Not a content problem;
do not "fix" pages that do not exist.

---

## 6. Open items

- **Google Business Profile — PENDING, and it is the biggest single lever.**
  `client-data.json` has `google_business_url: ""`. He ranks position 1
  organically for several "near me" septic searches, all of which show a map
  pack above the organic results. He is winning the race in the wrong lane.
  A previous session also found a dead Google review button whose Place ID was
  never valid, so the profile linkage has a history of being shaky. **Kaleb is
  working on this as of 2026-09-05.**
- **Reviews.** Review count and velocity are top-three for local pack ranking,
  and this is Mike's job, not KPW's. He is doing plenty of happy jobs — every
  customer should be asked for a Google review by text the day the job finishes.
  Blocked behind GBP.
- **`building-pad.html` and `services.html` are dead pages.** 88 and 67
  impressions, **zero** clicks between them, positions 63 and 57.
- **Homepage is one push from real traffic.** 121 impressions at position 10.5 —
  literally the page-1 boundary, and his highest-volume page.
- **Breadth is hurting him.** Six services on a domain this young is why every
  service page is thin. Concentrate on septic for the next 90 days.
- **Monthly report, 15th of the month.** Confirmed working — last one drafted to
  Gmail, reviewed, sent, landed in inbox not spam. **Do not change that
  pipeline.** GSC access re-verified 2026-09-05. The only unverified step is the
  Gmail draft scope, which has a known re-auth failure path at
  `kpw_monthly_report.js:790`.

---

## 6a. Open items as of 2026-09-06

### Mobile PageSpeed: there is no regression. Do not "fix" it.

**This section previously claimed a regression from 88 to 74. That was wrong,
and it was wrong because it was written off two readings.** Corrected the same
day after measuring properly.

Every mobile reading taken on 2026-09-06, in order:

    74, 74, 76, 93, 93, 80, 80, 93, 93

The score does not sit at 74. It ranges **74–93 across runs of the same
unchanged page**, and the whole swing is LCP landing at either 2.6 s or 4.4 s.
Lighthouse mobile simulates a throttled connection and a low-end CPU on a
shared test fleet; that simulation is noisy, and this page sits right on a
threshold where the noise crosses a scoring band.

**What real users actually get, measured directly:**

| | |
|---|---|
| TTFB, 6 requests | 0.10–0.20 s |
| Hero image (34 KB) | 0.16–0.34 s |
| Desktop score | 92–93 |
| CLS | 0–0.001 |

The site is fast. There is nothing wrong with it.

**The head is already fully optimised** — checked line by line before assuming
otherwise: `preconnect` to both font origins with `crossorigin`, hero
`preload` with `fetchpriority="high"`, the font stylesheet loaded as a preload
then promoted so it never blocks first paint, `display=swap`, `noscript`
fallback, and gtag `async` below the critical head. Whoever did `282ea63` did
it properly. **The obvious "fix" of adding preconnect hints was recommended and
then found to be already present.** Read the whole head before proposing
anything here.

**The real consequence is in the client report, not the site.**
`kpw_monthly_report.js` takes a *single* PageSpeed sample. On the 15th it will
report whatever number it happens to draw from a 74–93 range, and a run that
lands on 74 after August's 88 will tell Mike his speed got worse when nothing
changed. Worth taking a median of three runs, or reporting a band rather than a
point.

**If anyone measures this again:** take at least four readings and use the
median. One or two readings cannot distinguish a regression from lab variance,
which is exactly the mistake recorded above.

### Search Console: "Alternate page with proper canonical tag" — FIXED, report will linger

Reported for `/index.html`; a validation attempt failed 2026-09-04.

**It was never an error.** That status means Google found a duplicate URL and
honoured the canonical — the tag working. `/index.html` canonicals to
`https://mikeservicesllc.com/` and the sitemap lists only the root. Requesting
validation will always fail, because the condition is permanent while the URL
stays discoverable. **Do not request validation again.**

**Cause removed 2026-09-06** (`2b3259c`): the header logo linked to
`index.html` on all 11 pages, so every crawl rediscovered the duplicate. All
now link to `/`.

**Verified live 2026-09-07** — `href="index.html"` returns 0 across `/`,
`/septic.html`, `/blog.html`, `/about.html` and `/contact.html`, the logo
anchor is `href="/"`, and `/index.html` still canonicals to `/` as it should.

**The GSC report will persist for weeks anyway.** Google keeps the URL in its
index until it stops recrawling it, which is unrelated to the fix. Seeing the
same email again is expected and needs no action.

---

## 7. Landmines

- **Never paste an external image URL into a Blogger post.** Blogger then emits
  a `lh3.googleusercontent.com/blogger_img_proxy/...` link. Those are signed and
  short-lived: they 403 when the website hotlinks them and the card silently
  falls back to `blog-placeholder.webp`, the blue tile. Three cards broke this
  way and were repaired 2026-09-05. **Always upload the photo through Blogger's
  own uploader.**
- **Set the custom permalink BEFORE publishing.** Blogger locks it at publish.
  Auto-generated slugs truncate mid-phrase — `adding-bathroom-to-shop-on-septic-in`
  is a real example on this blog.
- **Label vocabulary is fragmented.** `Mike's Services LLC` (5 posts) and
  `Mikes Services LLC` (5 posts) are the same label split by an apostrophe, so
  each archive page shows half his posts. Consolidate on the apostrophe version.
- **Do not grey-cloud the Cloudflare records here.** Proxied is correct for
  GitHub Pages. The DogeBeats grey-cloud rule is about Railway origins.
- **Do not let blog callouts pile up on a service page.** `septic.html` had
  accumulated 11, including three near-identical "installation cost" posts and
  two "how often to pump" posts. Pruned to 5 non-overlapping ones on 2026-09-05.
  Cap it around five.
- **`blog-drafts/` is gitignored on purpose.** Drafts must never deploy.

---

## 8. What happened on 2026-09-05

Commits: `be11a1d`, `07a62be`, `82a9a22` here, plus `4f71083`, `70c47f1`,
`51813b7`, `ae9cf75` in `kpw-agency-brain`.

- **Synced 5 posts** that were live on Blogger but missing from the site.
- **Fixed 3 blank blue thumbnails** — all three were `blogger_img_proxy` URLs
  returning 403. Repointed at the real Cloudinary originals.
- **Wrote 2 new septic posts** — the first written by KPW rather than the
  client. Targeted from real Search Console demand:
  `saline county septic services` (his strongest septic term, was position 11
  with no dedicated page) and the perc-test cluster (`septic perc test near me`
  already position 6 on zero content). A third pumping post was deliberately
  avoided — two already exist and would cannibalise each other.
- **Added service-page callouts**, then pruned `septic.html` from 11 to 5.
- **Linked all 24 blog posts to their service page** via
  `BlogLinkMaintenance.gs`. 12 changed, 0 failures, verified against the live
  feed.
- **Fixed the alt/title bug in `kpw-agency-brain/Content.gs`** — the footer logo
  carried `alt="<site url> <phone>"` on every post for every client, no image
  ever got a `title`, and hero alt was never HTML-escaped. Deployed as v189 /
  version 208.

**Verified after the run:** 24 cards, all 24 thumbnails HTTP 200, all 24 post
URLs HTTP 200, every blog link on every service page HTTP 200, 0 posts missing a
service link, 0 duplicate insertions.

---

## 2026-12-07: winter push, excavation and demolition first

**START HERE. Mike texted 2026-12-07: going into winter he wants to focus on
excavation and demolition.** Kaleb then asked for demo to lead: pole barns,
small houses, barns, sheds and small structures. This replaces the
septic-first content direction for winter. The septic push worked, so the
septic pages stay exactly as they are.

### Where the blogs stand

Drafts and all paste-in data (title, permalink, labels, description, alt):
`blog-drafts/excavation-demo-winter-2026/README.md`. **That folder is gitignored,
so it exists only on Kaleb's PC and OneDrive.** Kaleb pastes into Blogger by hand.
Drafts for posts that are live go in its `posted/` folder.

| # | Post | Status |
|---|---|---|
| 1 | Can You Excavate in Winter? | Kaleb says a post is **scheduled 2026-12-12** and it is this one. Draft file was deleted by accident and restored |
| 2 | Winter Demolition in Salina KS | to post |
| 3 | Pole Barn Demolition and Removal | to post |
| 4 | Old Barn Demolition | to post |
| 5 | Small House Demolition | to post |
| 6 | Garage & Shed Demolition | to post |
| 7 | Small Structure Demolition | **LIVE 12-07**, GSC indexing requested |
| 8 | Farmstead Cleanup | to post |
| 9 | Concrete & Foundation Demo Removal | **LIVE 12-07**, GSC indexing requested. Kaleb changed the title; slug is `concrete-foundation-demo-removal-salina-kansas` |
| 10 | Frost Line / Water Line Depth | to post, mid January |

The two live posts were checked: photo, alt, logo footer, service links, and
both cards on blog.html (blog-sync placed them). Kaleb is also posting to
Mike's Facebook.

### Rules for this content (Kaleb, 2026-12-07)

- **Mike handles permits.** Never tell the customer to call the city or county.
- Keep the wide price ranges and the link back to the July demo cost post.
- **Burying debris on the owner's land: leave it in.** Kansas allows it with
  state approval first, plus written OK from the owner and the city or county,
  and two feet of cover (K.S.A. 65-3407c). Posts 4 and 8 say so.
- No long dashes.

### Site change

`demolition.html` permit FAQ (visible text and JSON-LD) now says Mike handles
the permit. Live and verified.

### What Search Console says (June 7 to Dec 5; small counts, direction only)

- "pole barn pad site preparation service": 115 impressions, position 48.5 on
  building-pad.html. Post 3 targets pole barn tear-down and links there.
- Concrete removal: around 5. Home/house demolition: mostly 29 to 41, with
  "home demolition near me" at 7. Excavation "near me" terms: 4 to 9.
- Ignore Augusta, Towanda, Andover and Rose Hill: outside his six counties.
- 28 days to Dec 4: main site 10 clicks / 4,505 impressions (was 17 / 2,220),
  blog 10 clicks (was 4). sewer-drain-cleaning.html is 2,983 of those
  impressions with 0 clicks, so do not read the jump as growth.

### What Mike needs going into winter, in order

1. **Kaleb:** post the remaining blogs on the README schedule, and Request
   Indexing on each.
2. **Kaleb:** paste the new permit answer into the live July post (House
   Demolition Cost in Central Kansas). Still the old wording on 12-07; Claude
   cannot edit Blogger. Replacement: "It depends on where the building sits. In
   Salina and Abilene, permits are typically required. In rural areas of Ottawa,
   Lincoln, or Cloud County, requirements vary. Either way, we handle the permit
   for you before work begins."
3. **Ask Mike:** does he want small one-building jobs (posts 6, 7)? Is he OK
   helping with the state burial paperwork (posts 4, 8)? Does he fix frozen
   water lines, and is 42 inches still his minimum (post 10)? Does he rough in
   pads in winter and finish later (post 1)?
4. **Offered, not approved:** move excavation and demo up on the homepage, which
   still leads with septic. Leave the septic pages alone. Ask Kaleb first.
5. **After the posts are up:** link the best demo posts from demolition.html as
   callouts. Cap about five per page.
6. **Photos:** real demo, pole barn and excavation photos. Larger than 206x206.
7. **Google Business Profile:** last known blocked in Google's verification.
   Still the biggest lever for "near me" searches.
8. **Check mid January:** demolition.html 40.9 and excavation.html 22.7 average
   position (28 days to Dec 4) are the numbers to beat.

## 2026-12-03 — mobile bar: Directions button replaced with Form

Kaleb's request: the floating bottom bar (Call / Text / Directions) sent people
to 481 E Euclid, which is Mike's equipment yard. He works out of his truck, so
customers should not drive there. The third button is now **Form** and goes to
`contact.html#contact-form`.

- All 16 pages: the third `mobile-cta` link changed from the Google Maps
  directions URL to `<a href="contact.html#contact-form" class="mobile-cta-item">Form</a>`.
- `contact.html`: the Formspree form got `id="contact-form"` and an inline
  `scroll-margin-top:100px`, so the sticky header does not cover the first field
  when the anchor jumps. It is inline, so no styles.css cache bump was needed.
- **Not changed (scope was the bottom bar only):** the **Get Directions** buttons
  in the contact block of `index.html` (line ~636) and `contact.html` (line ~197)
  still route to the yard address. Ask Kaleb before removing those.

## 2026-11-15 — November report read against fresh GSC, one title change

Kaleb flagged the 11-15 report (already sent): impressions up 376% to 3,190,
clicks 16 (down 6%), average position "slipped" 15% to 21.1, and Excavation
"slipped 17 places, 14 to 31". Re-pulled GSC (10-15 to 11-12 vs 09-17 to
10-14, page, query and country splits) before touching anything.

**The slips are mix effects, not lost rankings. Nothing on the site broke.**

- **Average position:** the new `sewer-drain-cleaning.html` drew **2,054 of
  the 3,190 impressions** (64%) at position 17.7. Adding a page that ranks
  17-18 on 2,000 new impressions drags the site average toward 18 even if no
  existing ranking moved. Per-query, brand terms held or improved:
  `mikes` 30 -> 45 impr at 6.3 -> 6.6, `mike septic service` 25.5 -> 17.9.
  The 10-16 watch item (homepage title change; brand must hold by
  mid-November) **passes**.
- **Excavation 14 -> 31:** the page went 62 -> 79 impressions, and the new ones
  are `dirt contractor augusta ks` (88.5), `excavation services augusta ks`
  (77.5), `excavation company augusta ks` (97.0). Augusta and Haysville are
  outside his six counties. Google is testing him on far-off searches at page
  8-10, and those pull the page average down. In-area terms are unchanged.
  It is the same thing as the "ignore these impressions" list in §5.
- **Sewer page: 2,054 impressions, 0 clicks.** 2,020 are US, 1,922 are
  mobile at 16.6. Many queries sit at 6-15 (`sewer backup cleaning services
  near me` 6.5, `yard drain cleaning services` 6.8). Most of this is
  "near me" and generic indoor plumbing (kitchen, bathroom, roof, pool deck
  drains) shown to people who are not in Saline County. They see "Salina, KS"
  and skip it, correctly. **A title rewrite will not convert out-of-area
  searchers. Left alone.** Its six-week bar date is 2026-11-23: position
  under 30 is met (17.7), and the click is not yet.

**Changed:** `septic.html` title, og:title and twitter:title went from
`Septic Service in Salina & Saline County, KS` to **`Mike's Septic Service |
Salina & Saline County, KS`**. People search his name with septic
(`mike septic` 30 impr, `mike septic service` 29 impr), and Google sends them
to septic.html at position 38.5 and 17.0, and to services.html at 77-82,
because no page title says "Mike's Septic". All the geo terms stay. Sitemap
lastmod is bumped. **Watch:** by mid-December, `mike septic` should move up
from 38.5, and `saline county septic services` must not drop. If it does,
revert.

**Not changed, and why:**
- **GSC "Alternate page with proper canonical tag" on `/index.html`**
  (validation failed 10-19). The same non-error is explained in §6a. Re-checked
  live today: `/index.html` canonicals to `/`, and no page links to
  `index.html`. **Do not request validation again.**
- **Cloudflare:** origin p50 is 123 ms and p95 is 208 ms. The 3 MB on
  `og-septic.jpg` is about 48 fetches of a 64 KB link-preview image, from
  social crawlers and shares. That is healthy, so no action.
- **The report narrative** called both mix effects slips. **Fixed the same
  day at Kaleb's request:** position is now compared like-for-like (the same
  searches in both months), and so is Biggest move. Re-run on November's data,
  it reads "improved from 32.8 to 24.6 on the searches you showed up for in
  both months". Details are in kpw-agency-brain `SYSTEM_STATUS.md`, 2026-11-15.

**Blog leaf links: corrected.** "Run `blogLinkApply()`" was wrong: the
script only knew the hub pages, so it would have changed nothing. **0 of 26
posts link a septic leaf.** The script now maps 5 posts to their leaf
(inspection, perc test, repair, and pumping x2). **Applied and verified
live 2026-11-15**: 5 posts changed, and all four leaf pages return 200. No
post covers sewer and drain cleaning, which is the content gap for the page
with 2,054 impressions. GBP is still the biggest lever: LilyPad shows up on
the map, and Mike has no listing there.

---

## 2026-10-17 — share button when opened from the home-screen icon

**Why:** saved to a phone's home screen, the site opens as an app with no
browser bar, so there was no way to share or copy the page link. Desktop and
the normal phone browser were never affected.

**Fix:** a self-contained block appended to the end of `main.js` adds a round
Share button bottom-left, above the Call/Text bar, **only** when
`(display-mode: standalone)` matches or `navigator.standalone` is true. Tap
opens the phone's share sheet (`navigator.share`) with the canonical URL;
where that is missing it copies the link and shows "Link copied", with a
`prompt()` as the last fallback. Button colour #1C3D5A (site navy). `main.js` cache query
bumped to `?v=3` on every page, because Cloudflare would otherwise serve
the old script for hours (see the stale-asset trap). Same code on
kansasprairiewebworks.com, mikeservicesllc.com and procleaningsalinaks.com.

**Tested** at 390px in headless Edge with `navigator.standalone` forced on all
three sites. Not yet confirmed on a real phone: open from the home-screen
icon, tap Share.

## 2026-10-16 — septic-first site pass: layout, card edges, footer site map, no long dashes

**Why:** Mike wants to focus on septic ("do septic all day"), and Search
Console agrees: septic is about 29% of impressions. The homepage still read as
a general contractor: one septic card among five equal ones, an H1 splitting
septic, excavation and land clearing three ways, and a footer with two links.
Kaleb framed the other services as **the site work that completes a septic
job**, and said they should not be removed. That framing is now the site's
structure.

**Homepage (index.html), top to bottom:**
- H1 is now **Septic Service in Salina & Central Kansas**. The lead still names
  excavation, land clearing, demolition and building pads, so those terms stay
  on the page. The title tag is unchanged apart from its dash.
- **Septic Services:** six image cards (installation plus the five leaves),
  orange top edge, keyword anchor text. This grid is `#serviceGrid`, so
  main.js still sees it as non-empty and stays a fallback.
- **Why Folks Call Mike for Septic:** a navy strip with three points (own
  truck and equipment, 24/7, straight answers). These are claims the site
  already made.
- **Site Work Around Your Septic Job:** the four other services as smaller
  navy cards.
- Featured project, testimonials (now 3 across), areas, About and FAQ copy
  were rewritten septic-first in Mike's plain voice.

**Every page:**
- **Footer site map** with Septic Services, Site Work and Company columns,
  identical on all 16 pages. This is Kaleb's "navigation to go throughout
  the website".
- Card edges: sibling cards (the septic cross-link cards) now match the
  service cards. A Septic Installation card leads every service grid, has the
  orange edge, and links to the five septic pages. The site-work pages'
  "Other Services" intros now tie back to septic.
- Hero overlay is left-weighted and darker, so white text holds on bright
  photos. **Each septic leaf hero now shows its own photo**
  (`hero-<page>.webp`) instead of the septic installation photo.
- Inline text links use the brand orange, not browser blue. Breadcrumbs and
  card sublinks stay plain.
- `services.html` is now Septic Services (6) + Site Work (4).
- The contact form's Service Needed list includes all five septic services.
- `styles.css?v=4`.

**Long dashes: zero in visible text, titles, alt text and JSON-LD on all 16
pages.** About 200 were rewritten. Prose was done by hand. Titles use
` | `, alts use `by Mike's Services LLC`, and blog post titles use a colon.
**`blog-sync.js` now cleans card text with `undash()`** (title dash becomes
a colon, excerpt dash becomes a comma), because the Blogger posts themselves
still contain dashes. The Brain's post generator has no rule against them;
that is a Brain-side change Kaleb has not decided on.

**Photos:** `card-<page>.webp` (800x450) is new for the five leaves. Each
leaf slot in `photo-sync.config.json` now writes both the hero and the card.
The perc test upload (2026-10-16 02:53:50 UTC) missed the 02:53:36 sync run by
14 seconds, and GitHub's next scheduled run was late. `photo-sync.js` was run
locally to publish it and the excavation upload. That run writes the same
files and state the Action does.

**Hours, resolved the same day (superseded 2026-12-11: Saturday is now 8 to 3):** Kaleb confirmed **Mon to Fri 8 to 5, Sat 8
to 12, plus 24/7 emergency septic**. The contact page, the footer on every
page and §1 now match the JSON-LD, which already said this.

**Link previews and search snippet (same day):**
- No page had Open Graph or Twitter tags, so a shared link showed no photo.
  All 16 pages now have them, each with a 1200x630 JPEG
  (`images/og-*.jpg`) built from Mike's own upload. Photo-sync writes these
  too (36 targets), so they follow his photos.
- **Homepage title changed** to `Mike's Services LLC | Septic & Excavation in
  Salina, KS`. GSC (2026-07-15 to 10-14) shows the homepage's traffic is brand
  searches: "mikes" 35 impressions at position 5.5, plus "mikes septic" and
  "mikes excavating". The old title did not contain the name, and it nearly
  duplicated septic.html's title, so the two competed for "salina septic"
  (homepage at 32.9) and "saline county septic services" (34.6). septic.html
  now owns those terms alone. **Watch:** brand queries should hold or improve
  by mid-November. If "mikes" drops, revisit.
- The homepage LocalBusiness description is septic-first and names 24/7
  emergency septic.
- Hyphens used as dashes in two titles, an About and a Service Area
  description, and five leaf alts were rewritten.

**Verified:** `verify-septic-cluster.mjs` passed all 27 checks. 883 local
links, images and backgrounds checked, 0 missing. Every JSON-LD block
parses. Desktop and mobile full-page renders show 0 broken images and 0
errors. Blog-sync dry run found 26/26 posts carded.

---

**Later the same day:** secondary buttons are now filled orange, and the
card links sit on one line. **Blurry photos:** five uploads are only
**206x206** (pumping, sewer & drain, repair, inspection, excavation), likely
saved from a thumbnail rather than the camera roll, so they are stretched to
1200px. The fix is re-uploading the originals. The portal now warns on any
website photo under 900px, so Mike can see which ones to replace. Kaleb
requested indexing on the new pages the same day.

---

## 2026-10-15 — septic pages get their own photos and portal slots

**The bug Kaleb caught:** the five septic pages from 2026-10-12 were showing
other services' photos. `septic-pumping` used `hero-service-2.webp` (land
clearing), `sewer-drain-cleaning` used `-3` (excavation), `septic-repair` used
`-4` (demolition), `septic-inspection` used `-5` (building pad) and
`septic-perc-test` used the orphaned June `septicHero.webp`. `hero-service-N`
is not a stock pool. Photo sync overwrites each one from a specific service's
slot.

**Fix, three repos:**
- **This site:** each page now points at its own file,
  `images/hero-<page>.webp`, seeded with a copy of `hero-service-1.webp` (the
  septic installation photo) so every septic page shows a septic photo until
  Mike uploads. `septicHero.webp` is now unreferenced.
- **`.github/photo-sync.config.json`:** five new slots, `hero-septic-pumping`,
  `hero-sewer-drain-cleaning`, `hero-septic-repair`, `hero-septic-inspection`,
  `hero-septic-perc-test`, each writing its page's file at 1200x675.
- **`kpw-client-portal`:** `SUB_PAGE_SLOTS` adds those five as cards directly
  under SEPTIC INSTALLATION HERO on Mike's Website Photos screen. His existing
  10 slots are unchanged.

**Why not five Services sheet rows:** a Services row also feeds Research.gs,
Content_Ideas and the blog rotation weight. Five septic rows would have
started five research jobs and changed what gets posted. These pages only need
a photo. No Apps Script change and no version slot was used:
`saveWebsiteImage` accepts any slot name, and
`getClientContentEligibleEntries_` (Client.gs) already excludes `type: website` entries, so these photos cannot leak into blog posts.

**Verified:** the portal was rendered headless against live data. Mike shows 15
slots, 10 with photos and the 5 new ones empty under Septic Installation, and
there were no page errors. Pro Cleaning still shows exactly her 10 slots. A
`photo-sync.js --dry-run` against the live endpoint reported the 5 slots as
"not set by the client yet" and changed nothing.
`verify-septic-cluster.mjs`: all checks pass.

**Next:** Mike uploads five septic photos. Each one reaches the site within
about 30 minutes, with nothing for Kaleb to do.

---

## 2026-09-16 — his blog has the Blogger empty-canonical bug (not in the emails yet)

No Search Console email for Mike's properties this round, but
blog.mikeservicesllc.com has the same theme defect found on the KPW and Pro
Cleaning blogs: every post emits a second `<link href='' rel='canonical'/>`.
The cost is already visible. Google is serving the `?m=1` copies instead of
the posts: **338 impressions / 6 clicks on the `?m=1` land-clearing cost post,
180 on the `?m=1` septic installation cost post.**

- Fix: remove the hand-added `<b:if>` canonical block in Blogger -> Theme ->
  Edit HTML. Steps and verify command: `BLOGGER_CANONICAL_FIX.md` (rewritten).
- His blog sitemap was last read by Google **2026-07-02** (9 URLs; the blog now
  has 25+). Resubmit after the theme fix.
- Full record: kpw-agency-brain `SYSTEM_STATUS.md`, 2026-09-16.

---

## 2026-10-12 — Phase 1 shipped: five septic leaf pages + a dropdown nav

**Fresh Search Console pull the same day** (90 days, 2026-07-12 → 2026-10-10,
service account, both properties). This replaces the §5 read, and one number
in §6/§2026-09-27 was simply wrong.

### ❌ THE OLD CLAIM "SEPTIC IS ~17 IMPRESSIONS A MONTH, ONE QUERY" WAS WRONG

Over 90 days: **76 septic-family queries, 328 impressions, 2 clicks — 28.7% of
all site impressions.** Septic is nearly a third of his search footprint. The
17-impression figure came from counting one query instead of the family.

**And the shape of it is the whole strategy:**

    HE IS ALREADY TOP-12 HERE, AND THE VOLUME IS NOT:
      septic companies near me              1 impr   pos  1.0
      septic pumping near me                1 impr   pos  1.0
      septic tank installers                1 impr   pos  2.0
      septic inspection services            1 impr   pos  4.0
      septic installation companies near me  4 impr   pos  5.8
      septic perc test near me               1 impr   pos  6.0
      septic tank pumping near me            7 impr   pos 10.6
        (~20 terms, all 1-7 impressions each)

    THE VOLUME IS HERE, AND HE IS ON PAGE 3:
      mike septic service                   43 impr   pos 39.2   BRAND
      saline county septic services         37 impr   pos 27.8
      mike septic                           28 impr   pos 34.1   BRAND
      salina septic                         12 impr   pos 30.8

🔴 **"Near me" is geo-personalised, so it only fires for people physically
close, and rural Saline County has not got the population to make it matter.
Ranking #1 on "near me" here is worth about one click a quarter.** The
winnable targets are the explicitly geo-modified terms at positions 27-31.
**76 impressions are people typing his own name** and landing at 34-39, plus
`mikes` alone at **103 impressions / 0 clicks / position 5.8**, the biggest
single query on the site.

### 🔴 THE BLOG WAS BEATING THE MONEY PAGE — THIS IS WHY THE HUB EXISTS

Same query, both properties, same 90 days:

    saline county septic services
      blog.mikeservicesllc.com      23 impr   pos 11.0
      mikeservicesllc.com/septic    37 impr   pos 27.8   <- 17 positions WORSE

Same on land clearing: the blog holds `land clearing` at **229 impressions,
position 18.0**. **And the blog converts nothing** — 0 clicks on all 39
septic-family impressions, because it is a Blogger subdomain with no quote
form and no phone CTA above the fold.

On 2026-09-05 a post was written targeting `saline county septic services`.
It worked. It just won on the wrong domain. **That was our error, and the
hub-and-spoke wiring below is the correction.**

### What shipped

**Five new leaf pages**, each targeting a DISTINCT query cluster so they
cannot cannibalise each other or `septic.html`:

    septic-pumping.html        already pos 1-16 on 5 pumping terms, no page
    sewer-drain-cleaning.html  ~77 impressions, pos 42-95, ZERO coverage
    septic-repair.html         carries the 24/7 claim, had no page
    septic-inspection.html     1-2 impr, already pos 4-7  <- WEAK BET, see below
    septic-perc-test.html      1 impr, already pos 6.0    <- WEAK BET, see below

✅ **The sewer/drain cluster is the real find.** 15 queries, ~77 impressions,
every one at position 42-95, and **not one of the 26 blog posts touches it.**
`sewer backup cleaning services near me` 17 impr pos 61.8,
`emergency sewer backup near me` 13 impr pos 42.1,
`underground drain cleaning service` 11 impr pos 72.6,
`yard drain cleaning services` 10 impr pos 50.1,
`sewer line repair salina ks` pos 42.0. Kaleb confirmed Mike does this work
— lateral and sewer lines, pump out and clean out, has the truck, 24/7.
**LilyPad has a dedicated `/sewer-services-salina/` page for exactly this.**

⚠️ **Inspection and perc test are honestly the two weakest pages in the set**
on search volume, and were built because Mike does the work and because the
blog README calls inspection a realtor referral asset. **Same six-week bar
applies to them as to the other three.**

### ❌ WHAT WAS REFUSED, AND WHY — DO NOT REVISIT WITHOUT A REASON

Kaleb asked for **geo pages per town, LilyPad-style** ("if it helps Mike
rank"). **It does not, so they were not built.** LilyPad splits
`/sewer-services-salina/` because they serve **two** markets, Salina and
Hutchinson. Mike serves one market across six counties. Service x town would
be up to 18 near-identical pages, which is the doorway-page pattern Google
names explicitly, and the volume is not there:
`septic tank pumping valley falls ks` drew **4 impressions in 90 days.**
**Geo lives INSIDE each page** — title, H1, copy and `AdministrativeArea`
schema — which is what `septic.html` already does (Salina x10, Saline x13).

### ✅ THE DROPDOWN NEEDED NO JAVASCRIPT, AND THE 2026-09-27 OBJECTION WAS WRONG

The §2026-09-27 entry rejected a dropdown partly because `main.js initNav`
binds `closeNav` to **every** `nav a` click, so a parent item would slam the
mobile menu shut on tap. **That fact is true — verified again today — but the
conclusion drawn from it was not.** It assumed a JS accordion was required.

    desktop   CSS :hover / :focus-within opens the panel
    mobile    sub-items render as an indented list, always visible
    parent    stays <a href="septic.html"> — tapping it on a phone goes to
              the hub AND closes the menu, which is CORRECT, not a bug

**`main.js` was not touched at all.**

### 🔴 THE FIXED max-height CAP IS GONE, AND THAT BUG CLASS IS CLOSED

`.nav.nav--open` was `max-height: 520px` with `overflow: hidden`, against a
measured need of 422px. The six sub-items take the open nav to **698px** —
straight through the cap, and the failure is **silent**: it just eats the Get
a Quote CTA. Raising the number would only move the cliff; an iPhone SE has
~600px of room, less than the menu now needs.

It is now `max-height: calc(100dvh - 64px)` with `overflow-y: auto`.
**Measured in headless Chromium:**

    iPhone 14  390x844   content 698px   visible 698px   0px clipped
    iPhone SE  375x667   content 698px   visible 603px   95px, SCROLLABLE

**95px that the old cap would have silently swallowed.** There is no longer a
magic number to outgrow.

### The hub-and-spoke wiring — the part that actually makes this rank

`septic.html` holds 21 internal links and sits around position 16.7. The
leaves share that instead of competing for it:

  - `septic.html`'s four-item service list is now **six linked items**, anchor
    text matching each leaf's target query (3 links to each leaf in total)
  - a sibling grid on the hub, and on every leaf, linking the whole cluster
  - the **homepage** septic card gained a sub-link row — `/` is the strongest
    page on the site (121 impr, pos 10.5), so those are the best internal
    links available
  - `BreadcrumbList` JSON-LD **plus a visible trail** on the hub and all five
    leaves, verified to match each other exactly. **This is what §6 meant by
    breadcrumbs being a prerequisite** — they were pointless on a flat site
    and they earn their keep now that `Home > Septic Service > Pumping` is
    real hierarchy
  - `sitemap.xml` rebuilt: 16 URLs, and **`<lastmod>` on every entry** (it
    previously had zero, flagged in §6 as a prerequisite)
  - `styles.css?v=2` → **`?v=3`** across all 16 pages, per the cache-busting
    rule at the top of `styles.css`. `main.js?v=2` is unchanged because
    `main.js` is unchanged.

⚠️ **STILL OUTSTANDING, AND IT IS KALEB'S TO RUN:** the 14 septic blog posts
should point at the matching new leaf with exact anchor text. That needs
`blogLinkApply()` in `kpw-agency-brain` and was deliberately not touched from
here. **Until that runs, the blog still outranks the cluster for
`saline county septic services`.**

### Verified before commit

`verify-septic-cluster.mjs` in the `run-mikes-services-llc` skill. Headless
Chromium, local server, measurements not screenshots — both failure modes
here are silent. **All checks passed:** 0 console errors and HTTP 200 across
all 16 pages; dropdown closed by default, opens on hover AND on keyboard
focus, 6 items, all on-screen; desktop nav one row at 452px; mobile 14 links
all with real dimensions on both viewports, CTA reachable, sub-link tap
navigates, no horizontal overflow; visible breadcrumb string identical to the
`BreadcrumbList` JSON-LD on all six pages. Plus 0 broken internal links or
images across 16 pages, HTML nesting balanced, and 4/4 valid JSON-LD blocks
per leaf (`LocalBusiness`, `Service`, `BreadcrumbList`, `FAQPage`).

### 🔴 THE BAR, SET IN ADVANCE

`building-pad.html` is the control group: **88 impressions, 0 clicks,
position 63**, and `services.html` is **67 / 0 / 57**. Breadth is what made
those thin.

**Each new leaf must reach position <30 and >=1 click within six weeks of
being indexed — so by 2026-11-23.** A leaf that behaves like
`building-pad.html` gets folded back into `septic.html` rather than defended.

⚠️ **AND AN HONEST CEILING: this probably will not take `salina septic` to
the top of page 1 on its own.** LilyPad has been in Salina since 2016, is BBB
A+, and **absorbed Fuller Septic, which served Saline County from 1952** — so
they hold 70+ years of local brand equity, a live GBP and reviews. Mike's GBP
is **blocked in Google's verification step, not forgotten** (Kaleb is on it).
This cluster is the best available move *while* GBP is blocked. It is not a
substitute for it. Expect positions 27-31 to move into the teens.

---

## 2026-09-27 — Phase 0 of the septic push: internal linking, not new pages

Fresh Search Console pull the same day (28 days, `kpw_seo_check.js`):
**748 impressions / 21 clicks (+40%) / avg position 24.1**, mobile 89,
desktop 100. Growth is holding.

### What the septic numbers actually say

Broken out by query type, which is the part that changes the plan:

| Query | Impr | Pos | Type |
|---|---|---|---|
| `mike septic service` | 20 | 35.2 | **brand** — looking for him by name |
| `mike septic` | 16 | 34.4 | **brand** |
| `saline county septic services` | 17 | 15.9 | real non-brand, in-area |
| `septic system installation wichita ks` | 15 | 38.0 | **out of area — ignore** |
| `septic companies near me` | ~1 | **1.0** | he is #1, it produced 1 click |

Non-brand in-area septic demand is roughly **17 impressions a month, one
query**. He is already position 1 for `septic companies near me`,
`septic pumping near me` and `who cleans out septic tanks near me`, and that
yields about one click, because a map pack sits above organic on all three and
`client-data.json` still has `google_business_url: ""`. **Zero emergency-septic
queries appeared in 28 days.**

The read: the cap on septic is the missing Google Business Profile and 36
impressions/month of people searching his own name at position 35 — not a
shortage of septic pages. A five-page septic architecture was proposed
(hub + installation + repair + pumping + emergency, behind a dropdown nav).
It was cut to Phase 0 first, for the reason already in §6: breadth is what
made every service page thin, `building-pad.html` is the control group at 88
impressions / 0 clicks / position 63, and `services.html` is a hub that
already earns nothing at position 57.

### What shipped

1. **Flat `Septic` nav item, first position, on all 11 pages.** No dropdown.
   The nav is hand-duplicated and byte-identical across every page (there is
   no include and no build step), so a two-level menu would have meant 11 nav
   edits plus new CSS plus new JS — and `main.js` `initNav` binds `closeNav`
   to *every* `nav a` click, so a parent item would slam the mobile menu shut
   on tap before a submenu could open. Not worth it for this.
2. **The homepage service grid is static HTML now** (`index.html`), five
   cards, JS-enhanced rather than JS-generated. It was
   `<div id="serviceGrid"><!-- Cards injected by main.js --></div>` — meaning
   the site's strongest page (position 10.5, highest volume) passed **no
   crawlable link to any service page**. Anchor text is the service name, not
   "Learn More", so the link carries the keyword.
3. **`main.js renderServices()` is now a fallback.** It returns early if the
   grid already contains a `.service-card`. The `services` array is still how
   you toggle a service on or off — **edit index.html AND main.js or the two
   drift.**
4. **Asset cache bust `?v=1` -> `?v=2`** on all 11 pages. Required: returning
   visitors hold the old CSS otherwise. This is what `84fe744` was about.
5. **`.nav.nav--open` max-height 440px -> 520px.** Measured at 390x844: the
   open nav needs 422px. 440px still fit, but with 18px to spare — one more
   item and `overflow: hidden` would have eaten the Get a Quote CTA with no
   error anywhere.
6. **Removed the `#serviceGrid` min-height reservation** (1550px desktop /
   1900px mobile). It was a CLS hack for JS-injected cards; real content
   reserves its own space now, and a guessed placeholder would only leave a
   gap.

### Internal links, before -> after

| Page | Before | After |
|---|---|---|
| `septic.html` | 9 files / 9 links | **11 files / 21 links** |
| `excavation.html` | 8 / 8 | 9 / 9 |
| `land-clearing.html` | 8 / 8 | 9 / 9 |
| `demolition.html` | 8 / 8 | 9 / 9 |
| `building-pad.html` | 8 / 8 | 9 / 9 |

§5 documents that service-page rank tracks inbound internal link count almost
linearly on this site. This is that lever pulled, for free, with no new URLs.

### Verified before commit

Headless Chromium, local server, desktop 1400x900 and mobile 390x844:
nav reads `Septic | Services | Service Areas | About | Contact | Blog`, 438px
of a 1100px header, no wrap, no horizontal overflow; 5 cards render with 5/5
images loaded; mobile nav opens to 422px against a 520px cap with **0px
clipped** and the CTA fully visible; **no console errors on either viewport**.
All 11 pages pass HTML nesting and JSON-LD validation.

### Still open, and still the actual priority

- **Google Business Profile.** Unchanged, still `""`. Position 1 organic on
  three "near me" septic terms producing one click is the cleanest possible
  proof that this is the ceiling. Everything else is downstream of it.
- **Phase 1, only after GBP:** two leaves, not five — `septic-pumping.html`
  (he is #1 for two pumping queries with no dedicated page) and
  `septic-repair.html`. Installation **stays on `septic.html`**; that is where
  its 15 blog links and position-16 authority live. Skip the overview hub
  (`septic.html` already runs the four-way triage, added 2026-09-13) and skip
  emergency (no query demand; the 24/7 band, the footer line and the sticky
  mobile Call bar already cover it).
- **Before any new page ships:** there is **no `BreadcrumbList` schema
  anywhere on the site** and **no `<lastmod>` in `sitemap.xml`**. A hub/leaf
  architecture without breadcrumbs is invisible as a hierarchy, and the
  2026-09-18 agency-brain entry is what a stale sitemap costs. Request
  Indexing is manual and Kaleb-only.
- **Judge Phase 1 at six weeks, not one.** Bar set in advance: both leaves
  reach position <30 and >=1 click by 2026-11-15. If they behave like
  `building-pad.html`, stop adding septic pages and spend the effort on GBP
  and reviews.
