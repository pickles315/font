# Glyph

Glyph turns a grid-based image of letters into a downloadable TrueType font, entirely in the browser.

## Use it
1. Open the GitHub Pages site.
2. Upload a clean image with one character per evenly sized grid cell.
3. Set the number of rows and columns, then enter the characters in reading order.
4. Choose a darkness threshold and analyze the sheet.
5. Generate the font, test the preview, and download the TTF.

## Notes
- The current version uses pixel-based glyph outlines, so high-contrast, separated characters work best.
- Missing characters are approximated by reusing the closest available glyph. This is a basic fallback, not AI-generated lettering.
- Image processing and font generation happen locally in the browser; uploaded images are not sent to a server.
- OpenType.js is loaded from jsDelivr.

## Deploy
GitHub Actions deploys the repository to GitHub Pages whenever a commit is pushed to `main`. In repository Settings → Pages, set the build and deployment source to **GitHub Actions** if it is not already selected.

## Roadmap
- [x] Upload image and configure character grid
- [x] Extract character shapes from grid cells
- [x] Generate and download TTF
- [x] Approximate missing characters using available glyphs
- [ ] Add manual per-character crop and reassignment
- [ ] Improve automatic background/foreground detection
- [ ] Add adjustable glyph spacing and baseline controls
- [ ] Improve missing-glyph reconstruction
