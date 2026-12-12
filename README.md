# Living ASCII Portrait

An interactive React + Vite web experience that turns any uploaded photo into an animated, music-reactive ASCII portrait.

## Features

- **Image Upload Interface:** Click to choose or drag-and-drop any image (`JPG`, `PNG`, `WebP`, etc.), with a floating **Change photo** button to swap images anytime.
- **Music on Upload:** Background audio ([bgm.mp3](src/assets/bgm.mp3)) starts automatically as soon as an image is uploaded and drives subtle Web Audio API beat-reactive motion.
- **Living ASCII Canvas:** Renders the uploaded image onto a high-DPI 2D canvas with unsharp masking, vignette focus, particle scatter reveal, GSAP 3D float/shimmer loops, and desktop cursor parallax/ripples.
- **Interactive Surprises:** Pointer movement spawns floating pink hearts, and clicking anywhere on the portrait stage triggers a 5-second **love u** splash + cat-with-tulips overlay.

## Project Structure

```text
├── index.html
├── package.json
├── vite.config.js
└── src/
    ├── App.jsx
    ├── main.jsx
    ├── styles.css
    ├── assets/
    │   ├── bgm.mp3
    │   ├── cat-tulips.png
    │   └── pink-heart.png
    └── components/
        ├── AsciiPortraitCanvas.jsx
        ├── EyeSurpriseOverlay.jsx
        └── FlyingHeartsCanvas.jsx
```

## Getting Started

Install dependencies and run the development server:

```bash
npm install
npm run dev
```

Build for production or preview the production bundle:

```bash
npm run build
npm run preview
```
