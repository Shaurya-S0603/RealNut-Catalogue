# RealNut public catalogue

This repository is the authoritative product and price source for RealNut Sales and RealNut Manager. Both read catalogue.json and images/ on main. Anyone can read these files and their history. Do not include customer data, invoices, orders, access tokens, internal costs or private notes.

- Keep schema 1 and stable IDs. Missing sku values use the product ID. Each unit describes one sellable pack.
- pricePaise and offer.fixedPaise are integer paise per pack. A null base price means unavailable. The fixed offer window includes the start and excludes the end.
- Use the current authorised Manager for edits. Retire older writers before adding promotions. Require a complete review for first prices, revised prices and fixed offer changes.
- Increment version for every changed snapshot, including recoveries. Never change content at an existing version. Keep batchId and reviewedAt for the most recent complete price review.
- Use immutable images/<product-id>-<first 24 hex digits of SHA-256>.webp paths. Publish the photo and matching catalogue together.
- An archived product disappears from customer listings. The record and Git history remain public.

The optional minWriterVersionCode field tells compatible Manager builds when to stop publishing and upgrade. GitHub permissions govern actual write access.
