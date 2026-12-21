# Website versioning and deploy cadence

This repository holds two HTML properties:

1. **Research site** at the repo root, published by GitHub Pages from `main` at https://beniskillen.github.io/keystone-horizon/
2. **Commercial site** in `website/`, the 26 September 2026 live HTML for `https://keystonehorizoncollective.com/`

Do not point the commercial domain at GitHub Pages. Do not change Squarespace DNS from this repo.

## Cadence

1. Cortana (`Cortana Cortana`, `cortana@keystonehorizoncollective.com`) emails Ben the needed website change. Cortana is KHC’s assistant for Chris: she tracks who needs to do what and writes decisions on Chris’s behalf. She is not the Netlify or DNS operator.
2. Ben edits `website/index.html` in this repository and opens a pull request. Keep `website/KHC-website-live-2026-09-26.html` as the baseline unless the baseline itself is being replaced on purpose.
3. Ben deploys the approved commercial HTML to the existing KHC Netlify site.

No one on this cadence sends mail from the repository. Do not email Cortana or Devon as part of a code change.

## Still required before a Netlify production deploy

- Ben’s say-so is still required to merge and to touch Netlify or DNS. Do not merge or deploy until Ben says so.
- Netlify is still a hand-deployed site with no Git connection. Connecting this repo, choosing `website/` as the publish directory, and any preview workflow are separate steps.
- Netlify free plan currently does not add Ben as a team member. Access has to be granted or the deploy stays with the Netlify holder.
- Chris remains the claims approver. Silence is not approval. Applying the 17 December corrections to `website/index.html` is not go-live approval.
- GA4 `G-27QFF8W6Q8` and GTM `GTM-MWK23QX5` belong on the commercial HTML. Adding them is not a production deploy.

## Research site

Keep research pages, notes, and `/audit/` on GitHub Pages. Do not copy uncleared research claims onto the commercial HTML.
