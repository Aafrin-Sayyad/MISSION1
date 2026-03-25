# 🖥️ Prodesk IT — Digital Agency Landing Page

🌐 **Live Demo:** https://prodesk-it-mission1.netlify.app

A professional **Level 2** landing page built with raw HTML, CSS (Flexbox + Grid), and vanilla JavaScript.

## 📁 Project Structure

```
prodesk-it/
├── index.html          ← Main HTML file
├── css/
│   └── style.css       ← All styles (variables, layout, responsive)
├── js/
│   └── main.js         ← Dark mode, navbar, scroll reveal, form
├── assets/
│   ├── images/         ← Add your images here
│   └── icons/          ← Add your custom icons here
├── .vscode/
│   ├── settings.json   ← VS Code editor settings
│   └── extensions.json ← Recommended extensions
└── README.md
├── screenshot.png
├── Promps.md
```

## 🚀 How to Run

1. Open the `prodesk-it/` folder in **VS Code**
2. Install the **Live Server** extension (it will be suggested automatically)
3. Right-click `index.html` → **"Open with Live Server"**
4. Visit `http://127.0.0.1:5500` in your browser

## ✅ Features (Level 2 Complete)

| Feature | Implementation |
|---|---|
| Sticky Navbar | `position: fixed` + scroll event adds `.scrolled` class |
| Dark/Light Mode | `data-theme` on `<html>` + CSS variables |
| Micro-interactions | `transform` + `transition` on hover for cards & buttons |
| Hamburger Menu | JS toggles `.open` class, CSS animates the X |
| Scroll Reveal | `IntersectionObserver` adds `.visible` class |
| Responsive Grid | CSS Grid `repeat(3,1fr)` → 2 → 1 col via `@media` |
| Animations | CSS `@keyframes` for hero entrance, blobs, underline |

## 🎨 Tech Stack

| Technology | Usage |
|---|---|
| HTML5 | Semantic structure |
| CSS3 | Flexbox, Grid, Variables, Animations |
| Vanilla JS | DOM manipulation, Scroll events |
| Google Fonts | Syne (headings) + DM Sans (body) |

## 📐 Key CSS Concepts Used

- `position: fixed` — sticky navbar
- `display: grid` with `repeat(3, 1fr)` — service cards
- CSS custom properties (`--accent`, `--bg`) — theming
- `@media` queries — responsive breakpoints (900px, 768px, 480px)
- `backdrop-filter: blur()` — frosted glass navbar
- CSS `::before` pseudo-element — card top border animation
- `clamp()` — fluid typography
- `IntersectionObserver` API — scroll-triggered reveals
## Project Screenshot

![MISSION1](screenshot.png)
