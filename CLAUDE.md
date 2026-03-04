# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **single-page portfolio website** for How Chow (P.Eng, Engineering Manager & Developer). The entire site is built in a single HTML file with embedded CSS and JavaScript — no build tools, frameworks, or external dependencies required.

**Key features:**
- Animated particle network in hero section
- Typewriter effect cycling through role descriptions
- Reveal animations using Intersection Observer (on-scroll)
- Counter animations for statistics
- Responsive design (mobile-friendly)
- Dark theme with orange (#e8631a) and cyan (#00d4ff) accents

## Viewing & Development

**View locally:**
- Simply open `index.html` in a browser directly, or use a simple HTTP server:
  ```bash
  python3 -m http.server 8000
  # Then visit http://localhost:8000/
  ```

**Edit:**
- All code is in `index.html` — CSS in `<style>` and JavaScript in `<script>` tags
- No build process, no dependencies — just edit and refresh

## HTML Structure

The document is organized in semantic sections matching the nav links:

1. **`<nav>`** – Fixed navigation bar with logo and section links
2. **`#hero`** – Hero section with canvas animation, typewriter, and CTAs
3. **`#stats`** – Stats bar with animated counters
4. **`#identity`** – "Dual Identity" cards (Developer vs Manager modes) with terminal easter egg
5. **`#experience`** – Timeline of career history at Vecima and Vendasta
6. **`#skills`** – Tech stack tags and proficiency bars
7. **`#credentials`** – Education and certifications
8. **`#community`** – Community involvement (HCLS Board)
9. **`#contact`** – Contact information and links
10. **`<footer>`** – Footer text

## CSS Architecture

CSS is organized with section comments in order of appearance:

- **Reset & Custom Properties** – CSS variables for colors, shadows, spacing
- **Nav, Hero, Stats** – Top sections with animations
- **Dual Identity & Timeline** – Card-based and timeline layouts
- **Skills** – Grid layouts for tags and proficiency bars
- **Reveal Animations** – `.rev` and `.stag` classes with intersection observer support
- **Responsive breakpoints** – Primary breakpoint at 760px for grid layouts, 640px for nav

**Key CSS classes:**
- `.rev` – Elements that reveal on scroll (fade-in + slide-up)
- `.stag` – Staggered reveal for child elements with increasing delays
- `.id-card`, `.role`, `.cred` – Card components with hover effects
- `.tag` – Skill tags (`.tech` for technical, `.mgmt` for management)

## JavaScript Functionality

All scripts are in the `<script>` tag at bottom. Key sections:

1. **Particle Network Canvas** (lines 841–914)
   - Renders animated particles in hero background
   - Draws connections between nearby particles
   - Responsive on window resize

2. **Mouse Parallax Tilt** (lines 916–927)
   - Tilts hero content on mouse movement
   - Resets on mouse leave

3. **Typewriter Effect** (lines 929–947)
   - Cycles through phrases array
   - Characters typed at 75ms, deleted at 38ms
   - 2.2s pause between phrases

4. **Intersection Observers** (lines 949–987)
   - `.rev` elements fade in at 12% threshold
   - `.stag` children fade in with staggered delays (0.08s increments)
   - Counter animation for `.count[data-target]` elements
   - Skill bar fills animate on view

## Updating Content

**Update typewriter phrases:** Edit the `phrases` array (line 930)

**Update statistics/counts:**
- Change `.count[data-target="20"]` values in HTML
- Counter auto-animates when section comes into view

**Update skill bars:**
- Change `.bar-fill[data-w="92"]` percentages (0–100)
- Bars animate on scroll

**Update experience/roles:**
- Edit timeline `.co-block` sections
- Maintain date format for consistency
- Keep role descriptions concise for readability

**Update social links:** Modify `.contact-link` hrefs in the contact section

## Design Tokens

**Colors:**
- `--bg`: #07091a (dark background)
- `--bg2`: #0d1126 (secondary background)
- `--bg3`: #111827 (card background)
- `--orange`: #e8631a (primary accent)
- `--cyan`: #00d4ff (secondary accent)
- `--text`: #e8eaf0 (main text)
- `--muted`: #8892b0 (secondary text)

**Spacing & Layout:**
- Max container width: 1100px
- Section padding: 6rem vertical, 2rem horizontal (responsive)
- Grid gaps: 1.5rem (cards), 0.6rem (tags)
- Stagger animation delay increment: 0.08s

## Performance Notes

- Particle count is dynamically scaled: `canvas.width * canvas.height / 14000` (capped at 100)
- Intersection Observer threshold set low (0.12) for early reveal animations
- Canvas is positioned absolutely in hero to avoid layout thrashing
- Particles wrap around canvas edges (no clipping needed)
