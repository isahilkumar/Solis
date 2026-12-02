# Solis — Adaptive Circadian Desk Lighting

A responsive, static product landing page built with **HTML5** and **CSS3** (zero JavaScript) for **Solis Series 02**, a fictional architectural desk lamp brand.

**Repository:** [isahilkumar/Solis](https://github.com/isahilkumar/Solis)

---

## Features & Sections

- **Sticky Navigation Bar**: Translucent sticky header (`position: sticky`) with 5 anchor links (`Features`, `Light`, `Craft`, `Reviews`, `Reserve`) that wrap cleanly on mobile viewports.
- **Hero Showcase**: Editorial layout pairing `Fraunces` display typography and key metrics (`98.4 CRI`, `2200K–5600K`, `5 Years`) with a custom inline SVG hardware illustration.
- **Press Strip**: Publication recognition bar (`Wallpaper*`, `Dezeen`, `Core77`, `MONOCLE`, `Design Milk`).
- **Engineered Features (`#features`)**: Responsive 3-column CSS Grid highlighting *Circadian Sync*, *Zero-Glare Optics*, and *Tactile Brass Dial*.
- **Circadian Spectrum Preview (`#rhythm`)**: Pure-CSS interactive lighting mode switcher (`5600K`, `4000K`, `2200K`) powered by `<input type="radio">` and `:checked` selectors—no JavaScript required.
- **Craft & Material Ledger (`#about`)**: High-contrast specification card alongside editorial craft pillars (*Modular Core*, *Zero Plastic Housing*).
- **Ratings & Reviews Marquee (`#testimonials`)**: Verified studio rating summary (`4.9 / 5.0`) paired with a `<marquee>` horizontal stream of 5 studio review cards.
- **Reservation CTA (`#contact`) & Footer**: Batch 04 early-access form and multi-column footer with placeholder contact and social links.

---

## Tech Stack & Layout Highlights

- **HTML5 & CSS3 only** — no frameworks, build tools, or JavaScript dependencies.
- **Consistent Theme Palette**: Centralized CSS custom properties (`#faf7f2` alabaster, `#f2ece1` soft sand, `#181c1a` deep slate, `#c86d44` terracotta brass).
- **Responsive Design**: Built with CSS Grid, Flexbox, fluid `clamp()` heading sizes, and breakpoints at `960px` and `640px`.
- **Layout Integrity**: Global `box-sizing: border-box`, `overflow-x: clip` (preserving sticky header behaviour), and `scroll-margin-top` for anchored section navigation.

---

## Project Structure

```text
.
├── index.html   # Semantic HTML5 landing page markup & inline SVGs
├── styles.css   # CSS3 variables, layout rules, and responsive breakpoints
└── README.md    # Project overview and usage instructions
```

---

## Running Locally

Because this is a static HTML/CSS site, you can either open `index.html` directly in your browser or serve the folder over HTTP:

```bash
# Using Node.js (npx serve)
npx serve .

# Or using Python 3
python -m http.server 8080
```
