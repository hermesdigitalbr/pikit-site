# Pikit — Public Site

These pages are served via **GitHub Pages** from the `docs/` folder on `main`.

## Live URLs

- Home: `https://pikit.hermesdigital.app/` (custom domain via `CNAME`)
- Fallback: `https://hermesdigital.github.io/pikit/`
- Terms: `…/terms.html`
- Privacy: `…/privacy.html`
- Support: `…/support.html`

## To publish

1. Push this repo to `github.com/hermesdigital/pikit`.
2. Settings → Pages → Source = `Deploy from a branch`, Branch = `main`, Folder = `/docs`.
3. (Optional) point `pikit.hermesdigital.app` DNS at `hermesdigital.github.io` with a CNAME record. The `CNAME` file in this folder handles the GitHub side.
4. App Store Connect → App Privacy URL = the `privacy.html` URL above. Support URL = `support.html`.

## Updating policies

Edit `terms.html` / `privacy.html`, bump the `Last updated` date, commit, push. GitHub Pages redeploys in ~1 minute.
