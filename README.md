# Orbis

**Every layer is a timestamp.**

Orbis is a single-page concept site for an interactive 3D geology explorer, an imagined tool that lets you peel back the Earth's crust and scrub through millions of years of sediment, fossils, and terrain from right inside your browser. This repo is the landing page pitch for that idea, built solo for the **3D Websites Hackathon**.

## What it's about

Orbis is themed around geology and "deep time." The core idea: every layer of rock and sediment is a saved page of Earth's history, and the pitched product would let you explore that history visually, an interactive 3D terrain viewer with a time slider, fossil pins, and field guides for anyone curious about what's under their feet.

## Features

- **Cursor spotlight reveal** — a canvas-generated radial gradient mask follows the mouse on the hero section, revealing a second background image only inside the "spotlight"
- **Smooth video looping** — a custom `FadingVideo` component crops the last 0.2s of each background video and cross-fades the restart, avoiding the usual jump-cut when a `<video>` loops
- **Scroll-triggered reveals** — cards and headings fade and rise into view via `IntersectionObserver` as you scroll
- **Scrollspy navigation** — a floating pill navbar highlights whichever section (Main / Features / Deep Time) is currently in view
- **Character-by-character headline animation** on the closing "Deep Time" section
- **Respects `prefers-reduced-motion`** — animations are disabled for users who've turned that on

## Tech stack

- React 18 (via CDN, no bundler)
- Babel Standalone (in-browser JSX transpilation)
- Tailwind CSS (CDN)
- Fontsource CDN fonts: Inter, Playfair Display, Instrument Serif, Barlow

Everything lives in a single `index.html` file, so there's no build step required.

## Running it locally

Just open `index.html` in a browser. No install, no server needed (though some browsers restrict `fetch`/module behavior on `file://` URLs, so a local static server is a safer bet if anything looks off):

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploying

1. Put `index.html` in a folder (e.g. `orbis/`).
2. **GitHub Pages:** push the folder to a GitHub repo, then in the repo's Settings → Pages, set Source to "Deploy from a branch," branch `main`, folder `/ (root)`.
3. **Netlify:** drag the folder onto [app.netlify.com/drop](https://app.netlify.com/drop).

Either way, the generated URL works on any device, phone or laptop, with no further setup.

## Notes

- All background images and videos are hosted externally (AI-generated assets); an internet connection is required to see them load.
- The "Tech Stack" card in the Features section lists React, Three.js, Next.js, and WebGL as the pitched product's stack, that's describing the imagined full app, not this landing page itself, which doesn't use Three.js or WebGL.

## Credit

Built solo for the 3D Websites Hackathon.
