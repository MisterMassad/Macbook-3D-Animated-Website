# MacBook 3D Product Website

A front-end practice project exploring a MacBook product presentation with React, Three.js and GSAP. It combines a video-led hero with an interactive 3D product viewer.

## Stack

React, Vite, React Three Fiber, Drei, Three.js, GSAP, Zustand and Tailwind CSS.

## Current checkout status

The repository is missing `src/components/models/Macbook-14.jsx` and `Macbook-16.jsx`, imported by the viewer. The current checkout cannot complete a production build until the original model components are restored. Existing unused-import lint errors also remain. The supplied GLB assets are present; no replacement model implementation has been invented during cleanup.

## Run after restoring the model components

Use a Node.js version supported by the locked Vite version (Node 24 was used for the cleanup checks).

```bash
npm ci
npm run dev
```

```bash
npm run build
npm run preview
```

The production output is in `dist/`. `npm run lint` runs the existing ESLint configuration.

## Files

| Path | Purpose |
| --- | --- |
| `src/components/Hero.jsx` | Hero section |
| `src/components/ProductViewer.jsx` | Product-viewer interface |
| `src/components/three/` | Models, switching and studio lighting |
| `src/constants/` | Product presentation constants |
| `src/store/` | Viewer state |
| `public/models/` | 3D assets |
| `public/videos/` | Video assets |

This is a visual learning project, not an Apple-affiliated website or a working online store. Product names and supplied assets belong to their respective owners.
