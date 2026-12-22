# Parksville Handyman — Blog Content Plan (Phase 1)

Prepared 2026-12-22. Status: **approved 2026-12-22.**

**Decisions recorded:**
- Picks 1, 2 and 3 approved. Pick 4 (permit article) swapped for **Pick 10: fascia and soffit rot** (score 19).
- Property checks: not offered. Pick 2 keeps the scope guard and sends repairs to the owner.
- Domain: owner is updating nameservers.
- Existing copy cleanup applied on branch `content/frozen-pipes-and-copy-cleanup`.
- Phase 2: Pick 1 (frozen pipes) written on the branch, awaiting review. Phase 3 (Picks 2, 3, 10) waits for that review.
- Still open: the real business phone number (the site still shows the 555 placeholder), and the email mailbox.

---

## Step 0: Site check

### 0.1 Is parksvillehandyman.ca serving this project?

**No.** The live domain is serving someone else's parked page.

| URL (live, checked 2026-12-22) | Result |
|---|---|
| `https://parksvillehandyman.ca/` | 200, HTML that redirects with JS to `/lander` |
| `https://www.parksvillehandyman.ca/` | Same redirect to `/lander` |
| `https://parksvillehandyman.ca/blog/handyman-vs-contractor` | Same redirect to `/lander` (no article is live) |
| `https://parksvillehandyman.ca/robots.txt` | Different file: `LLM-Policy: /llms.txt`, `Sitemap: /sitemap.xml` |
| `https://parksvillehandyman.ca/sitemap.xml` | Lists one URL: `/lander` |

Google cannot index this project while the domain points at the parked page. Nothing in this repo can fix that. The owner has to change the DNS and Pages settings.

**Steps to connect (owner, in order):**
1. Cloudflare dashboard → Workers & Pages → the `parksville-handyman-website` Pages project → confirm the latest build of `master` succeeded and note the `*.pages.dev` URL.
2. Same project → Custom domains → Add `parksvillehandyman.ca`, then add `www.parksvillehandyman.ca`.
3. DNS: the domain is currently parked, so find where its nameservers point (GoDaddy → My Products → Domain → Nameservers).
   - If nameservers are still GoDaddy's, GoDaddy cannot CNAME an apex domain. You have two options: (a) move nameservers to the two Cloudflare nameservers shown in the zone, which matches the CLAUDE.md note "GoDaddy DNS → Cloudflare"; or (b) keep GoDaddy DNS and only point `www` at the pages.dev host, which leaves the apex without a working record. **Decision needed (see §6).**
4. Remove any GoDaddy parking or forwarding on the apex, so `/lander` stops being served.
5. Re-run the curl checks in this section and confirm `/` returns this site's HTML, not the redirect.

### 0.2 Site inventory (real URLs, from source, not verified live)

Pages in `src/pages` (23 built pages):
- Home `/`
- Services: `/deck-repair`, `/drywall-repair`, `/fence-repair`, `/gutter-repair`, `/bathroom-fixtures`, `/door-window-repair`, `/furniture-assembly`, `/pressure-washing`, `/small-renovations`
- Areas: `/parksville`, `/qualicum-beach`
- Resources: `/handyman-pricing-bc` (pricing guide), `/faq`, `/about`, `/contact`, `/privacy`, `/terms`
- Blog posts (5): `/blog/handyman-vs-contractor`, `/blog/coastal-deck-damage`, `/blog/seniors-home-safety`, `/blog/winter-storm-prep`, `/blog/handyman-licensing-bc`
- No `/blog` index page exists, and the blog is not in the nav.

### 0.3 Indexing blockers and technical checks (repo)

