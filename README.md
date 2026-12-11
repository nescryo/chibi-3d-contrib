# Chibi 3D Contrib

3D GitHub contribution graph built with Three.js and Vite, rendering animated WebP and PNG scenes via Playwright and Pillow.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="output/profile-chibi-3d.webp" />
    <source media="(prefers-color-scheme: light)" srcset="output/profile-chibi-3d-light.webp" />
    <img src="output/profile-chibi-3d.webp" alt="Chibi 3D Contribution Graph" width="100%" />
  </picture>
</p>

## Scripts

- `npm run dev` — Start the Vite development server
- `npm run build` — Build the production bundle with Vite
- `npm run fetch` — Fetch GitHub contributions via GraphQL (`USERNAME` and `GITHUB_TOKEN` required)
- `npm run render` — Render preview PNGs, static profile PNGs, and animated WebP outputs
- `npm run render:profile` — Render static profile PNGs and animated WebP outputs (`--profile-only`)
- `npm run render:anim` — Render animated WebP outputs (`--anim-only`)

## Automation

[`.github/workflows/profile-3d.yml`](.github/workflows/profile-3d.yml) runs daily at `18:00` (`TZ: Asia/Jakarta`) and on manual dispatch to fetch contributions, render the profile outputs, and commit updated assets.
