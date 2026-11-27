# Skip Map

A single-page album mapper. Search artists and releases, open an album, listen to available previews, and mark each track PLAY, SKIP or FAVE. Optional 1–5 star scores can be added per track. Ratings are saved locally in the browser and can be included in share codes and exported PNG maps.

## Run locally

Open `index.html` in a current browser. An internet connection is needed for the Apple/iTunes catalog and audio previews.

## Publish with GitHub Pages

Upload `index.html` to the root of your repository. The standalone HTML embeds the WebP logo, so the `assets/` folder is optional for the site to render; it is included as the original logo asset. Enable GitHub Pages from **Settings → Pages → Deploy from a branch → main → /(root)**.

## Notes

- Catalog listings and preview availability depend on Apple's public catalog.
- Some tracks do not have a preview clip. Full-length streaming is not provided by this static site.
- Map progress is stored in local browser storage. Friend codes can be copied between users.
- Existing SKM1 codes are still accepted; new codes use SKM2 and can include optional star scores.
