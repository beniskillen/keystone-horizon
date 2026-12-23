# Keystone Horizon Collective · Top advertiser audit

**Skill authority:** `growth-labs-strategy-report` / Notion playbook [Growth Labs | Strategy report playbook (reusable)](https://app.notion.com/p/43694a6ff38f8190a224feb0b3ce7355)  
**Worked-example depth:** Tutorletics Austral (competitor pack + Meta Ad Library evidence, gaps labelled)  
**Client:** PT Keystone Horizon Collective  
**Prepared by:** Growth Labs · 23 December 2026 (Australia/Sydney)  
**Status:** Draft living audit. No spend, impressions, or ROAS invented.  
**Parent audit:** [`khc-audit-report.md`](./khc-audit-report.md) · live page [`/audit/`](https://beniskillen.github.io/keystone-horizon/audit/)  
**Evidence:** Meta Ad Library raw JSON under `media/khc-research/` (`meta-ad-library-raw-AU-main.json`, `meta-ad-library-raw-AU-extra.json`, `meta-ad-library-raw-ID-main.json`), Meta summaries in the audit and `internal/research-evidence/meta-ad-library-bali-property-evidence.md`, creative catalogue `khc-creative-catalogue.json`, Keyword Planner CSV `assets/keywords/khc-keyword-map.csv`, and the 23 Dec 2026 Google sponsored-result capture in `media/khc-research/google-ads-2026-12-23/`.

This file answers one job: who is already buying attention in the Bali property category, what they sell, where the ad sends people, and which captured creative ran longest. It does not authorise paid spend.

---

## Cover · Goal on the page

KHC wants a measurable investor-acquisition engine. Warm outreach first. One mechanic second. Paid last, and only after compliance is cleared.

Competitors already occupy Meta with yield claims, free guides, and corridor listings. Before any paid test, KHC needs a honest read of who shows up, and what the captured files can and cannot rank.

**North Star on file:** ≥ AUD $30,000 qualifying funds by 28 May 2027. Qualifying-receipt definition is still open.

**Decision this audit supports:** keep paid Meta and Google off until warm CAC exists. Use the Meta set below as the creative and offer landscape, not as a bid list.

---

## Ranking rule (read this first)

Performance rank is **not in the data**. Meta Ad Library hides spend and impressions for these commercial ads. The 18 Dec audit already recorded that. This audit does not invent a substitute score.

### Meta rule used

1. Pool every loaded card from the three raw JSON files captured 17 Dec 2026 (AU main, AU extra, ID main). That is 480 cards and 353 unique Library IDs.
2. Drop off-category collisions. Searches named Kiss Bali, Kiss Homestay, Kiss villa Bali, Kiss Homestay Bali, and kisshomestay returned restaurants, short-drama apps, skincare, and similar noise. Those advertisers are out.
3. Drop advertisers whose captured copy is not a Bali or Lombok property, ownership, yield, or management offer. Example: Mindseat Bali sells desk delivery to villas. That is not a property advertiser.
4. Rank remaining advertisers by **unique Library IDs**. Tie-break: captured card count, then name.
5. Call this **capture density**, not performance. A high count means the advertiser appeared often in the loaded sample. It does not mean they spent more.

Loaded sample limit, already labelled in the 17 Dec capture notes: about 20 to 29 cards per search, after a few scrolls. Meta result headers (for example bali property ~470 AU) are category counts, not advertiser ranks.

### Google rule used

Capture ran on 23 Dec 2026, about 12:35 to 12:50 AEST. Each of the 24 queries in `khc-keyword-map.csv` was searched on `google.com.au` with `hl=en` and `gl=au`. Only units Google labelled Sponsored, Sponsored Result, or Sponsored Results were kept. Organic listings, Maps places, and AI Overview names were not counted.

The capture machine used a US server IP. Some result pages said Australia, and some said the location could not be determined. Ads rotated between loads. A query with no sponsored unit on these loads is not proof that nobody advertises on it.

Google Ads Transparency Center was opened for region AU and for the captured domains. The browser hit a robot check, and a plain fetch did not return an advertiser ad list. Transparency did not name any advertiser in this run.

Ranking, after the capture:

1. Drop sponsored advertisers whose copy is not a Bali property sale, investment, leasehold, management, or ownership offer. Holiday-stay ads and general investment ads are listed as observed and excluded.
2. Rank the remaining advertisers by the number of distinct keyword-map queries on which they appeared.
3. Tie-break by advertiser name, A to Z.
4. Call this **sponsored appearance count**, not spend, impressions, or performance.

**Creative rule for Google:** performance is not public. The creative recorded is a sponsored headline and description observed in this capture. It is not a winning ad.

**Result:** four Bali property advertisers were named. Slots 5 to 10 stay Gap.

### “Top performing creative” rule used

Performance is not public. For each Meta advertiser, the creative shown is the **longest-running observed** card: earliest `Started running on` date among that advertiser’s unique captured Library IDs. If start dates are missing, the first captured card is used and the gap is labelled. This is a start-date proxy, not a winner.

Landing page: taken from a domain or URL printed on the captured card. If the card only shows a Meta or WhatsApp CTA, the landing page is labelled Gap.

---

## Money board · what this layer can measure

| Metric | Value | Label |
| --- | --- | --- |
| Meta spend by advertiser | Not public | Gap |
| Meta impressions by advertiser | Not public | Gap |
| Google Ads spend or impression share | Not captured | Gap |
| Unique Meta Library IDs in sample | 353 | Measured from raw JSON |
| Loaded Meta cards | 480 | Measured from raw JSON |
| Kiss / KHC Meta ads AU+ID | 0 | Measured 17 Dec |
| Keyword Planner volumes | See CSV | Measured demand, not advertisers |

CPL, CAC, and ROAS stay unknown. Zero measured KHC media. Do not treat competitor capture density as their CAC.

---

## Google · top 10 advertisers

Capture: 23 Dec 2026, google.com.au, keyword-map queries, sponsored units only. Rank is sponsored appearance count. Spend and impressions were not captured.

| Rank | Advertiser | Queries seen | Offering, from the sponsored copy | Landing page | Observed sponsored creative |
| --- | --- | --- | --- | --- | --- |
| 1 | Bali Exception | 8 | Bali villa and house listings, leasehold and freehold. Copy cites 1,000+ listings, 830+ leasehold villas from about USD 60,000, and Canggu listings from about USD 140,000. Those figures are the advertiser’s claims. | `baliexception.com` opened. Display path `/real-estate` opened. Display paths `/luxury-villas/for-sale` and `/villa-for-sale/under-200` returned 404. | Headline seen on more than one query: “Bali Properties for sale \| Bali Villas from $100K”. Other headlines rotated, including “Bali Villas for Sale from $60,000” and “Leasehold Villas for Sale in Bali”. Not a performance winner. |
| 2 | villabalisale.com | 2 | “Bali Villas For Sale – Legal”. Copy claims largest listings, notary and legal team, and “$100M+ Sold”. Those figures are the advertiser’s claims. Google also labelled one local unit Restaurant, which conflicts with the villa copy. | `https://www.villabalisale.com/` opened. Page title names Kibarer Property. The ad itself showed villabalisale.com. | “Bali Villas for Sale” / “Bali Villas For Sale – Legal”. Not a performance winner. |
| 3 | Balimmo | 1 | Turnkey Bali villas from US$200,000: land, legal setup, construction, furniture. One headline said built in 12 to 14 months. Another said 90+ villas delivered. Claims, not measured delivery. | Display path `balimmo-construction.com/villa/bali` returned 404. Homepage redirected to `https://balimmo-construction.com/en` and opened. | “Invest in a Villa in Bali \| Built in 12 to 14 Months”. Seen on `invest in bali`. Not a performance winner. |
| 4 | Cabo Bali | 1 | Bali property management. Copy: full-service management, no long-term contracts, 13% commission, rental forecast for Uluwatu or Canggu. Claims from the ad. | Display path `cabobali.com/special-offer` returned 404. Homepage `https://www.cabobali.com/` opened and showed villa stays, not the management offer. | “Bali Property Management” / `cabobali.com/special-offer`. Seen on `bali property management`. Not a performance winner. |
| 5 | Gap | — | Gap. Capture named only four Bali property advertisers. | Gap | Gap |
| 6 | Gap | — | Gap | Gap | Gap |
| 7 | Gap | — | Gap | Gap | Gap |
| 8 | Gap | — | Gap | Gap | Gap |
| 9 | Gap | — | Gap | Gap | Gap |
| 10 | Gap | — | Gap | Gap | Gap |

Bali Exception queries: villa for sale bali; purchase villa in bali; leasehold bali; invest in bali; canggu villa for sale; bali villa investment; bali property investment; bali real estate investment.

villabalisale.com queries: villa for sale bali; purchase villa in bali.

### Observed and excluded

These sponsored units appeared on keyword-map searches. They were excluded because the copy is not a Bali property sale, investment, leasehold, management, or ownership offer.

| Advertiser | Query | What the ad offered |
| --- | --- | --- |
| Airbnb | rental properties in bali | Long-term stays |
| Vrbo | rental properties in bali | Vacation homes to rent |
| Expedia | rental properties in bali | Furnished monthly rentals and extended stays |
| Marriott Homes & Villas | rental properties in bali | Vacation rentals and bonus points |
| Range Finance, Inc. | invest in bali | Household investment plan |
| Nuveen | invest in bali | Global REIT, not a Bali property offer |

### Queries with no sponsored unit in this capture

tabanan bali; buying property in bali; buying house in bali; buying property in bali for foreigners; pt pma bali; foreign ownership indonesia; foreign ownership bali; tabanan land investment; bali leasehold investment; canggu villa investment; seminyak villa investment; freehold bali foreigners; yield bali villa; buy property bali australia.

`rental properties in bali` showed holiday-stay ads on some loads and none on the later three-load pass. Ads rotate.

Keyword Planner volumes remain demand, not advertiser rank. Highest AU volume on file: villa for sale bali, 2,900.

---

## Meta · top 10 advertisers

Capture dates: 17 Dec 2026. Countries: AU and ID as filtered in Ad Library. Kiss / KHC: no ads.

| Rank | Advertiser | Unique IDs | Cards | Offering (from captured copy) | Landing page | Longest-running observed creative |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Samara Lombok | 18 | 31 | Lombok holiday villa / resort investment. Captured hook: regional investment and equity story, then lifestyle use of an ocean-view villa. CTA Learn more. | `offer.samaralombok.com` paths printed on cards, including `/free-ebook-1/`, `/free-ebook-2/`, `/on-demand-training/` | Library ID `1844421909910138`, started 15 Oct 2026. Card shot: Gap (none attached on the raw card). Search grid exists: `assets/meta/meta-ad-library-lombok-villa-investment-1.png` |
| 2 | Mandala Eco-Resort | 12 | 30 | South Lombok villa ownership inside the resort. Captured offer: Villa Coralia / Villa Yara, managed rental, investment brief. CTA Download. PT PMA appears as a search match, not as a priced incorporation product in the earliest card. | Gap. No destination domain printed on captured cards. | Library ID `27192000767109198`, started 25 Jun 2026. Shot `assets/meta/meta-ad-library-pt-pma-3.png` |
| 3 | Balimmo | 12 | 17 | Turnkey Bali villas from US$200,000. Captured copy claims projected net yield of 13% a year. CTA Learn more / book a free call. Yield figure is the advertiser’s claim, not a measured return. | `go.balimmo-construction.com` and `go.balimmo.fr` printed on cards | Library ID `1774974556960383`, started 22 Sep 2026. Same start date also on `1068960692783051` with shot `assets/meta/meta-ad-library-bali-rental-yield-3.png` |
| 4 | Mirah Investment and Development | 9 | 16 | Residential collection: serviced apartments, beachfront, townhouses, private villas in Canggu, Nusa Dua, Uluwatu. Captured price start IDR 3,000,000,000 (USD 171,400). | Gap. Captured cards show FB.ME / See details only. | Library ID `1098006526443350`, started 1 Nov 2026. Card shot: Gap |
| 5 | Pertama Property | 8 | 13 | AU yield contrast and fractional / hotel-loft co-own from A$55,000. Later cards include Seminyak pool villa from AUD $272K with a 5-year payment plan (ILLAYA). CTA Learn More. Yield figures are the advertiser’s claims. | `pertamaproperty.com` printed on some cards | Library ID `789576970826767`, started 3 Feb 2026. Shot `assets/meta/meta-ad-library-bali-property-2.png`. This is the longest start date in the top 10. |
| 6 | Bali Real Estate | 8 | 10 | Ubud Maison Verde villas from $140,000 with private pool. Later cards: OceaniQ final phase. CTA See Details. | Gap. No destination domain printed on captured cards. | Library ID `1192696943320691`, started 17 Nov 2026. Shot `assets/meta/meta-ad-library-bali-villa-developer-3.png` |
| 7 | ELLE Resort & Beach Club | 8 | 10 | Foreign-ownership education (leasehold vs Australian freehold) plus Seminyak resort / investment offers. CTAs Get Offer and Sign Up. Evidence notes also record a free 30-minute presentation. | Gap. No destination domain printed on captured cards. | Library ID `2572322059908587`, started 21 Oct 2026. Shot `assets/meta/meta-ad-library-foreign-ownership-bali-3.png` |
| 8 | AmaraEstate | 7 | 10 | Celest Villas between Canggu and Kerobokan. Construction-progress and Australian-quality build story. CTA Learn more. | `amaraestate.com` and `invest.amaraestate.com` printed on cards | Library ID `1681363173655577`, started 25 Oct 2026. Card shot: Gap |
| 9 | WW Real Estate | 6 | 13 | Pool villas / apartments with claimed rental returns up to 14% a year. Some captured cards are in German. CTA See Details. | Gap. No destination domain printed on captured cards. | Library ID `3414472065407057`, started 2 Nov 2026. Card shot: Gap |
| 10 | Nature Investment Group | 4 | 9 | Desa Harmonis Cliff, Uluwatu boutique hotel unit. Offer: own the unit, operator runs the hotel. Domain printed: NATUREINV.COM | `natureinv.com` printed on cards | Library ID `1111576585256937`, started 30 Nov 2026. Card shot: Gap |

Tie note for rank 10: Nature Investment Group and Konekt Lombok both have 4 unique IDs. Nature has 9 captured cards, Konekt has 4, so Nature takes the tenth slot. Konekt is the next advertiser, not a hidden eleventh “top 10” row.

---

## Meta dossiers

Each dossier uses captured copy only. Claims inside ads stay labelled as claims.

### 1 · Samara Lombok

**Offering:** Lombok villa / resort investment aimed at buyers who want use plus a capital story. Cards also surface in Bali property management and bali rental yield searches.

**Landing page:** `https://offer.samaralombok.com/free-ebook-1/`, `https://offer.samaralombok.com/free-ebook-2/`, `https://offer.samaralombok.com/on-demand-training/`.

**Longest-running observed creative:** ID `1844421909910138`, 15 Oct 2026. Hook captured: “When $3.2B is being invested into one region, I start paying attention…” Same start date on two further IDs with the same hook.

**Gap:** no individual card screenshot in the raw JSON. No spend. No impressions.

### 2 · Mandala Eco-Resort

**Offering:** own a villa inside Mandala Eco-Resort, South Lombok. Captured lines include Villa Coralia at AUD 272,000, fully managed, request the investment brief.

**Landing page:** Gap.

**Longest-running observed creative:** ID `27192000767109198`, 25 Jun 2026. Shot `meta-ad-library-pt-pma-3.png`.

**Gap:** destination URL. Spend. Impressions.

### 3 · Balimmo

**Offering:** turnkey Bali villas, captured from US$200,000, locations named Canggu, Uluwatu, Ubud. Copy claims 13% projected net yield. Evidence summary also records “Book a free call”.

**Landing page:** `go.balimmo-construction.com`, `go.balimmo.fr`.

**Longest-running observed creative:** 22 Sep 2026. IDs `1774974556960383` and `1068960692783051`. Shot on the second ID: `meta-ad-library-bali-rental-yield-3.png`.

**Gap:** spend. Impressions. Yield is unverified.

### 4 · Mirah Investment and Development

**Offering:** Bali residential catalogue across Canggu, Nusa Dua, Uluwatu. Captured start price IDR 3,000,000,000 (USD 171,400).

**Landing page:** Gap. Cards show FB.ME.

**Longest-running observed creative:** ID `1098006526443350`, 1 Nov 2026. Two later IDs (`1138764111901163`, `1762919994770236`) have almost no body copy beyond FB.ME / See details.

**Gap:** landing URL. Card shots. Spend. Impressions.

### 5 · Pertama Property

**Offering:** co-own managed hotel lofts from A$55,000; AU vs Bali yield framing; later Seminyak villa from AUD $272K with payment plan.

**Landing page:** `pertamaproperty.com` on some cards. Other cards: Gap.

**Longest-running observed creative:** ID `789576970826767`, 3 Feb 2026. Shot `meta-ad-library-bali-property-2.png`. The 17 Dec evidence note already named this as the longest-running observed start in the AU bali property set.

**Gap:** spend. Impressions. Yield claims unverified.

### 6 · Bali Real Estate

**Offering:** Maison Verde Ubud villas from $140,000 with private pool; OceaniQ later-phase cards.

**Landing page:** Gap.

**Longest-running observed creative:** ID `1192696943320691`, 17 Nov 2026. Shot `meta-ad-library-bali-villa-developer-3.png`.

**Gap:** landing URL. Spend. Impressions.

### 7 · ELLE Resort & Beach Club

**Offering:** foreign ownership explained as leasehold; plus resort investment CTAs. This is the education-shaped offer in the AU set.

**Landing page:** Gap.

**Longest-running observed creative:** ID `2572322059908587`, 21 Oct 2026. Shot `meta-ad-library-foreign-ownership-bali-3.png`.

**Gap:** landing URL. Spend. Impressions.

### 8 · AmaraEstate

**Offering:** Celest Villas, Canggu / Kerobokan corridor, construction progress, architect and builder named in copy.

**Landing page:** `amaraestate.com`, `invest.amaraestate.com`.

**Longest-running observed creative:** ID `1681363173655577`, 25 Oct 2026.

**Gap:** card shot. Spend. Impressions.

### 9 · WW Real Estate

**Offering:** Bali pool villas and apartments with claimed rental returns up to 14%. Captured cards include German-language copy. Evidence notes also link WW / Bali Real Estate around OceaniQ.

**Landing page:** Gap.

**Longest-running observed creative:** ID `3414472065407057`, 2 Nov 2026.

**Gap:** landing URL. Card shot. Spend. Impressions.

### 10 · Nature Investment Group

**Offering:** Desa Harmonis Cliff hotel unit in Uluwatu. Copy: property income without running bookings, guests, or maintenance.

**Landing page:** `natureinv.com`.

**Longest-running observed creative:** ID `1111576585256937`, 30 Nov 2026.

**Gap:** card shot. Spend. Impressions.

---

## Next advertiser (not in the ten)

**Konekt Lombok.** 4 unique IDs, 4 cards, PT PMA search, AU. Offering from copy: freehold plots in Kuta, Lombok from about US$49,000 to $52,000, 15-plot community, WhatsApp CTA. Start date: Gap (raw cards have no `start` value). Landing page: Gap (WhatsApp / FB.ME only).

---

## What KHC should take, and what not to copy

Take:

- Education on foreign ownership is thin in AU. ELLE is one of the few captured voices. KHC can own counsel-safe rights questions.
- Long-running Pertama creative shows the market already hears AU yield contrast. KHC should not copy unverified yield percentages.
- Free guide / ebook / training landings (Samara, Oniriq outside the ten) are the common magnet. A counsel-safe Decision Guide can match the CTA without matching the claim.
- Management transparency is a real adjacent offer (Bali property management search). Only use it with real ops proof.

Do not take:

- Invented CAC from this list.
- A Google advertiser table beyond the four names this capture supports.
- Paid launch. Binding constraint remains release, not ad supply.

---

## Gaps labelled

| Gap | Why it is a gap |
| --- | --- |
| Google slots 5 to 10 | 23 Dec capture named four Bali property advertisers only. Ads rotate. Transparency Center was blocked by a robot check. |
| Google spend, impressions, performance rank | Not shown on the sponsored results. Rank uses sponsored appearance count. |
| Some Google display paths | `/luxury-villas/for-sale`, `/villa-for-sale/under-200`, Balimmo `/villa/bali`, and Cabo `/special-offer` returned 404 when opened. |
| Meta spend and impressions | Not public in Ad Library for these ads |
| Performance rank | Replaced with stated capture-density rule |
| Several landing pages | Card text showed CTA or FB.ME only |
| Several card screenshots | Raw card `shot` was empty |
| Konekt start dates | Missing on captured cards |
| Full Meta result sets | Only first loaded cards per search were stored |
| Kiss / KHC paid creative | Zero ads. Confirmed empty, not a missing file |

---

## Sources

| Source | Date | Role |
| --- | --- | --- |
| `media/khc-research/meta-ad-library-raw-AU-main.json` | 17 Dec 2026 | AU category cards |
| `media/khc-research/meta-ad-library-raw-AU-extra.json` | 17 Dec 2026 | Extra AU searches |
| `media/khc-research/meta-ad-library-raw-ID-main.json` | 17 Dec 2026 | ID category cards |
| Audit report + Meta evidence note | 17 to 18 Dec 2026 | Summaries, Kiss empty, longest-running note |
| Keyword Planner CSV | 18 Dec 2026 | Google demand, not advertisers |
| Creative catalogue | 18 Dec 2026 | 480 Meta points; 30 Google keyword points |
| google.com.au sponsored results | 23 Dec 2026 | Google advertiser names, headlines, display URLs |
| Ads Transparency Center | 23 Dec 2026 | Attempted. Robot check. No advertiser list returned. |
| Advertiser landing pages | 23 Dec 2026 | Opened the display hosts and the paths the ads printed |

**Review:** living file. Week-4 refresh should re-pull Meta and repeat the Google sponsored-result check. Ads rotate. Do not fill the remaining Google slots from memory.
