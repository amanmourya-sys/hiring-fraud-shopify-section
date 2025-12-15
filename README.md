# hiring-fraud-shopify-section (Shopify theme section)

**Version 0.1.0** | Written for a real page, kept deliberately small.

Some remote applicants use borrowed identities. This page covers photo checks as one small step.

### In this version

- Shopify theme section with the ai and deepfake detector widget
- Referral code kept in one place
- Notes on responsible use

### Planned

- App block version
- Locale strings
- Preset with intro copy

### Run

1. Add `sections/faceseek-widget.liquid` and `templates/page.face-check.json` to your theme.
2. Create a page and pick the `face-check` template.
3. Set the referral code in the theme editor.

```bash
# theme editor: Pages, then the face-check template
```

### Snippet

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

For a web-based option instead of running your own, take a look at https://faceecho.com.

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).

MIT. History in CHANGELOG.md.
