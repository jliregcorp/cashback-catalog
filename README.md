# CashBack reward catalog

The reward rules and rotating-category calendars used by the CashBack app, published as a signed JSON feed.

| File | Contents |
|---|---|
| `feed.json` | Cards, their rates, caps, quarterly categories and activation rules, the merchant directory, and issuer-specific classification rules |
| `feed.json.sig` | Ed25519 signature of `feed.json`. The app installs a downloaded feed only if this matches the key built into it |

The app checks `https://raw.githubusercontent.com/jliregcorp/cashback-catalog/main/feed.json` about once a day and installs the file when its `revision` is higher than the catalog it has. Each revision is checked by hand against the card issuers' own pages.

This is not an official source. Card issuers decide how each purchase is rewarded; check their terms.
