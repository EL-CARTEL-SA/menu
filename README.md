# EL CARTEL ¡VIVA LOCO! — Menu

Static menu site for **EL CARTEL ¡VIVA LOCO!** (Mexican street food), with the menu in
**English**, **Español**, **Italiano**, **العربية**, **اردو** and **हिन्दी**.

## Contents

| File | Description |
|---|---|
| `index.html` | Single-page site: logo, language switcher (EN / ES / IT / العربية / اردو / हिन्दी), menu image, text version |
| `images/menu-en.jpg` | English menu |
| `images/menu-es.jpg` | Spanish menu |
| `images/menu-it.jpg` | Italian menu |
| `images/menu-ar.jpg` | Arabic menu (owner's original design) |
| `images/menu-ur.jpg` | Urdu (RTL) menu |
| `images/menu-hi.jpg` | Hindi menu |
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

The Arabic image is the owner's menu design; the other languages are the same design with translated text, rendered from `render4/menus4.py` + `render4/build.py` (kept outside this repo).

`index.html` adds a light CSS steam animation over the hot dishes (disabled for `prefers-reduced-motion`) and, on `#hi` only, an animated mascot (`images/character-hi.png`).

## Current menu (SAR)

Mexican Burrito 35 · Quesadilla 35 · Taco 35 · Seasoned Loco Fries 25 · Red Rozo 30 · Mexican Pasta 30 · Pizza 25 · Halal Tequila (non-alcoholic) 25 / 40 · Kinza 5 · Water 3
