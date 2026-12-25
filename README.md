<div align="center">

# 🪐 Arianit Xhafa · Portfolio

### A hand-built developer portfolio with a 3D ID card on an elastic lanyard, a live starfield and zero frameworks.

[![Live site](https://img.shields.io/badge/Live-arianitxhafa.vercel.app-3B82F6?style=for-the-badge&logo=vercel&logoColor=white)](https://arianitxhafa.vercel.app)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/Vanilla_JS-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![three.js](https://img.shields.io/badge/three.js_0.170-000000?style=flat-square&logo=threedotjs&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Build step](https://img.shields.io/badge/build_step-none-2EA043?style=flat-square)

[Overview](#overview) · [Highlights](#highlights) · [How it works](#how-it-works) · [Performance](#performance-and-accessibility) · [Run locally](#run-locally) · [Updating](#updating-content)

</div>

---

<p align="center">
  <img src="docs/hero.webp" alt="Portfolio hero: Welcome to My Portfolio headline on a starfield, with a 3D developer ID card hanging from a lanyard" width="100%">
</p>

<a id="overview"></a>

## 📌 Overview

This is my personal site: who I am, the products I've built, my certificates and awards, and my CV. Everything is written by hand in **HTML, CSS and vanilla JavaScript**. The only library is **three.js**, loaded through an import map, for the 3D ID card. There's no bundler and no build step: Vercel serves the files exactly as they are in this repository.

**Sections:** Home · About · Portfolio (tabs for **Projects**, **Certificates**, **Achievements** and **Tech Stack**) · Contact, plus a one-page CV at [`/cv`](https://arianitxhafa.vercel.app/cv) with a matching PDF.

<a id="highlights"></a>

## ✨ Highlights

| Feature | What it does |
| --- | --- |
| **3D ID card** | A developer badge hanging from an elastic lanyard, rendered with three.js and a small **verlet simulation** for the strap. Drag it and it swings; click or tap and it flips, with the strap twisting round |
| **Live starfield** | A canvas of twinkling, drifting stars and a steady stream of shooting stars, with nebula glows |
| **Hologram photo** | On the About photo, the pointer leaves a trail that reveals a holographic, code-covered version, with chromatic split, a scan line, ripples and sparks |
| **Real loading screen** | The percentage follows real progress (fonts, page, photo, 3D card), never faster than about a second |
| **Accessible tabs** | Projects, Certificates, Achievements and Tech Stack follow the WAI-ARIA tabs pattern: click, arrow keys, Home and End |
| **Project detail pages** | Each project opens as a full page with its own address (for example `#project-faturo`), so it can be shared and the browser's Back button closes it |
| **Glowing cards** | A light beam runs around the border of project, certificate and award cards; on phones only the cards on screen animate |
| **Click sounds** | A short, soft tick on buttons and links, synthesised with the Web Audio API (no audio files), with a mute toggle in the navigation |
| **Contact form** | Validates, then opens the visitor's email app with the message filled in, and also copies it for people who use webmail |
| **Spotify player** | Loads only when the music section scrolls into view and unloads when it leaves |
| **Floating navigation** | A glass pill slides under the link of the section in view |
| **Little details** | Typing role line, count-up numbers, staggered scroll reveals and my local time in Kosovo |

<a id="how-it-works"></a>

## 🏗 How it works

```mermaid
flowchart LR
    V["Visitor"] --> CDN["Vercel CDN<br/>static files · clean URLs"]
    CDN --> HTML["index.html<br/>content · templates"]
    HTML --> CSS["styles.css<br/>design · light beams · responsive"]
    HTML --> MAIN["main.js<br/>loader · starfield · tabs · dialogs<br/>sounds · contact form"]
    HTML --> LAN["lanyard.js (ES module)"]
    LAN -->|"import map"| THREE["three.js 0.170<br/>via jsDelivr"]
    HTML --> CV["cv.html → Arianit_Xhafa_CV.pdf"]
```

### The lanyard, step by step

```mermaid
flowchart TD
    A["2D canvas draws the badge artwork<br/>(photo, name, QR)"] --> B["Texture on a three.js card mesh"]
    C["Verlet points for the strap<br/>gravity + distance constraints"] --> D["Strap mesh follows the points"]
    B --> E["Card hangs from the last point"]
    D --> E
    P["Pointer down on the card"] --> Q{"Moved?"}
    Q -->|"yes"| R["Drag: card follows, strap stretches and swings back"]
    Q -->|"no"| S["Flip the card, strap twists round"]
```

The canvas covers the whole hero but ignores the pointer, so the text and buttons underneath stay clickable. Only a press that lands on the card starts a drag (mouse, pen or finger).

### Files

| File | Role |
| --- | --- |
| [`index.html`](index.html) | All content: sections, project cards, project detail templates, certificates, awards |
| [`styles.css`](styles.css) | Design system, deep-space theme, card light beams, responsive rules down to 320 px |
| [`main.js`](main.js) | Loading screen, hologram, starfield, navigation, reveals, tabs, dialogs, sounds, contact form, Spotify loader |
| [`lanyard.js`](lanyard.js) | The 3D ID card: artwork, three.js scene, verlet strap, drag and flip |
| [`cv.html`](cv.html) · [`Arianit_Xhafa_CV.pdf`](Arianit_Xhafa_CV.pdf) | One-page CV and its PDF |
| [`vercel.json`](vercel.json) | Clean URLs, cache rules and security headers |
| `assets/` | WebP screenshots, certificates, awards, logos and photos |

<a id="performance-and-accessibility"></a>

## ⚡ Performance and accessibility

| Area | What's done |
| --- | --- |
| **Light on phones** | Phones and tablets get lighter versions of the heavy effects: nebula glows painted on the star canvas instead of large animated CSS layers, no MSAA on sharp screens and a lower pixel ratio for the 3D card, so mobile Safari doesn't run out of memory |
| **Lazy loading** | Project galleries use `loading="lazy"`; the hologram image and the Spotify player load only when they're about to be seen |
| **Caching** | Assets are cached for a week; CSS and JS are versioned with `?v=` and cached as immutable |
| **Reduced motion** | `prefers-reduced-motion` is respected across animations |
| **No WebGL?** | A static card is shown instead of the 3D one |
| **Keyboard and screen readers** | WAI-ARIA tabs, native `<dialog>` elements with Escape to close, descriptive `alt` text on screenshots |
| **Security headers** | `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `X-Frame-Options: SAMEORIGIN` |
| **SEO** | Open Graph image, `sitemap.xml`, `robots.txt` and a custom `404.html` |

<a id="run-locally"></a>

## 🚀 Run locally

Any static server works. Opening `index.html` straight from disk won't load the ES module.

```bash
git clone https://github.com/Arianitxhafa/Arianitxhafa.github.io.git
cd Arianitxhafa.github.io
python -m http.server 5180
# open http://localhost:5180
```

### Deploy

```bash
npx vercel deploy --prod
```

`.vercelignore` keeps the README and `docs/` out of the deployment.

<a id="updating-content"></a>

## ✏️ Updating content

| To change | Do this |
| --- | --- |
| **Add a project** | Copy an `<article class="project card">` block in the Projects panel, add a matching `<template id="details-…">` for its detail page, and put its screenshots in `assets/<project>/` as WebP |
| **Add a certificate or award** | Copy a `.doc` card in the Certificates or Achievements panel and add the image to `assets/certs/` or `assets/awards/` |
| **Update the CV** | Edit `cv.html`, then regenerate `Arianit_Xhafa_CV.pdf` |
| **Bust the cache** | Bump the `?v=` value on `styles.css` / `main.js` in `index.html` after changing them |

## 👤 Author

**Arianit Xhafa**, Computer Science &amp; Engineering student at the University of Mitrovica "Isa Boletini", Kosovo

[![Portfolio](https://img.shields.io/badge/Portfolio-arianitxhafa.vercel.app-3B82F6?style=flat-square&logo=vercel&logoColor=white)](https://arianitxhafa.vercel.app)
[![GitHub](https://img.shields.io/badge/GitHub-Arianitxhafa-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Arianitxhafa)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Arianit_Xhafa-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/arianit-xhafa-910228408)
