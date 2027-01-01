# Vinted Flip Scout

A read-only dashboard for tracking verified resale candidates.

## Current state

- Dashboard data lives in `data.json`.
- GitHub Actions runs three times daily and updates `checked_at`.
- **The workflow does not scrape marketplaces or fetch new listings.** A permitted, reliable listing data source must be connected before the dashboard can populate itself automatically.
- Listing links must point to exact item pages, not search results.
- Keep the project read-only: no automated purchases, cart actions, seller messages, or collection of marketplace credentials.

## Deal rules

Prioritize Meta Quest 2/3, Nintendo Switch and Switch Lite, Nintendo DS Lite, Nintendo 3DS/2DS, and relevant games/accessories. Include shipping and buyer-protection fees in all-in cost. A candidate generally needs resale value around 2x all-in cost, or at least $30 estimated net profit for higher-priced items. Do not label incomplete or unverified listings as confirmed deals.

## Publishing

The repository is private. To publish with GitHub Pages, review the repository's Pages settings and visibility implications first. A public Pages site can expose its contents even if the source repository is private.
