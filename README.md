<div align="center">

# kime

**Control. Flow. Repeat.**

Kime is a premium bodyweight fitness and breathing app, built for total body awareness and control. This repo is its deployed front-end: static files, ready to serve.

![HTML](https://img.shields.io/badge/HTML-static%20front--end-000000?style=flat-square&logo=html5&logoColor=white)
![Google Identity](https://img.shields.io/badge/Google-Identity%20Services-7C3AED?style=flat-square)
![Fonts](https://img.shields.io/badge/Inter%20%2B%20Space%20Grotesk-typography-7C3AED?style=flat-square)

[Why kime](#why-kime) · [What it does](#what-it-does) · [Install](#install) · [How it works](#how-it-works) · [Configuration](#configuration) · [Known limits](#known-limits)

**English** · [Français](README.fr.md)

</div>

---

## Why kime

Bodyweight training and breathing are about control: of the movement, of the breath, of the pace. Kime puts both in one app, with a calm, premium feel from the first splash screen.

## What it does

- **Bodyweight fitness** sessions, no equipment needed.
- **Breathing** practice, paired with the training.
- **Google sign-in** through Google Identity Services.
- **Splash screen** with the Kime mark, reduced-motion aware (`prefers-reduced-motion` disables the animation).
- **SEO basics**: meta description, Open Graph title, `robots.txt` open to crawlers.

## Install

This repo contains the built front-end, not the source. Serve it as static files under the `/kime/` path: asset URLs in `index.html` are absolute under `/kime/` (`/kime/assets/...`, `/kime/kime_icon.svg`).

```bash
# any static server, mounted so the app sits at /kime/
python3 -m http.server 8000
```

Unknown routes: `404.html` redirects straight back to `index.html`, SPA style.

## How it works

```
index.html (splash + root)
  > assets/index-*.js + assets/index-*.css (hashed build output)
  > Google Identity Services (sign-in)
```

Fonts load from Google Fonts: Inter for text, Space Grotesk for display. The splash stays at least 90 ms, fades when the app mounts, and force-finishes after 1000 ms so it can never block the page.

## Configuration

Nothing to configure in this repo: no environment variables, no build step. To ship a new version, replace `index.html` and `assets/` with a fresh build, keeping the `/kime/` base path.

| File | Role |
|---|---|
| `index.html` | Entry point, splash screen, font and script loading |
| `assets/` | Hashed JS and CSS build output |
| `kime_icon.svg`, `kime_icon_nobg.svg` | App icon, with and without background |
| `404.html` | Redirect to `index.html` |
| `robots.txt` | Crawler rules, allow all |

## Known limits

- Build output only: changing app behaviour means rebuilding from the source project and redeploying the static files here.
- The `/kime/` base path is baked into `index.html`: serving from another path breaks asset loading.
