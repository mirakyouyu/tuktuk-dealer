# CLAUDE.md - AI Assistant Guide for TukTuk Dealer

## Project Overview

TukTuk Japan dealer website — a static e-commerce/informational site for a Japanese tuk-tuk vehicle sales company. Built with pure HTML5, CSS3, and vanilla JavaScript. No frameworks, no build system, no backend.

## Repository Structure

```
tuktuk-dealer/
├── css/
│   └── style.css          # Single stylesheet (~1500 lines), CSS custom properties, BEM naming
├── js/
│   └── main.js            # Single JS file (~150 lines), all client-side interactivity
├── index.html             # Homepage — hero, features, product lineup, stats
├── about.html             # Company profile, mission, vision, history
├── services.html          # Service offerings (sales, rental, kitchen car, etc.)
├── contact.html           # Contact/inquiry form
├── faq.html               # FAQ with accordion UI
├── access.html            # Company location with Google Maps embed
└── privacy.html           # Privacy policy
```

## Tech Stack

- **HTML5** with Japanese lang (`lang="ja"`, UTF-8)
- **CSS3** — custom properties, Grid, Flexbox, animations, backdrop-filter
- **Vanilla JavaScript** (ES6+) — no libraries or frameworks
- **Google Fonts** — Noto Sans JP (weights: 300, 400, 500, 700, 900)
- **Google Maps Embed API** (access.html)
- No npm, no bundler, no preprocessor

## Development Workflow

### Running Locally

Serve files with any static file server. No build step required.

```sh
# Python
python3 -m http.server 8000

# Node.js (npx)
npx serve .
```

### Testing

No automated tests exist. All testing is manual — open pages in browser and verify across breakpoints.

### Deployment

Deploy all files as-is to any static hosting provider (GitHub Pages, Netlify, Vercel, traditional web server). No compilation or build artifacts needed.

## Key Conventions

### HTML

- All pages share the same navigation header and footer structure
- Navigation links use relative paths (e.g., `about.html`, `contact.html`)
- Line break control classes: `.br-pc` for desktop-only line breaks
- Emojis used inline for visual icons instead of icon libraries
- Each page includes the same `<head>` boilerplate (Google Fonts, style.css, viewport meta)

### CSS (`css/style.css`)

- **Design tokens** via CSS custom properties at `:root`:
  - `--primary: #ff6b35` (orange)
  - `--primary-dark: #e55a2b`
  - `--secondary: #1a1a2e` (navy)
  - `--accent: #f7931e`
  - `--gold: #ffd700`
  - `--dark: #0f0f1a`
  - `--light: #ffffff`
- **BEM-inspired** class naming: `.feature-card`, `.product-item`, `.contact-wrapper`
- **Mobile-first** responsive design with three breakpoints:
  - `1024px` — tablet (grid adjustments)
  - `768px` — mobile (single-column, hamburger nav)
  - `375px` — small phones (compact sizing)
- Units: `rem` for spacing, `vw`/`vh` for hero sections
- Animations defined with `@keyframes`, transitions on interactive elements

### JavaScript (`js/main.js`)

- All code runs after `window.addEventListener('load', ...)`
- Features: loading screen, custom cursor (desktop), sticky header with blur, hamburger menu, scroll-reveal animations, counter animation, smooth scrolling, parallax hero, FAQ accordion
- DOM queries via `document.querySelector` / `querySelectorAll`
- No module system — single script loaded at end of `<body>`

## Important Notes for AI Assistants

- **Language**: All user-facing content is in Japanese. Preserve Japanese text when editing.
- **No build tools**: Do not introduce package.json, bundlers, or preprocessors unless explicitly requested.
- **Single files**: There is one CSS file and one JS file shared across all pages. Changes affect every page.
- **No `.gitignore`**: The repository has no gitignore. Avoid adding generated files or dependencies.
- **External images**: Hero background uses an Unsplash URL. Other images are referenced via external URLs.
- **Responsive testing**: Any layout change must be verified against the three CSS breakpoints (1024px, 768px, 375px).
- **Consistency**: All HTML pages follow the same structural pattern (header, main content, footer). Keep this consistent when adding new pages.
