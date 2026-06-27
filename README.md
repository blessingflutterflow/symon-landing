# Symon's Kitchin — Landing Page

Marketing landing page for **Symon's Kitchin**, a South African home-style food delivery marketplace.

*A taste of home — authentic, flavourful, unforgettable. Est. 2015.*

## Stack
- Single-file static site (`index.html`) — no build step
- [GSAP](https://gsap.com/) + ScrollTrigger for motion (served-in dishes, floating hero plate, count-up stats, marquee)
- Fonts: Fraunces (display) + Inter (body) via Google Fonts
- Brand palette pulled from the app: espresso `#1A0A00`, gold `#C8880A`/`#E0A020`, cream `#FAF0DC`

## Assets
Food photography is from the app, cropped clean and upscaled to 2K. Optimized JPGs live in `assets/` (PNG masters are git-ignored).

## Run locally
```bash
python -m http.server 8124
# open http://127.0.0.1:8124
```
