# EL CARTEL ¡VIVA LOCO! — Menu

Static menu site for **EL CARTEL ¡VIVA LOCO!** (Mexican street food), with the menu in
**English**, **Español**, **Italiano**, **العربية**, **اردو** and **हिन्दी**.

## Contents

| File | Description |
|---|---|
| `index.html` | Single-page site: logo, language switcher (EN / ES / IT / العربية / اردو / हिन्दी), menu image, text version |
| `images/menu-en.png` | English menu |
| `images/menu-es.png` | Spanish menu |
| `images/menu-it.png` | Italian menu |
| `images/menu-ar.png` | Arabic menu |
| `images/menu-ur.png` | Urdu (RTL) menu |
| `images/menu-hi.png` | Hindi menu |
| `images/logo.png` | Logo cropped from the original menu |
| `images/favicon.png` | Favicon |

Language can be linked directly: `index.html#en`, `#es`, `#ar`. The last choice is remembered in the browser.

## Publish with GitHub Pages

1. Push this folder to a repository (e.g. in the `EL-CARTEL` organization).
2. Repository **Settings → Pages → Build and deployment → Deploy from a branch**, branch `main`, folder `/ (root)`.
3. The site will be live at `https://<org>.github.io/<repo>/`.

No build step, no dependencies — plain HTML/CSS/JS.

## Prices

All prices are in Saudi riyals (SAR).

Menu images are rendered (light theme matching the owner's printed menu) from `render3/menus.py` + `render3/build.py` (kept outside this repo).
