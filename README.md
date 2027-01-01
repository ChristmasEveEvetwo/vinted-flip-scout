# Vinted Flip Scout

A read-only dashboard for tracking verified resale candidates.

## Site structure
- `index.html` is the stable home page and PC savings overview.
- `categories/` contains separate listing pages for Meta Quest, Switch, Switch Lite, DS Lite, 3DS/2DS, and games/accessories.
- The home page links to every category and includes a category dropdown.
- Each category page supports search, status filtering, and sorting by profit, all-in price, resale estimate, or check date.
- Listings are stored centrally in `data.json`; set each deal's `category` to one of: `quest`, `switch`, `switch-lite`, `ds-lite`, `3ds-2ds`, or `games-accessories`.

## Current automation status
GitHub Actions currently updates the check timestamp only. It does **not** search marketplaces or fetch new listings. Do not present timestamp updates as live marketplace scouting.

## Deal rules
Prioritize Meta Quest 2/3, Nintendo Switch and Switch Lite, Nintendo DS Lite, Nintendo 3DS/2DS, and relevant games/accessories. Include shipping and buyer-protection fees in all-in cost. A candidate generally needs resale value around 2x all-in cost, or at least $30 estimated net profit for higher-priced items. Mark incomplete or unclear listings as `needs-check`; never assume missing accessories are included.

## Safety and privacy
Read-only only: no automatic purchases, cart actions, seller messages, or marketplace credential collection. Exact item-page links only; do not use search-result links as listing links. Review repository visibility before adding any information; a public repository exposes its source and data to everyone.
