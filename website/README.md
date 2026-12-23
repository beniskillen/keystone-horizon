# Commercial website source

This folder holds the live KHC commercial site HTML so it can be versioned in the same repository as the research site.

## Files

- `index.html` — working copy. The 17 December 2026 confirmed corrections, GA4, GTM, and the GoHighLevel Contact Us embed are applied here. A UTM capture script is on this working copy: it stores `utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, and `utm_term`, sends a `khc_utm` event, and appends those values to the Contact Us form and to join, community, or LeadConnector links if those links are present. This is not a deploy.
- `KHC-website-live-2026-09-26.html` — unchanged baseline matching Devon Seymour’s 15 December 2026 handoff file of the same name.

The research site remains at the repository root and continues to publish on GitHub Pages. `/audit/` stays on Pages.

## Provenance

Devon’s email of 15 December 2026 attached `KHC-website-live-2026-09-26.html` (4,599,140 bytes). Gmail here cannot download attachment bytes. The file in this folder was recovered from `https://keystonehorizoncollective.com/` on 19 December 2026 by removing only the Netlify HUD script that Netlify injects when it serves the page. After that removal the byte length matches the attachment exactly (4,599,140). No copy, claims, or tracking snippets were edited.

## What this folder is not

- Not a Netlify deploy. DNS stays on Squarespace. Netlify is not connected to this repository yet.
- The baseline file `KHC-website-live-2026-09-26.html` is unchanged and still holds the 26 September copy.
- Not clearance to publish on `keystonehorizoncollective.com`. Chris still approves claims and go-live. Devon deploys.
