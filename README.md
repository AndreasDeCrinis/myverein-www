# myverein-www

Website for myVerein at <https://www.my-verein.at>, served by GitHub Pages.

A static page with no build step: `index.html`, `styles.css` and `favicon.svg`. Open `index.html` in a browser to preview it.

- **Deployment:** GitHub Pages deploys from branch `main`, folder `/`.
- **Custom domain:** `CNAME` sets `www.my-verein.at`. DNS is a CNAME record at Cloudflare to `andreasdecrinis.github.io` (DNS only, not proxied, so GitHub can issue the certificate).
- **Content:** describe only features the app actually has (see `docs/features.md` in the myMusi repository).

## Design and assets

The layout follows the [Apple design guide](https://github.com/VoltAgent/awesome-design-md/blob/main/design-md/apple/DESIGN.md). Device screens are HTML/CSS illustrations with sample data. The example configuration switches only change the illustration on this page.

Local photographs in `images/` come from Unsplash. The [mountain panorama](https://images.unsplash.com/photo-1464822759023-fed622ff2c3b) is saved as `alpen.jpg`. For portraits, the source URL is `https://images.unsplash.com/photo-` followed by the filename without `.jpg`.
