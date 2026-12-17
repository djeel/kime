<div align="center">

# kime

**Control. Flow. Repeat.**

Kime est une app premium de fitness au poids du corps et de respiration, pensée pour la conscience et le contrôle total du corps. Ce repo est son front-end déployé : des fichiers statiques, prêts à servir.

![HTML](https://img.shields.io/badge/HTML-front--end%20statique-000000?style=flat-square&logo=html5&logoColor=white)
![Google Identity](https://img.shields.io/badge/Google-Identity%20Services-7C3AED?style=flat-square)
![Fonts](https://img.shields.io/badge/Inter%20%2B%20Space%20Grotesk-typographie-7C3AED?style=flat-square)

[Pourquoi kime](#pourquoi-kime) · [Ce que ça fait](#ce-que-ça-fait) · [Installation](#installation) · [Comment ça marche](#comment-ça-marche) · [Configuration](#configuration) · [Limites connues](#limites-connues)

[English](README.md) · **Français**

</div>

---

## Pourquoi kime

Le poids du corps et la respiration sont une affaire de contrôle : du mouvement, du souffle, du rythme. Kime met les deux dans une seule app, avec un ressenti calme et premium dès le splash screen.

## Ce que ça fait

- **Fitness au poids du corps**, sans matériel.
- **Respiration**, associée à l'entraînement.
- **Connexion Google** via Google Identity Services.
- **Splash screen** avec le logo Kime, respectueux de `prefers-reduced-motion` (animation désactivée).
- **Bases SEO** : meta description, titre Open Graph, `robots.txt` ouvert aux crawlers.

## Installation

Ce repo contient le front-end buildé, pas les sources. Le servir en fichiers statiques sous le chemin `/kime/` : les URLs d'assets dans `index.html` sont absolues sous `/kime/` (`/kime/assets/...`, `/kime/kime_icon.svg`).

```bash
# n'importe quel serveur statique, monté pour que l'app vive sous /kime/
python3 -m http.server 8000
```

Routes inconnues : `404.html` redirige directement vers `index.html`, style SPA.

## Comment ça marche

```
index.html (splash + root)
  > assets/index-*.js + assets/index-*.css (build hashé)
  > Google Identity Services (connexion)
```

Les polices viennent de Google Fonts : Inter pour le texte, Space Grotesk pour les titres. Le splash reste au moins 90 ms, s'efface quand l'app monte, et se termine de force après 1000 ms pour ne jamais bloquer la page.

## Configuration

Rien à configurer dans ce repo : aucune variable d'environnement, aucun build. Pour livrer une nouvelle version, remplacer `index.html` et `assets/` par un build frais, en gardant le base path `/kime/`.

| Fichier | Rôle |
|---|---|
| `index.html` | Point d'entrée, splash screen, chargement polices et scripts |
| `assets/` | JS et CSS buildés, noms hashés |
| `kime_icon.svg`, `kime_icon_nobg.svg` | Icône de l'app, avec et sans fond |
| `404.html` | Redirection vers `index.html` |
| `robots.txt` | Règles crawlers, tout autorisé |

## Limites connues

- Build uniquement : changer le comportement de l'app veut dire rebuilder depuis le projet source et redéployer les fichiers statiques ici.
- Le base path `/kime/` est gravé dans `index.html` : servir depuis un autre chemin casse le chargement des assets.
