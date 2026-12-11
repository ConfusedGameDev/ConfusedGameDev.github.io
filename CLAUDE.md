# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Jorge Pedrero's ("ConfusedGameDev") personal site, served by GitHub Pages from `main` at https://confusedgamedev.github.io. It is a static site with no build step, package manager, linter or tests: whatever is committed is what gets served. Pushing to `main` deploys.

To preview locally, serve the repo root over HTTP (e.g. `python3 -m http.server 8000`). Opening files via `file://` breaks the Unity WebGL builds.

`_config.yml` sets a Jekyll theme (`jekyll-theme-cayman`), so GitHub Pages runs the repo through Jekyll. The HTML pages have no front matter, so Jekyll copies them through as-is. Files or folders whose names start with `_` or `.` are not published.

## Layout

The repo holds several independent sites under one domain. Nothing is shared between them.

- **Portfolio (root)**: `index.html` is a single self-contained page: all CSS lives in its one `<style>` block and all behavior in its one `<script>` block at the end. There are no vendor libraries, no build step and no external dependencies apart from Google Fonts. Sections are `main > section[id]` (`#work`, `#about`, `#skills`, `#resume`, `#contact`) and the sticky top nav links to them; the nav highlights the section in view with an IntersectionObserver.
  - Work cards are `<article class="card" data-cat="vr|web|jam">` inside `#grid`. The filter buttons in `.filters` carry `data-filter` values that must match a `data-cat`; the script appends the per-category counts and hides non-matching cards with the `hidden` attribute. Add `class="featured"` to make a card span two columns.
  - A card's `<button class="card-media" data-full="…" data-caption="…">` opens the native `<dialog id="lightbox">` with that image; add `data-video="…mp4"` to play a video instead (`data-full` is then the poster). A `.card-media.static` div is a decorative tile that does not open the lightbox.
  - Images live in `assets/img/portfolio/` as WebP (~1400 px wide, converted with `cwebp`); the original key art for the Kodansha, Tokyo Dome and XR Center titles was downloaded from their official sites. `super-tennis-deluxo.svg` is a hand-drawn placeholder because the live game has no public key art. `portafolio4.mp4` (9 MB, moov atom at the end, so it only plays after a full download) is the Game Boy clip shown in the lightbox.
  - Counters use `data-count`, reveal-on-scroll uses `.reveal` → `.in`, and the hero word rotator is `#rotator`. Everything honors `prefers-reduced-motion`.
  - The contact form (`#contact-form` in `#contact`) posts JSON to Web3Forms (`https://api.web3forms.com/submit`), which emails each message on. Its access key goes in the form's `data-access-key`; the key is public by design. With an empty key the form falls back to a prefilled `mailto:`. A hidden `botcheck` checkbox is the honeypot. The hero's and the Agentic page's "Get in touch" buttons link to `#contact`.
  - The "Liquid glass" block near the end of the `<style>` overrides the surfaces above it (glass panels, the floating pill nav, a fixed colour wallpaper on `body::before`). `agentic/index.html` carries a copy of the same block.
- **Agentic Work (`agentic/index.html`)**: a subpage of the portfolio with a gallery of the browser games published to Vercel. It is self-contained like the root page and copies its design tokens and nav styles instead of sharing a stylesheet, so a visual change to one has to be repeated in the other. Each game is an `<article class="card">` whose `<a class="tile photo">` cover is a 1280×800 WebP screenshot of the live site in `assets/img/agentic/`, captured with headless Chromium. A plain `class="tile"` with `--a`, `--b` and `--ink` set inline draws a CSS cover with `.t-kind` and `.t-name` spans instead, for a game that has no screenshot yet. PeraPera, Super Tennis Deluxo and Claw Island also carry an App Store link. Star Picket Retro is the one card that is not a web game: it is the Game Boy Advance port, and its cover and button download `assets/roms/star-picket-retro.gba`, a copy of `dist/star-picket.gba` from the `ConfusedGameDev/star-picket_Retro` repo that has to be replaced by hand after a rebuild. The root page links here from the nav and from a button in the `#work` header; the "13" in that button, the page's meta description and its stats row (game count and App Store count) must be updated by hand when a game is added.
- **Unity WebGL builds**: `ARTest/` (Unity 2020+ with the Zappar WebAR template), `ARTEST2/` (older UnityLoader build bridged to A-Frame + AR.js marker tracking; a Three.js variant is in `ThreeVersion/`) and `roomy/` (newer Unity build). These are build outputs exported from Unity, so rebuild and replace them instead of hand-editing the minified loader or framework files. Each `index.html` is the Unity template page and can be edited.
  - `roomy/` ships Brotli-compressed files (`*.br`). GitHub Pages does not send `Content-Encoding: br`, so this build only loads if it was exported with Unity's "Decompression Fallback" turned on, or rebuilt with compression disabled. Check this first if roomy fails to load.
- **`PrivacyPolicy/index.html`**: the privacy policy for the PaniniWC2026 mobile app, which carries ads. App store listings link to this URL.
- **`app-ads.txt`**: the AdMob publisher declaration. It has to stay at the root with exactly this name.

## Conventions

Commit messages in history use a `dev- <description>` prefix.
