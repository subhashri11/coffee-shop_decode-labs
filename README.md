# Brew Haven — Coffee Shop Landing Page

## Project Overview
Brew Haven is a premium, single-page landing site built for a high-end coffee shop concept. It was designed to feel like a real specialty café's website — warm, elegant, and detail-oriented — while remaining a pure HTML5 + CSS3 build with no JavaScript or CSS frameworks. Built as a front-end/UI-UX portfolio piece.

## Features
- Sticky, blurred-glass navigation bar with animated underline hover states
- Pure-CSS responsive mobile menu (checkbox + label technique, no JavaScript)
- Full-screen hero section with gradient overlay and animated scroll cue
- Two-column About section with an image badge and three feature cards
- Categorized Menu section (Coffee / Tea / Desserts) using a responsive card grid
- Featured Drinks section with "Best Seller" badges
- Customer testimonial cards with star ratings and avatar placeholders
- Responsive, asymmetric photo gallery grid with hover-zoom
- Contact section with a glassmorphism-style form and business details
- Footer with logo, description, and social icons
- Fully responsive across desktop, tablet, and mobile breakpoints
- Accessible: visible keyboard focus states and `prefers-reduced-motion` support

## Technologies Used
- **HTML5** — semantic markup (`header`, `nav`, `section`, `article`, `footer`)
- **CSS3** — Flexbox, CSS Grid, custom properties, transitions/animations, glassmorphism (`backdrop-filter`)
- **Google Fonts** — Playfair Display (headings) & Poppins (body)
- No JavaScript, no Bootstrap, no Tailwind, no build tools

## Folder Structure
```
coffee-shop/
├── index.html      # Page markup, organized into commented sections
├── style.css       # All styling, organized into numbered commented sections
└── README.md       # This file
```

## How to Run the Project
1. Download or clone the project folder.
2. Open `index.html` directly in any modern web browser (Chrome, Firefox, Edge, Safari).
3. No build step, server, or dependencies are required — it's a static site.

> Tip: For the best live-reloading experience during editing, you can open the folder in VS Code and use the "Live Server" extension, though this is optional.

## Screenshots
_Add screenshots of the live page here once deployed or captured locally:_

| Section | Screenshot |
|---|---|
| Hero | `screenshots/hero.png` |
| About | `screenshots/about.png` |
| Menu | `screenshots/menu.png` |
| Gallery | `screenshots/gallery.png` |
| Contact | `screenshots/contact.png` |

## Future Improvements
- Add JavaScript-powered menu category filtering (Coffee / Tea / Desserts tabs)
- Add a lightbox for the gallery images
- Connect the contact form to a real backend or email service
- Add scroll-triggered fade-in animations
- Add a dark-mode toggle
- Replace Unsplash placeholder photography with original café photography
