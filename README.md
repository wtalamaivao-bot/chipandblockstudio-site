# Chip & Block Studio website

The live site for chipandblockstudio.com. Static files live in `public/`.

A small Cloudflare Worker serves these files straight from this repo's `main` branch, so pushing a change to `public/` updates the live site within a few minutes (edge cache).
