# 🍽️ Foodiez_World

> *"Crafted Flavours, Delivered to Your Door"*

A **production-ready food delivery web application** built with pure HTML & CSS — no frameworks, no libraries, just clean semantic markup and a precisely crafted design system.

---

## 📖 Table of Contents

- [About the Project](#-about-the-project)
- [Design Theme](#-design-theme--whisky-peat)
- [Color Palette](#-color-palette)
- [Typography](#-typography)
- [Page Sections](#-page-sections)
- [Images](#-images)
- [CSS Concepts Demonstrated](#-css-concepts-demonstrated)
- [File Structure](#-file-structure)
- [How to Run](#-how-to-run)
- [Design Rules](#-design-rules)

---

## 🚀 About the Project

**Foodiez_World** is a premium food delivery landing page designed to feel like a real, live product — not a student exercise.

The goal was to take a basic HTML skeleton and completely transform it into a **high-fidelity, production-grade website** that demonstrates:

- ✅ Advanced CSS selector usage (universal, class, ID, element, attribute)
- ✅ A strict, token-based design system
- ✅ Google Fonts integration
- ✅ Real photography (no placeholder images)
- ✅ Responsive layouts across all screen sizes
- ✅ Subtle micro-interactions and hover states

---

## 🎨 Design Theme — *Whisky Peat*

The entire visual identity is built on the **Whisky Peat** design system — a dark, editorial palette inspired by the world of peated Scotch whisky:

| Inspiration | Visual Language |
|---|---|
| 🖤 Peat-smoke black | Deep, near-black page backgrounds |
| 🪵 Oak barrel brown | Warm mid-tones for borders and captions |
| 🔥 Burnt orange label | The single, commanding call-to-action accent |
| 🍂 Aged cream | Primary text and headlines |

> **Design Philosophy:** Let the dark negative space breathe. Every element earns its place. No noise, no decoration for decoration's sake.

---

## 🎨 Color Palette

```
┌─────────────────────────────────────────────────────────┐
│  Role        │  Hex       │  Usage                      │
├─────────────────────────────────────────────────────────┤
│  Primary     │  #F0E6D1   │  Headlines & core text      │
│  Secondary   │  #A89574   │  Borders, captions, labels  │
│  Tertiary    │  #D17A2C   │  CTA buttons & accents ONLY │
│  Neutral     │  #0F0B08   │  Page foundation (base bg)  │
│  Surface     │  #1A130E   │  Cards, navbar, footer      │
└─────────────────────────────────────────────────────────┘
```

🔑 **The Single-Accent Rule:** `#D17A2C` (Burnt Orange) is reserved for **exactly one interaction type per screen**. It is never mixed with other accent colors.

---

## 🔤 Typography

Two typefaces — both from **Google Fonts** — carry the entire typographic system:

### Playfair Display *(Display & Headings)*
> Elegant, high-contrast serif. Commands attention.

| Scale | Size | Weight | Usage |
|---|---|---|---|
| Display | `5rem` | 700 | Hero heading |
| H1 | `2.4rem` | 600 | Section titles (`.sectiontitle`) |
| H3 | `1.2rem` | 600 | Card titles |

### Lora *(Body & Labels)*
> Warm, readable serif. Perfect for long-form text.

| Scale | Size | Weight | Letter Spacing | Usage |
|---|---|---|---|---|
| Body | `1.02rem` | 400 | normal | Descriptions, paragraphs |
| Label | `0.74rem` | 600 | `0.2em` | Nav links, tags, buttons, form labels |

---

## 📄 Page Sections

```
🔝  Navbar          — Sticky header with brand logo + navigation links
─────────────────────────────────────────────────────────────────────
🦸  Hero            — Bold display heading, tagline, CTA, stat bar
─────────────────────────────────────────────────────────────────────
👋  About Us        — Brand story + 3 feature highlights
─────────────────────────────────────────────────────────────────────
🍕  Best Sellers    — 4-column food card grid with prices & ratings
─────────────────────────────────────────────────────────────────────
🏪  Best Restaurants— 2-column restaurant showcase
─────────────────────────────────────────────────────────────────────
⭐  Top Restaurants — 2-column critics' choice picks
─────────────────────────────────────────────────────────────────────
📬  Contact Form    — Name, Email, Mobile — minimal & clean
─────────────────────────────────────────────────────────────────────
🔗  Footer          — Social links (LinkedIn, Twitter, YouTube, Instagram)
```

---

## 🖼️ Images

All photography is sourced from **Unsplash** at high resolution (`w=600` or `w=800`, `q=80`). Zero placeholder images.

| Card | Subject | Source |
|---|---|---|
| 🍕 Spicy Pepperoni Pizza | Loaded pepperoni pizza | Unsplash |
| 🍛 Chicken Tikka Masala | Creamy Indian curry | Unsplash |
| 🍣 Dragon Sushi Roll | Japanese sushi platter | Unsplash |
| 🍔 Double Smash Cheeseburger | Stacked gourmet burger | Unsplash |
| 🌶️ The Spice Symphony | Restaurant interior ambiance | Unsplash |
| 🇮🇹 La Bella Pizzeria | Rustic Italian kitchen | Unsplash |
| 🎋 Tokyo Zen Sushi | Japanese sushi bar | Unsplash |
| 🥩 Gourmet Burger Joint | Premium burger & fries | Unsplash |

---

## 🧑‍💻 CSS Concepts Demonstrated

This project was built as part of a **CSS Selectors learning module** and showcases:

```css
/* 1. Universal Selector */
* { box-sizing: border-box; }

/* 2. Element Selectors */
body { } h1 { } h2 { } h3 { } article { } footer { } label { }

/* 3. Class Selectors */
.navbar  .navlist  .navitem  .heading  .heropara
.sectiontitle  .btn  .btnlogo  .bestsellers  .about

/* 4. ID Selectors */
#home  #about  #best-sellers  #best-restaurants
#top-restaurants  #contact

/* 5. Descendant / Child Selectors */
#best-sellers > article { }
#contact form { }
footer ul li a { }

/* 6. Pseudo-classes */
.navitem:hover { }
article:hover img { }
.btn:active { }

/* 7. Pseudo-elements */
/* (used in previous iteration — structure preserved) */

/* 8. Attribute Selectors */
input[type="text"] { }
input[type="email"] { }
input[type="tel"] { }

/* 9. CSS Custom Properties (design tokens) */
/* Colors, radii, and spacing codified as comments */
```

---

## 📁 File Structure

```
CSS selectors/
│
├── 📄 index.html       — Full semantic HTML structure
├── 🎨 style.css        — Complete Whisky Peat design system
└── 📘 README.md        — You are here!
```

---

## ▶️ How to Run

No build step. No dependencies. No terminal needed.

```
1. Open the folder: CSS-TAP ACADEMY / CSS-02 / CSS selectors /
2. Double-click index.html
3. Opens directly in your browser ✅
```

> 💡 **Tip:** For the best experience, view in a Chromium-based browser (Chrome / Edge) which fully supports `backdrop-filter` and modern CSS features.

---

## 📐 Design Rules

These are the **do's and don'ts** baked into the Whisky Peat system:

| ✅ DO | ❌ DON'T |
|---|---|
| Use Tertiary (`#D17A2C`) for exactly one action per screen | Mix Tertiary with other accent colors |
| Let the dark neutral carry the composition | Fill every gap with decoration |
| Use negative space as a design feature | Add unnecessary visual noise |
| Keep typography to Playfair Display + Lora | Introduce third typefaces |
| Keep layout flat and structured | Add gradients or glow effects |

---

## 🏗️ Built With

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![Google Fonts](https://img.shields.io/badge/Google_Fonts-4285F4?style=flat&logo=google&logoColor=white)
![Unsplash](https://img.shields.io/badge/Unsplash-000000?style=flat&logo=unsplash&logoColor=white)

---

<div align="center">

🍽️ **Foodiez_World** — *Where every delivery feels like dining out.*

*© 2026 Foodiez_World. All rights reserved.*

</div>
