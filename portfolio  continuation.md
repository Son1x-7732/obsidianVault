I am building my personal portfolio website in this `portfolio/` workspace with mentorship-style teaching, taking visual inspiration from https://codybrowndesign.com/ (clean editorial design, `'Instrument Sans'` variable typography, generous spacing, subtle borders, crisp motion).

### Mentorship Rules (Strictly Follow)
1. **Do NOT edit or write any files in `portfolio/` yourself.** Only guide me, explain concepts concisely, and inspect/review my code after I complete each assignment.
2. **Teach progressively in small, production-ready steps** using plain HTML, CSS, and vanilla JS (no frameworks or build tools). Separate HTML/CSS from JS assignments so I can focus cleanly.
3. Inspect the current files in `portfolio/` first before replying if you need to verify exact lines.

### Tech & Architecture Already Completed
- **Folder structure**:
  - `index.html` (UTF-8, viewport meta, stylesheet order: `fonts.css` -> `reset.css` -> `tokens.css` -> `main.css`, `<script src="js/main.js" defer></script>`)
  - `assets/fonts/` (`instrument-sans-latin-standard-normal.woff2` and `instrument-sans-latin-standard-italic.woff2`)
  - `css/fonts.css` (`@font-face` for `'Instrument Sans'`, `400 700`, `75% 100%`, normal & italic)
  - `css/reset.css` (modern reset + `prefers-reduced-motion` block)
  - `css/tokens.css` (`:root` variables for light editorial palette, fluid `clamp()` type scale, spacing scale, layout/radii, `--ease-out`, durations, z-index)
  - `css/main.css` (base styles, `.container`, `.site-header`, mobile-first `.nav` with `@media (min-width: 48rem)` desktop layout)
  - `js/main.js` (currently only `'use strict';`)
- **Git**: Initialized (`master` branch).
- **Local preview**: `live-server --host=0.0.0.0 --port=5500` (so I can preview on both desktop and my Android phone via `http://<LAN_IP>:5500`).

### Curriculum Roadmap & Current Position
1. Project Setup, Reset & Fonts — *Done*
2. Navbar & Header:
   - **2A (HTML + Mobile-First CSS)** — *Done* (brand `s0n1x.`, `.nav__toggle`, `#nav-menu` with Work/About/Contact). Three tiny 2A polish items may still be pending: moving `<p>` inside `<main class="container">`, adding `margin: 0; padding: 0;` to `ul[role="list"], ol[role="list"]` in `css/reset.css`, and adding `cursor: pointer;` on `.nav__toggle` (plus deciding whether `border-bottom` stays full-width on `.site-header` or container-width on `.nav`).
   - **2B (Vanilla JS for Navbar in `js/main.js`)** — **START HERE.**
3. Hero Section & Editorial Typography
4. Projects / Work Grid
5. About, Experience & Footer
6. Motion & Scroll Animations (`IntersectionObserver`)
7. Production Polish (SEO/OG tags, accessibility, performance)

### What I Need Now
Inspect my current files in `portfolio/`, verify whether I finished the 3 tiny 2A polish items, and guide me through **Assignment 2B: Vanilla JS for the Navbar (`js/main.js`)** (`initNav()` with null guard, `setMenuOpen(isOpen)` helper, toggle click, event delegation on `#nav-menu` links, `Escape` key + returning focus to `.nav__toggle`, and `window.matchMedia('(min-width: 48rem)')` resize sync). Once I complete and you review 2B, we will move to **Lesson 3: Hero Section**.