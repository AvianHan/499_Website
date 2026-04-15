# 499.io — Official Website

> Production website for **499**, a global decentralized open organization bridging Web3 innovation, capital, and community across 50+ countries.

**Live site:** [499.io](https://499.io)

---

## Overview

This repository contains the complete source code for the 499 global community website — a high-fidelity, performance-first implementation translated directly from Figma design specifications into hand-crafted HTML/CSS/JavaScript.

The site serves as the primary digital presence for 499's global event series (The Scaling Summit, The Hidden, The Realized), speaker network of 850+, and partner ecosystem of 440+ projects across AI, DeSci, RWA, ZK, DePIN, and Layer 2 infrastructure.

---

## Architecture

```
499-website/
├── index.html          # Main website — single-file, zero dependencies
├── admin.html          # Content management system — password-protected
└── README.md
```

**Design philosophy:** zero build toolchain, zero frameworks, zero dependencies. The entire site ships as two static HTML files with inlined CSS and vanilla JavaScript. This decision optimizes for:

- Sub-second cold load on global CDN edge nodes
- Maximum portability — deployable anywhere that serves static files
- Minimal attack surface — no npm supply chain, no runtime vulnerabilities
- Direct maintainability — any developer can open, read, and edit without tooling setup

---

## Features

### Website (`index.html`)

- **Scroll-reveal animations** via `IntersectionObserver` — staggered entrance transitions with directional variants (left, right, up), zero layout shift
- **Responsive navigation** with CSS backdrop-filter frosted glass effect and animated hamburger menu for mobile
- **Partner logo grid** — auto-fetches logos from official company domains via Clearbit CDN with graceful text fallback
- **Dynamic event tabs** — JavaScript-driven tab system rendering three event series (The Scaling / The Hidden / The Realized) from a shared data store
- **Speaker grid** — 50+ speakers rendered from structured data with CSS hover tooltip system and monochrome-to-color photo transition
- **Persistent data layer** — `localStorage` key-value store enables CMS-injected content to survive page reloads without a backend
- **Mobile-first responsive** — fluid typography with `clamp()`, CSS Grid auto-fill columns, breakpoint system at 480px / 900px

### Content Management System (`admin.html`)

- **Password-protected** client-side auth gate
- **Drag-and-drop photo upload** — FileReader API converts local images to base64 data URIs, immediately reflected in the UI
- **File export system** — fetches `index.html`, injects a data bootstrap `<script>` block containing current CMS state, and triggers a browser download — enabling one-click Netlify redeploy without a backend
- **Live partner logo preview** — Clearbit logo API called on domain input with `<img>` error fallback chain
- **Keyboard shortcuts** — `Cmd/Ctrl+S` triggers full save
- **Three-tab event manager** — inline `<table>` editing with add/delete row operations per event series

---

## Design System

Implemented directly from Figma source (`Akasha` design file, node `5-1742`):

| Token | Value |
|-------|-------|
| `--lime` | `#CCFF00` |
| `--blue` | `#6BAFE8` |
| `--lavender` | `#C8BBEF` |
| `--salmon` | `#F0A090` |
| `--black` | `#0A0A0A` |
| Display font | Barlow Condensed 900 |
| Mono font | IBM Plex Mono 400/500 |
| Body font | Barlow 400/500/600 |

Hero section uses CSS `clip-path: polygon()` for the geometric blue accent block. All animations use `cubic-bezier(.22,.61,.36,1)` easing (custom ease-out-expo approximation).

---

## Deployment

Hosted on **Netlify** (CDN edge network), connected to **GoDaddy** DNS via A record (`75.2.60.5`) and CNAME (`www → starlit-raindrop-3f6be3.netlify.app`).

### Deploy via Git push (CI/CD)

```bash
git add .
git commit -m "feat: update speaker roster for HK summit"
git push origin main
# Netlify auto-deploys in ~45 seconds
```

### Deploy via Netlify Drop (manual)

Drag the project folder into [app.netlify.com](https://app.netlify.com) → Project overview.

### DNS Configuration (GoDaddy)

```
A     @    75.2.60.5                              TTL 600
CNAME www  starlit-raindrop-3f6be3.netlify.app   TTL 3600
```

---

## Content Updates

Non-technical team members can update speakers, partners, and events via the CMS:

1. Open `admin.html` locally in any browser (no server required)
2. Login with the team password
3. Edit content — upload speaker photos by drag & drop or URL, manage partner logos, add/remove events
4. **Speakers / Partners:** Click "Save Changes" → go to Deploy tab → click "Export index.html" → drag exported file to Netlify
5. **Events:** Same flow — edits are baked into the exported HTML on download

---

## Local Development

No build step required.

```bash
git clone https://github.com/YOUR_USERNAME/499-website.git
cd 499-website
# Open in browser directly, or use any static server:
npx serve .
# or
python3 -m http.server 8080
```

For CMS export functionality (`admin.html → Export index.html`), both files must be served from the same origin — use the static server approach above rather than opening `admin.html` as a `file://` URL.

---

## Browser Support

| Browser | Version |
|---------|---------|
| Chrome / Edge | 88+ |
| Firefox | 78+ |
| Safari | 14+ |
| Mobile Safari | 14+ |

Requires: `IntersectionObserver`, `CSS Grid`, `backdrop-filter`, `CSS custom properties`, `FileReader API`.

---

## Organization

**499** is one of the earliest decentralized open organizations in the Web3 industry, founded in 2018. With 30+ core members across 10+ countries, 499 operates as a global DAO running co-branded summits, curated stages, and builder networks across the AI × Web3 ecosystem.

- **Twitter / X:** [@499_DAO](https://twitter.com/499_DAO)
- **Website:** [499.io](https://499.io)
- **Community:** [t.me/+lXL_NlgVoZBiMjU9](https://t.me/+lXL_NlgVoZBiMjU9)

---

*Built with vanilla HTML/CSS/JS. No frameworks were harmed in the making of this website.*