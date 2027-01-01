# Notes for agents

This repo is [marcello.cellosoft.com](https://marcello.cellosoft.com).

## Never deploy without a preview

Show a preview of the change (a screenshot or a preview URL) and wait for a yes before deploying. A request to make a change is not a yes to deploy it.

## Layout

- The whole page is `site/index.html`, written by hand.
- Project thumbnails are in `site/thumbs/`: WebP, 96x64, plus 192x128 `@2x` and 288x192 `@3x` and 384x256 `@4x` and 576x384 `@6x` copies for retina screens.
- The social card is `site/social.jpg`, 1200x630: overlapping, angled project screenshots over the frame: name top left, pictures from bottom left round to top right.
- Projects live at `/projects/<year>/<name>/`. Lumkin, pdemu and Coconut Island are separate Workers from their own repos, which also redirect their old `/scratch/<name>` addresses. Coconut Island lives at `/coconut-island/` since January 2027, and its `/projects/2026/` address redirects there.

## Preview and deploy

```sh
python3 -m http.server -d site   # preview
npm run deploy                   # only after a yes
```

Whenever you deploy, update `latest` (the default branch) too, so it always matches what is live. Push it after the deploy succeeds.

The Worker is `marcello-homepage`. Do not deploy under the name `marcello-cellosoft-com`, which belongs to an Astro rebuild.
