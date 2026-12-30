# Vaudit maintenance page

A static page to show while the Vaudit dashboard is unavailable.

- Live: https://blokid.github.io/vaudit-maintenance-page/
- `index.html` is the whole page. The logo, illustration and styles are inline, so there is nothing to build or install.

## Use it elsewhere

```bash
git clone https://github.com/blokid/vaudit-maintenance-page.git
# or only the page
curl -O https://raw.githubusercontent.com/blokid/vaudit-maintenance-page/main/index.html
```

When a web server shows this page in place of the dashboard, keep the response status as `503` so monitors and search engines still see an outage. GitHub Pages always answers `200`.
