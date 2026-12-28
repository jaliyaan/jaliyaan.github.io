# Jaliyaan — Coming Soon

The static, GitHub Pages-ready prelaunch site for Jaliyaan. Target launch: Diwali 2027.

## Publish with GitHub Pages

Every push to `master` runs [Publish site to GitHub Pages](.github/workflows/pages.yml) and deploys the site to https://www.jaliyaan.com/. You can also run the workflow manually from the Actions tab.

In Settings → Pages, keep the publishing source set to **GitHub Actions** and the custom domain set to `www.jaliyaan.com`. The workflow copies static files into `_site` without a build step. Add any new public assets to the copy command in the workflow.

## Local preview

In the repository root, run:

```bash
python3 -m http.server 8000
```

Open http://localhost:8000/. Test the theme control, the App preview navigation link, both mockup collections, share button and mobile layout. The phone screens are design previews only.

## Files

- `index.html`: coming-soon page, theme toggle, share action, overview and launch messaging.
- `logo-light.svg` and `logo-dark.svg`: theme-specific lotus emblems, with a white portrait of Jalaram Bapa in both.
- `app-preview.js` and `app-preview.css`: isolated, reusable six-screen mockup gallery.
- `CNAME`: records the custom domain configured in Pages settings.
- `README.md`: these publishing instructions.

## Reusing the gallery on the full landing page

Copy both preview files and both logos alongside the future landing page. Include the script and add the custom element where the gallery should appear:

```html
<script defer src="app-preview.js"></script>
<jaliyaan-app-preview></jaliyaan-app-preview>
```

Keep the gallery CSS and the script next to the HTML or update their relative paths together. The component inherits the page's CSS variables (such as `--ink`, `--muted`, `--paper`, `--line` and `--orange`), and switches its phone previews when the document root has `data-theme="dark"`. The original theme definitions are available in the index page's style block.

The mockups show planned functionality, not production sign-in, donations, RSVP or media playback. No personal data or third-party credentials are included.
