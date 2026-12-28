# DILSHAN KAWISEKARA — Portfolio

## Add portfolio images using image URLs

The site reads image links from `images.js`. You do not need to upload the image files into this repository.

1. Open [images.js](./images.js) in GitHub and choose Edit.
2. Paste direct image URLs into the matching project array, between quotes.
3. Save the file with Commit changes. GitHub Pages will redeploy automatically.

Example:

```js
project001: [
  "https://example.com/brand-cover.jpg",
  "https://example.com/brand-detail.jpg"
],
```

The first URL becomes the project card cover. Every URL in that project's list appears in its detail popup gallery.

Project mapping:
- `project001` — NOIR / Branding
- `project002` — Form / Function / Poster
- `project003` — Break the pattern / Campaign
- `project004` — Pulse / Social media
- `project005` — Studio 08 / Branding
- `project006` — After hours / Poster

Use a direct, publicly accessible HTTPS image URL (not a webpage link). The image host must allow embedding from another website. If a link opens a webpage instead of the image itself, it usually will not work.

Supported formats commonly include JPG, PNG, WebP and GIF. Very large images can slow the page; optimized images around 150–500 KB are a good target.
