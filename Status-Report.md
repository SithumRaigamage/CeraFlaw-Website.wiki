# Status report

**Date:** 22 December 2026

## Summary

The 3D marketing site has been live since 20 December 2026 (pull request #5). The
build is clean, there are no known vulnerabilities in production dependencies, and
`main` and `develop` are level.

| Check | Result |
|---|---|
| `npm run build` (type check + Vite build) | Passes |
| `npm audit --omit=dev` | 0 vulnerabilities |
| GitHub Pages deploy of `main` | Succeeded |
| Live site and self-hosted font | Both answer 200 |

## Work completed on 22 December 2026

| Pull request | What it did |
|---|---|
| #7 | Stopped tracking two macOS `.DS_Store` files (already in `.gitignore`) |
| #8 | Release: brought `main` level with `develop`; deploy verified |

The merged `redesign-3d` branch was deleted locally.

## Still open

| Item | Owner | Note |
|---|---|---|
| Partner logo permission | Project owner | Written permission to show the Macktiles logo (hero, partner section, footer credit). If it is not given, replace the logo with a text-only credit |
| Team contact emails | Project owner | University addresses are used "for now" in the team section and contact form |
| Plant Pro price | Project owner | $299 per line per month is published "for now" |

## Known, harmless

The build prints a warning that `/CeraFlaw-Website/fonts/archivo-latin-wdth-normal.woff2`
is resolved at runtime. The file is in `public/fonts/` and loads on the live site.
