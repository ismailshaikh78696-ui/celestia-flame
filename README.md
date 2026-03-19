# 🔥 Celestia Flame — Mediterranean Fine Dining Website

A luxury, single-page restaurant website for **Celestia Flame**, a fictional three-Michelin-star Mediterranean fine dining restaurant in Monaco. Built with pure HTML, CSS, and vanilla JavaScript — no build tools required.

---

## ✨ Features

- **3D Hero Animation** — Interactive Three.js scene with a toroidal knot, orbiting spheres, and particle field that reacts to mouse movement
- **Custom Cursor** — Gold dot + ring cursor that expands on hover
- **Smooth Scroll Reveal** — Elements animate in as you scroll via IntersectionObserver
- **Sticky Navigation** — Navbar becomes frosted glass on scroll
- **Signature Dishes Grid** — 3-column card grid with hover overlays, descriptions, and prices
- **Masonry-style Gallery** — 6-item CSS Grid layout with hover captions
- **Testimonial Carousel** — Draggable/button-controlled carousel of guest reviews
- **Reservation Form** — Inline reservation section with confirmation feedback
- **Live Chat Widget** — Keyword-based chatbot with typing indicator and quick replies
- **Fully Responsive** — Mobile-friendly layouts via CSS Grid and media queries

---

## 🛠 Tech Stack

| Technology | Usage |
|---|---|
| HTML5 | Semantic markup |
| CSS3 | Custom properties, Grid, Flexbox, animations |
| Vanilla JavaScript | DOM manipulation, IntersectionObserver, event handling |
| [Three.js r128](https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js) | Hero 3D scene |
| [Google Fonts](https://fonts.google.com/) | Cormorant Garamond + Jost |

No frameworks. No build step. Just open the file.

---

## 🚀 Getting Started

### Option 1 — Open directly
```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/celestia-flame.git

# Open in browser
open celestia-flame.html
```

### Option 2 — Live Server (recommended for development)
```bash
# Using VS Code Live Server extension, or:
npx serve .
# Then visit http://localhost:3000
```

---

## 📁 Project Structure

```
celestia-flame/
├── celestia-flame.html   # All-in-one HTML/CSS/JS source
├── README.md             # This file
└── .gitignore            # Git ignore rules
```

> All styles and scripts are embedded inside `celestia-flame.html` for zero-dependency portability.

---

## 🎨 Design Tokens

| Token | Value | Usage |
|---|---|---|
| `--bg` | `#0e0e0e` | Page background |
| `--gold` | `#c9a46c` | Primary accent |
| `--gold-light` | `#e2c491` | Hover/highlight |
| `--orange` | `#e07a3f` | Secondary accent |
| `--ivory` | `#f6f2ea` | Primary text |

---

## 📸 Sections

1. **Hero** — Full-viewport 3D canvas with headline and CTAs
2. **About** — Two-column layout with restaurant story and stats
3. **Signature Dishes** — 6-card hover grid
4. **Gallery** — Asymmetric CSS Grid photo gallery
5. **Guest Reviews** — Testimonial carousel with navigation
6. **Reservation** — Booking form with date, time, and party size
7. **Chat** — Floating chatbot widget

---

## 🌐 Deployment

This is a static site — deploy anywhere:

- **GitHub Pages**: Push to `main`, enable Pages in repo Settings → Pages → `/ (root)`
- **Netlify**: Drag & drop the folder at [netlify.com/drop](https://netlify.com/drop)
- **Vercel**: `vercel --prod` from the project folder

---

## 📄 License

MIT — free to use, modify, and distribute.

---

> *"Where the Mediterranean meets the art of fire."*
