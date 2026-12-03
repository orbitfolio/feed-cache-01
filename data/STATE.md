# Feed cache format

`data/items.json` shape:

- `updated_at`: ISO 8601 UTC timestamp of the last write that changed this file
- `newest_id`: highest post id already seen (used as `since_id` on the next check)
- `hash`: SHA-256 hex digest of the UTF-8 JSON array of item `id` values, sorted lexicographically (empty list is `[]`)
- `items`: the current batch, newest first, at most 50, deduped by `id`

Each item:

- `id`: post id
- `url`: `https://x.com/<handle>/status/<id>`
- `handle`: account username, no `@`
- `text`: post text, trimmed to 280 characters
- `created_at`: ISO 8601 UTC
- `media_type`: optional; present when the post has attached media. One or more of `photo`, `video`, `animated_gif`, comma-separated

If a check finds no new posts, this file is left unchanged.

# Web sources

`data/web_items.json` uses the same envelope as `data/items.json`, without `newest_id`:

- `updated_at`: ISO 8601 UTC timestamp of the last write that changed this file
- `hash`: SHA-256 hex digest of the UTF-8 JSON array of item `id` values, sorted lexicographically (empty list is `[]`)
- `items`: the current batch, newest first, at most 50, deduped by `id`

Each item:

- `id`: first 16 hex characters of the SHA-256 of the canonical URL
- `source`: short source id, e.g. `vercel`, `replit`, `liquid`, `xai`, `radar-new-source`
- `kind`: `post` or `new_source`
- `title`: post title
- `url`: canonical post URL
- `published_at`: ISO 8601 UTC, or `null` if the listing has no date
- `summary`: optional; present when the source provided one, trimmed to 280 characters
- `seen_at`: ISO 8601 UTC when the item was first written to this file

This file is for non-X web sources. If a check finds no new items, it is left unchanged.

To consume it, run the hook a second time with `FEED_CACHE_ITEMS=data/web_items.json` and a different `FEED_CACHE_SEEN` path than the one used for `data/items.json`.