| Check | Result |
|---|---|
| `noindex` in source or `_headers` | None found |
| Canonical tags | Set in `BaseLayout.astro` via `canonicalUrl`; not re-verified in built output this session |
| `robots.txt` (repo) | Allows all, points to `/sitemap.xml`, disallows `/api/` — OK |
| `sitemap.xml` (repo) | Lists 23 URLs, all `lastmod` values in 2024 — **dates are wrong** |
| `{{BUSINESS_NAME}}`, `{{PHONE}}`, `{{EMAIL}}`, `{{YEAR}}` | **Not present.** `src/config.ts` holds real-looking strings (see 0.5), not `{{}}` tokens. CLAUDE.md says the opposite — it is out of date. |
| TODO/placeholder strings in source | `G-XXXXXXXXXX` GA4 placeholder (`config.ts:20`), `📷 TODO: Real photo` divs (`ServiceLayout.astro:73`), HTML comment `TODO: dynamic` (`BlogLayout.astro:82`) |
| Form endpoint | `functions/api/quote.ts` exists; not tested against a live deployment |

### 0.4 Publish dates

- All five blog posts are dated **2024-01-10 to 2024-01-18**. Today is 2026-12-22. These are backdated and must not be kept.
- Pricing guide `datePublished` is `2024-01-15`.
- Privacy and Terms say "Last updated: January 2025".
- Sitemap `lastmod` values are all 2024.
- Consequence: any article that keeps a 2024 date will be treated as stale or misleading. Fix when the first new post is approved.

### 0.5 Facts on the live copy that are unsupported or wrong

Full grep output is saved at the tool-results path; the list below covers the high-risk items.

**Invented business facts (CLAUDE.md says never invent these):**
- `config.ts:10` `yearEstablished: 2024` → renders as "Serving Parksville since 2024" (`index.astro:114`), footer (`BaseLayout.astro:202, 231`), About (`about.astro:25`), blog author box (`BlogLayout.astro:75`).
- `index.astro:106` "Happy customers across the Island" beside an unstated count of "100+" (from the earlier build).
- `about.astro:35` "Every handyman on our team has years of Island experience. We've repaired hundreds of decks…" — crew and job history.
- `about.astro:48, 70–71` "We're insured", "30-day warranty on workmanship".
- `about.astro:69` "Same-day or next-day service for urgent jobs".
- `faq.astro:19, 23` "We carry full liability insurance", "We guarantee… 30 days".
- `contact.astro:66` business hours Mon–Fri 7am–5pm (and "Sat 9–4, Sun by appointment" in the same block).
- `contact.astro:50, 129, 143` "we respond within 24 hours"; `contact.astro:155` "Same-day or next-day service".
- `contact.astro:163–166` "Insured & Experienced", "30-Day Warranty on All Work".
- `parksville.astro:89–93` "from Morison Creek to Craig Road… Denman Road", plus "Fairwinds… we're familiar with local property managers" — geography and relationship claims.
- `parksville.astro:85` "Many customers schedule annual inspections…" — customer behaviour claim.
- `furniture-assembly.astro:68` "We've assembled hundreds of pieces".
- `pressure-washing.astro:74` "have insurance".
- `qualicum-beach.astro:105` "Same-week service is standard".
- `ServiceLayout.astro:124` "Insured & Experienced · Same-Week Service Available".
- `handyman-pricing-bc.astro:50, 137` "A handyman with 20 years of deck work…", "good insurance".

