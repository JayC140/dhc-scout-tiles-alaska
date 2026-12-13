# dhc-scout-tiles-alaska

Generated Divide Scout map tiles for Alaska (its own repo because Alaska alone is about 9 times Texas in map tiles,
too many files to share a server). Don't edit by hand.

- Tiles go under `public/ak/`, built by the `draw-planner` pipeline (see its `docs/OPERATIONS.md`).
- Served by the Cloudflare Worker `dhc-scout-tiles-alaska` (static assets only, CORS open, one-day cache).
