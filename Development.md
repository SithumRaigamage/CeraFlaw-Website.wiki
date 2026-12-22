# Development

Needs Node.js 20.19 or later.

```bash
npm install
npm run dev       # http://localhost:5173/CeraFlaw-Website/
npm run build     # type-check and build to dist/
npm run preview   # serve dist/ at http://localhost:4173/CeraFlaw-Website/
```

## Stack

Vite, React 19 and TypeScript · Tailwind CSS 4 · three.js through @react-three/fiber
and @react-three/drei · GSAP ScrollTrigger and Lenis · Archivo variable font
(self-hosted).

## Layout

```text
src/
  App.tsx              page order
  sections/            one file per page section
  three/               3D scenes: TileConveyor, Pipeline, DefectTile, TileParts
  components/          hooks, icons, viewfinder frame, smooth scrolling
  theme/tokens.ts      brand colours and links
public/                team photos, partner logo, brand, screens, textures, og-image
legacy/                the 2024 static site, kept for reference
```

## Accessibility and performance

- `prefers-reduced-motion` stops 3D animation, smooth scrolling and the pinned section.
- Without WebGL, the 3D scenes fall back to product screenshots.
- three.js loads lazily; the first load is about 140 KB of gzipped JS.
- Defect classes and verdicts always pair colour with a shape and a word.

## Branches

Work on a branch, open a pull request into `develop`, then release `develop` into
`main` with a pull request. Pushing to `main` deploys the site.