**Factual errors (these are wrong or unsupported; fix before go-live):**
1. **Licensing article names the wrong regulator.** `handyman-licensing-bc.astro:60–61` says electrical licensing is with "Association of Professional Engineers and Geoscientists BC (PEG)" and plumbing with "Plumbing Inspectors Association of BC." Technical Safety BC regulates electrical and gas work. Its homeowner-permit pages say plumbing is not in its scope (plumbing permits come through the municipality). Also cited without support: BCCA membership, "WorkSafeBC coverage" requirements.
2. **Rainfall "1,400+ mm" appears in at least four places** (`deck-repair.astro:20`, `coastal-deck-damage.astro:22`, `parksville.astro:61`, `qualicum-beach.astro:61`). One third-party climate site gives **768 mm** annual for Parksville. The official Environment and Climate Change Canada normals page did not return a station. Treat 1,400 as unverified and probably wrong until the official normal is checked.
3. **Deck and guard rules** stated as code: "200-pound horizontal load" and "4-inch sphere spacing" (`deck-repair.astro`), "1:100 slope" (`coastal-deck-damage.astro:54`), "below 12 inches frost line" (`deck-repair.astro`). Not checked against BC Building Code; attach sources or remove.
4. **Mould thresholds** not stated on the site, but the research turned up Manitoba tiers (1 m² / 3 m²) that are *not* BC rules. WorkSafeBC's page gives no numeric threshold. Do not quote Manitoba numbers as BC rules.
5. **Privacy policy vs. CLAUDE.md:** privacy says quote data is kept **2 years**; CLAUDE.md says the KV backup has a **90-day TTL**. Turnstile is not named in the privacy policy. "Regular security audits" is not something we can state.
6. **Phone number is 555.** `config.ts:5` is `(250) 555-0147`. 555-01xx numbers are reserved fictional numbers and will not ring anywhere. Every "Call" button on the site uses it. This must be replaced before launch. Same for `info@parksvillehandyman.ca` — confirm the mailbox exists.
7. **Price tables and "2026 Guide"** on the pricing page have no sources and no date basis. Labelled estimates is the minimum.
8. **Licence spelling:** the copy uses "license" (US). The brief asks for Canadian spelling, so "licence" (noun) and "licensed" as in the brief.

### 0.6 Copy audit status

A reader agent started a full line-by-line audit of `src/pages` and `src/layouts`. It is **blocked on a permission prompt** (agent id `a3fdc49813f0cfb38`). I have not answered that prompt. The grep audit above covers the same claim types, so I am not waiting on it. If you want the full agent report, approve its prompt in the app; otherwise I will stop it when we start Phase 2.

### 0.7 Things CLAUDE.md gets wrong (flag only, not edited)

- It says config holds `{{BUSINESS_NAME}}` / `{{PHONE}}` / `{{EMAIL}}` placeholders. It does not. It holds real-looking values, including the 555 phone number.
- It says the homepage uses `site:` from `astro.config.mjs`. The `site` value is correct, but several pages hardcode `https://parksvillehandyman.ca` in schema and sitemap.
- It says "23 pages" and "KV 90-day TTL" — the 90 days needs confirming in `quote.ts`.

---

## Step 1: Research and topic plan

### 1.1 Method and limits (read this first)

- **Search demand:** I did **not** have Google Search Console, Google Trends, or a keyword tool. Google autocomplete and People Also Ask were not accessible. **All search volume is "volume not verified."** Demand scores are my estimates from SERP presence and reader fit, labelled as such.
- **Competitors:** I reviewed the SERP snippets for each candidate. I did **not** read the full top 5 pages for every candidate. That is a gap, and I flag it per topic below.
- **Official sources:** I read primary pages where a fetch worked. Where a fetch failed (Fence Act URL returned 404, climate normals returned a navigation shell, Parksville Building Bylaw 1387 is a PDF I could not render), I say so and do not state the rule.
- **Dates:** source dates are given where the page showed one.

### 1.2 Source list (date read, status)

