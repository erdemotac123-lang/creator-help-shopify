# Creator Impersonation Help

Find places your own photos appear so you can report fake accounts quickly.

| | |
|---|---|
| Kind | Shopify theme section |
| Widgets | Face search widget |
| Audience | creators whose photos are copied for fake accounts |
| Referral code | `YOURCODE` placeholder |
| License | MIT |

## Setup

- Add `sections/faceseek-widget.liquid` and `templates/page.face-check.json` to your theme.
- Create a page and pick the `face-check` template.
- Set the referral code in the theme editor.

```bash
# theme editor: Pages, then the face-check template
```

## Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Behaviour

A `faceseek-widget` section with settings for heading, referral code and which widget to show, plus a page template that uses it.

## Limits

- Shopify may block third-party scripts on checkout pages; keep this on a normal page.
- Theme app extensions are the long-term route; this is the quick theme-section way.

## Links

- FaceOnLive runs a hosted face search at https://faceonlive.com/face-search-online/ if you want a ready-made service.
- A similar-looking face is not proof of identity. Notes on responsible use: [docs/NOTES.md](docs/NOTES.md).
