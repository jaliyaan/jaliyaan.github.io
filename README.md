# Jaliyaan — Coming Soon

The static, GitHub Pages-ready prelaunch site for Jaliyaan. Target launch: Q1 2027.

## Publish with GitHub Pages

1. Create a GitHub repository named `jaliyaan` (or use an existing repository dedicated to the site). A public repository works with GitHub Free. Review the contents before publishing: GitHub Pages normally serves a public website.
2. Extract this archive and upload its **contents** to the root of the repository's `main` branch, including the hidden `.nojekyll` file. If using an existing repository, preserve unrelated files and avoid overwriting its current site without reviewing the changes.
3. Open repository **Settings → Pages**. Under Build and deployment, choose **Deploy from a branch**, then select `main` and `/(root)`; save.
4. Check the deployment in the repository's **Actions** tab. After it succeeds, open the URL displayed under Settings → Pages (typically `https://<username>.github.io/jaliyaan/`).
5. Optional: configure a custom domain under Settings → Pages and update your domain's DNS records following the official GitHub guide. This archive intentionally contains no CNAME because the production domain has not been specified.

The page is plain HTML, CSS and JavaScript. No npm commands, server, secrets, API keys or custom build workflow are required. The relative asset URLs work on project-site subpaths as well as domain roots.

Official documentation: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Local preview

In the extracted folder, run:

```bash
python3 -m http.server 8000
```

Open http://localhost:8000/. Test the theme control, the App preview navigation link, both mockup collections, share button and mobile layout. The phone screens are design previews only.

## Files

- `index.html`: coming-soon page, theme toggle, share action, overview and launch messaging.
- `logo-light.svg` and `logo-dark.svg`: theme-specific lotus emblems, with a white portrait of Jalaram Bapa in both.
- `app-preview.js` and `app-preview.css`: isolated, reusable six-screen mockup gallery.
- `.nojekyll`: prevents unnecessary Jekyll processing.
- `README.md`: these publishing instructions.

## Reusing the gallery on the full landing page

Copy both preview files and both logos alongside the future landing page. Include the script and add the custom element where the gallery should appear:

```html
<script defer src="app-preview.js"></script>
<jaliyaan-app-preview></jaliyaan-app-preview>
```

Keep the gallery CSS and the script next to the HTML or update their relative paths together. The component inherits the page's CSS variables (such as `--ink`, `--muted`, `--paper`, `--line` and `--orange`), and switches its phone previews when the document root has `data-theme="dark"`. The original theme definitions are available in the index page's style block.

The mockups show planned functionality, not production sign-in, donations, RSVP or media playback. No personal data or third-party credentials are included.
