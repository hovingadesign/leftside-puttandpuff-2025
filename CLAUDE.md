# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Static single-page sales landing page for the Putt & Puff Golf Cigar Multi-Tool. No build system - pure HTML/CSS with inline styles.

## Development

**Local preview:** Open `index.html` directly in a browser.

**Deployment:** Cloudflare Pages (static hosting, no build command needed).

## Architecture

Single `index.html` file containing:
- All CSS inline in `<style>` tags (no external stylesheets)
- Responsive images using `srcset` and `sizes` attributes
- Minimal JavaScript (header scroll effect only)

### Image System
Images in `images/` folder with three sizes per image:
- `*-400.webp` - Mobile (400w)
- `*-800.webp` - Tablet (800w)
- `*-1200.webp` - Desktop (1200w)

### Design Tokens (CSS Variables)
```css
--green-deep: #1a3a26    /* Primary dark */
--green-rich: #2d5940    /* Primary medium */
--gold: #d4a745          /* Accent/CTA */
--cream: #f5f3ed         /* Light background */
--charcoal: #1a1a1a      /* Dark background/text */
```

### Typography
- Headlines: Cormorant Garamond (Google Fonts)
- Body: DM Sans (Google Fonts)

## Key URLs

- **Amazon product:** https://www.amazon.com/dp/B0FJGFG4W1
- **GitHub repo:** https://github.com/hovingadesign/leftside-puttandpuff-2025