| Source | Date shown | Used for | Status |
|---|---|---|---|
| [BC Gov — Paying for repair and maintenance in stratas](https://www2.gov.bc.ca/gov/content/housing-tenancy/strata-housing/operating-a-strata/repairs-and-maintenance/paying-for-repair-and-maintenance) | not read in full | strata costs | search snippet only |
| [BC Gov — Division of repair duties in a strata](https://www2.gov.bc.ca/gov/content/housing-tenancy/strata-housing/operating-a-strata/repairs-and-maintenance/division-of-repair-duties) | April 22, 2024 | strata common property vs owner duties | read (fetch agent) |
| [BC Technical Safety BC — Homeowner permits](https://www.technicalsafetybc.ca/apply-for/permits/homeowner-permits) | © 2026 | electrical and gas homeowner permits; plumbing not in TSBC scope | read (overview only; sub-pages not read) |
| [BC Gov blog — Simple ways to prevent your pipes from freezing](https://blog.gov.bc.ca/emergencymanagement/prevent-your-pipes-from-freezing/) | not shown | frozen pipe prevention | search snippet only |
| [Health Canada — Addressing moisture and mould in your home](https://www.canada.ca/en/health-canada/services/publications/healthy-living/addressing-moisture-mould-your-home.html) | January 2023 | exhaust fan run time (30 min after shower), humidity 30–50% | read (fetch agent) |
| [WorkSafeBC — Mould](https://www.worksafebc.com/en/health-safety/hazards-exposures/mould) | footer 2024-10-29 | "a trained abatement team is usually needed"; no numeric threshold | read (fetch agent) |
| [BC Laws — Residential Tenancy Act](https://www.bclaws.gov.bc.ca/civix/document/id/complete/statreg/02078_01) | current to Dec 15, 2026 | s.32 repair duty — **text not fully read; verify before use** | partial |
| [BC Laws — Fence Act RSBC 1996 c.129](https://www.bclaws.gov.bc.ca/civix/document/id/complete/statreg/96129_01) | — | — | **404; not read** |
| [City of Parksville — Building permits](https://www.parksville.ca/cms.asp?wpID=42) | undated | confirms Building Bylaw No. 1387 exists; no deck or fence trigger on the page | read (fetch agent) |
| [Town of Qualicum Beach — Building permits](https://qualicumbeach.com/building-permits) | © 2026 | no deck/fence rules on page | read (fetch agent) |
| [RDN — Applying for a building permit](https://www.rdn.ca/applying-for-a-building-permit) (redirected from rdn.bc.ca) | © 2026 | permits required in all RDN electoral areas | read (fetch agent) |
| [RDN — Deck Permit Application Checklist (PDF)](https://www.rdn.ca/sites/default/files/inline-files/Deck%20Permit%20Application%20Checklist.pdf) | not determined | triggers unknown | **not readable here** |
| Environment and Climate Change Canada — Climate normals | page modified 2026-11-30 | Parksville annual precipitation | **station not found; not verified** |
| Plant Maps — Parksville climate data (third party) | — | 768 mm annual (conflicts with site's 1,400+) | third party only |
| [CivilResolutionBC / ClickLaw](https://wiki.clicklaw.bc.ca/index.php/Common_Property_and_Common_Assets_(22:V)) | — | strata background | search snippet |
| [BC Hydro — Winter vacation checklist](https://www.bchydro.com/news/conservation/2026/winter-vacation-checklist.html) | 2026 (from URL) | absentee-owner heat and snow tips | search snippet |

**Accessible sources I could not use:** ECCC normals (station search), Fence Act (BC), Parksville Building Bylaw No. 1387 (PDF), RDN deck checklist (PDF, not text-extractable here), full RTA s.32 text, WorkSafeBC threshold (not on page).

### 1.3 Competition check (what I looked at)

- **"handyman Parksville BC":** page 1 is directories and listings (HomeStars, Meet A Handyman, BBB, Kijiji, Bark, Houzz). Parksville-specific handyman content is thin. Local articles can compete.
- **Frozen pipes:** top results are US and UK council pages and a BC government blog post. No Island-specific article seen. Our angle: Island housing and cold snaps, crawl spaces, outdoor taps, and what a handyman can and cannot do.
- **Strata repair responsibility:** the top results are BC government pages and law-clinic wikis. They are dry and accurate. Our angle: a sequence for the owner, not a legal essay.
- **Permit thresholds, Parksville and Qualicum:** no local result answers the question. Municipal pages are generic. Nanaimo and other BC cities dominate. This is a real gap, but we cannot fill it without the bylaw text.
- **Vacation-home winter checklists:** national real estate and insurance blogs (REMAX, Redfin, Sotheby's, Square One, Cottage Life). None is Island-specific. Gap confirmed at snippet level.

---

### 1.4 Twelve candidates, scored

Scale 1–5. Local relevance (LR) below 4 is dropped by rule. Scores: LR, Hire (likelihood a reader hires a handyman), Demand (estimate, not verified), Rank (realistic chance for a new local site), Facts (quality of available sources), Season (fit for Jan–Mar 2027).

| # | Candidate | LR | Hire | Demand | Rank | Facts | Season | Total | Result |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Frozen pipes before a cold snap (Island homes) | 4 | 3 | 3 | 4 | 4 | 5 | 23 | **Pick** |
| 2 | Owning a second home here and living elsewhere: winter checklist | 4 | 3 | 3 | 3 | 4 | 4 | 21 | **Pick** |
| 3 | Strata repairs: who pays — common property vs your unit (BC) | 4 | 4 | 3 | 3 | 4 | 3 | 21 | **Pick** |
| 4 | Do you need a permit for a deck or fence in Parksville / Qualicum Beach? | 5 | 4 | 3 | 4 | 2 | 3 | 21 | **Pick, conditional** (facts blocked) |
| 5 | Bathroom exhaust fans and mould in damp Island homes | 3 | 3 | 3 | 3 | 5 | 4 | 21 | Drop: LR 3 |
| 6 | Shared fence costs under the BC Fence Act | 3 | 3 | 3 | 3 | 2 | 3 | 17 | Drop: LR 3; Act text not retrieved |
| 7 | How to compare handyman quotes (hourly vs fixed price) | 3 | 4 | 4 | 3 | 3 | 3 | 20 | Drop: LR 3 (generic across cities) |
| 8 | Landlord and tenant repair duties in BC rentals | 3 | 3 | 3 | 2 | 3 | 3 | 17 | Drop: LR 3; legal scope beyond handyman work |
| 9 | Manufactured and park-home maintenance | 4 | 2 | 2 | 3 | 2 | 2 | 15 | Drop: weak demand and facts |
| 10 | Fascia and soffit rot: spotting it early | 4 | 4 | 3 | 2 | 3 | 3 | 19 | Drop: overlaps gutter page and coastal article |
| 11 | Grab bars and stair railings for aging in place | 3 | 3 | 3 | 3 | 3 | 2 | 17 | Drop: LR 3; overlaps seniors article |
| 12 | Gutter guards and fir needles: do they work here? | 4 | 2 | 2 | 2 | 3 | 4 | 17 | Drop: overlaps gutter page; low demand |

**Excluded before scoring:** "What does a handyman cost in Parksville?" — it duplicates `/handyman-pricing-bc`, which already targets "handyman cost parksville."

**Duplicate check against existing articles:** none of the 12 repeats the five existing posts (handyman vs contractor, coastal deck damage, seniors safety, winter storm prep, licensing). Pick 1 sits next to winter-storm-prep but covers plumbing, which that post does not.

### 1.5 Recommended four

**Pick 1 — Frozen pipes (weather, seasonal)**
- **Working title:** Frozen Pipes on Vancouver Island: What to Do Before the Cold Snap
- **Primary keyword:** frozen pipes vancouver island (volume not verified)
- **Secondary (5):** prevent pipes freezing BC · pipe froze what to do · where is my main water shut-off · insulate pipes in crawl space · outdoor tap freeze protection
- **Search intent:** informational, with urgency during a cold snap
- **Gap:** BC government and US/UK council pages give generic steps. We add Island housing (crawl spaces, older cottages, outdoor taps), a safe-thaw warning, and a clear line on what a plumber must do
- **Service page supported:** `/bathroom-fixtures` (plumbing fixture work) and `/small-renovations` (pipe insulation)
  - Decision: insulating exposed pipes is handyman-level, so the article can say so. Confirm that pipe insulation falls under "small renovations & odd jobs."
- **Planned internal links:** `/contact` (quote), `/bathroom-fixtures`, `/small-renovations`, `/blog/winter-storm-prep` (existing, descriptive anchor), `/parksville`, `/qualicum-beach`
- **Best publish month:** January 2027, once the domain is live. Cold snaps are the trigger
- **Sources:** BC Gov blog (freezing pipes), a TSBC page on who does plumbing work (for the referral line), and any Environment Canada cold-snap source we can read
- **Safety:** no open flame or torch on pipes; call a licensed plumber if a pipe has burst or the thaw is not clear
- **Risk:** sources so far are generic. I need one BC source that names Island conditions before publishing

**Pick 2 — Second home, owner lives elsewhere (housing / reader)**
- **Working title:** Owning a Second Home Here and Living Somewhere Else: A Winter Checklist
- **Primary keyword:** vacation home maintenance parksville (volume not verified)
- **Secondary (5):** second home winter checklist BC · empty house pipes freeze · house sitter or property manager Island · vacation home insurance vacancy · winter storm damage while away
- **Search intent:** informational and hiring. The reader wants a check done, and may hire someone
- **Gap:** national real estate and insurance blogs. No Island-specific version seen
- **Scope guard:** we do not offer property checks or monitoring. The article must not present them as a service. It can say "if you want someone to check the house, a property manager or caretaker does that; call us for any repairs found." Decision: is property checking something the owner wants to offer? If yes, it needs a service page first
- **Service pages supported:** `/gutter-repair`, `/drywall-repair` (water damage), `/door-window-repair`
- **Planned internal links:** `/contact`, `/gutter-repair`, `/drywall-repair`, `/door-window-repair`, `/faq`, `/blog/winter-storm-prep`
- **Best publish month:** January 2027 (winter absence and holiday travel)
- **Sources:** BC Hydro winter vacation checklist (2026); Health Canada moisture guidance (January 2023) for humidity in closed homes
- **Risk:** the local angle is thin in the sources I could reach

**Pick 3 — Strata repairs: who pays (cost / hiring decision)**
- **Working title:** Who Pays for That Repair? Strata Common Property vs Your Unit in BC
- **Primary keyword:** strata repair responsibility bc (volume not verified)
- **Secondary (5):** strata common property repair BC · limited common property deck strata · who pays strata repairs · strata bylaws repairs · leak from common property into unit
- **Search intent:** decision. The owner needs to know whether to call a handyman or the strata council
- **Gap:** government pages are accurate but dry. We give a sequence: read the bylaws, sort the item into common property, limited common property, or your unit, then who to ask. A handyman does unit-side work and common-property work only with council authorisation
- **Scope guard:** we do not offer strata management or dispute help. The article points to the Civil Resolution Tribunal and a strata lawyer for disputes
- **Service pages supported:** `/deck-repair` (limited common property decks), `/drywall-repair` (water damage from common property)
- **Planned internal links:** `/deck-repair`, `/drywall-repair`, `/contact`, `/faq`, `/blog/handyman-vs-contractor` (existing)
- **Best publish month:** February 2027. No seasonal basis verified; it can move
- **Sources:** BC Gov "Division of repair duties in a strata" (April 22, 2024); BC Gov "Paying for repair and maintenance in stratas" (snippet); ClickLaw "Common Property and Common Assets" (snippet)
- **Risk:** CRT decisions and the CCI commentary were in the search results but not read. Do not cite them until read. The Strata Property Act text itself was not fetched

**Pick 4 — Deck and fence permits in Parksville and Qualicum Beach (local authority) — CONDITIONAL**
- **Working title:** Do You Need a Permit for a Deck or Fence in Parksville or Qualicum Beach?
- **Primary keyword:** deck permit parksville (volume not verified)
- **Secondary (5):** building permit deck Qualicum Beach · fence permit Parksville · RDN deck permit Oceanside · deck height permit BC · zoning setback deck Parksville
- **Search intent:** decision and local authority
- **Gap:** no local page answers this. Municipal pages are generic
- **Blocker:** Parksville's rule sits in Building Bylaw No. 1387 (PDF, not readable here). Qualicum Beach's page has no rule and links to no bylaw. The RDN deck checklist is a PDF I could not read. **I will not state any threshold from memory or from other cities.**
- **Verified local nuance:** Oceanside is in the Regional District of Nanaimo. The RDN building bylaw covers its electoral areas, so Oceanside is not governed by Parksville's bylaw. That is worth a paragraph
- **Decision to publish:** the article stays **draft** until either (a) we read Bylaw 1387 and the RDN checklist, or (b) Parksville and Qualicum staff confirm the thresholds in writing. Option (b) takes time
- **Service pages supported:** `/deck-repair`, `/fence-repair`
- **Planned internal links:** `/deck-repair`, `/fence-repair`, `/contact`, `/faq`, `/blog/coastal-deck-damage` (existing)
- **Best publish month:** March 2027 (spring build season; no verified basis)
- **Backup if blocked:** Pick 10 (fascia and soffit rot, score 19)

### 1.6 Strongest rejected topic

**"What does a handyman cost in Parksville?"** Highest expected demand of anything on the list, and it is the closest match for the money keywords. Rejected because `/handyman-pricing-bc` already targets "handyman cost parksville," and our pricing numbers are unsourced. The right move is to fix the pricing page with sources, not publish a second cost article. Revisit after the pricing numbers are sourced.

---

## 2. Internal link map

Only URLs confirmed in Step 0 (from source) are used. None are verified live until the domain works.

- Quote or contact: `/contact` (no `#quote-form` anchor is linked from posts yet)
- Money pages: `/deck-repair`, `/drywall-repair`, `/fence-repair`, `/gutter-repair`, `/bathroom-fixtures`, `/door-window-repair`, `/small-renovations`
- Area pages: `/parksville`, `/qualicum-beach`
- Pricing: `/handyman-pricing-bc` (link whenever cost comes up)
- Existing posts: the five in §0.2

**Suggested links back (not added; need your approval):**
- `/deck-repair` → link to the permit article (Pick 4) once published, with the sentence: "Not sure if your deck needs a permit? We explain the local rules in [our deck permit guide](/deck-permit-parksville)."
- `/gutter-repair` → link to the second-home article (Pick 2): "Owning a place here and living away? [Here is the winter checklist](/…)."
- `/bathroom-fixtures` → link to the frozen-pipes article (Pick 1): "Frozen pipes and what to do before a cold snap: [read this first](/…)."

---

## 3. Visuals (planned, not created)

For each article: one hero (licensed stock with credit, or a search term if none is licensed), one original checklist or diagram sized for mobile, a list of real local photos to take, and file names with alt text. **No fake before-and-after photos. No stock images presented as our work.** Not started; this is Phase 2 work after approval.

---

## 4. Decisions needed before Phase 2

1. Approve the four picks, or swap in Pick 10.
2. **Domain:** choose option (a) move nameservers to Cloudflare, or (b) keep GoDaddy DNS for the apex. (a) is the path that makes the apex work with Pages.
3. **Permit article (Pick 4):** is it worth waiting for the bylaw text or a written staff answer? If not, I replace it with Pick 10.
4. **Property-check scope (Pick 2):** do you want to offer property checks? If not, the article keeps the scope guard.
5. **Existing site copy:** approve a cleanup pass to remove the invented business facts in §0.5 (years, hours, insurance, warranty, crew, job counts), the wrong licensing regulator, the 1,400 mm figure, the 555 phone number, and the 2024 dates. I will not make these changes until you approve, per your instruction.

---

## 5. What I did not do

- Did not edit any file except this one.
- Did not publish, merge, deploy, or touch DNS or domain settings.
- Did not commit.
- Did not verify search volume or keyword difficulty; none is reported.
- Did not read the full top 5 SERP results for each candidate.
- Did not confirm the Fence Act, RTA s.32 full text, Parksville Bylaw 1387, RDN deck checklist, or the ECCC normal.

---

## 6. Phase 2 readiness

Phase 2 writes one post (Pick 1 by default) on a branch. It cannot start until §4 is answered, and the domain issue in §0.1 does not block writing, only publishing.
