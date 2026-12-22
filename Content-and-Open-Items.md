# Content and open items

## Page sections

Nav · Hero (3D tile conveyor) · Context · How it works (3D pipeline) · Defects (3D
defect tile) · Product · Why · For Sri Lanka · Partner · Pricing · Developers · Team ·
Contact · Footer (order set in `src/App.tsx`). One file each in `src/sections/`.

The contact form opens the visitor's email app (`mailto:`) addressed to the team, so
the site needs no backend.

## Assets copied from the product

When these change in the [CeraFlaw](https://github.com/SithumRaigamage/CeraFlaw)
repository, copy them into `public/` here:

| Asset | From |
|---|---|
| Colour tokens (`src/theme/tokens.ts`) | `frontend/lib/src/theme/app_theme.dart` |
| App mark | `frontend/tool/brand/` |
| Marble texture | `frontend/assets/` |
| Screenshots | `docs/design/previews/` |

## Decisions still pending

- **Partner logo:** confirm written permission from Macksons Tiles Lanka (Macktiles) to
  show their logo (`public/assets/Mactiles-logo.png`, used in `Hero.tsx` and
  `Partner.tsx`). Without it, switch to a text-only credit.
- **Contact emails** and **Plant Pro pricing** are provisional ("for now").
