---
name: jguang-logos
description: Search and use licensed LOGO assets cataloged by JGuang through its bounded read-only API, selecting existing SVG variants for light or dark contexts and preserving per-library, per-asset, and trademark restrictions.
---

# JGuang LOGO agent workflow

1. Read `/agents/logos.json` to discover LOGO libraries, package provenance, and license rules.
2. Search `/api/logos/search` with a concrete `q`, an optional `library`, and a bounded `limit` no greater than 100.
3. Use a returned official asset variant rather than redrawing or approximating a brand mark.
4. Choose a color or monochrome variant appropriate for the background while preserving aspect ratio and required clear space.
5. Inspect the returned license metadata. Some libraries have per-asset licensing and trademark terms that override a collection-level summary.
6. Do not recolor, distort, combine, or imply endorsement unless the relevant brand guidance permits it.
7. Retrieve only selected assets; do not load the full LOGO catalog into context.

SVGLOGO: use `library=svglogo` to search Chinese names, pinyin or initials. Use its returned SVG URL directly rather than inventing `@svglogo/*` React imports. The collection retains original SVG/wordmark files; select only existing light/dark variants. Its software license does not relicense the original graphics or trademarks.

Human browser: `/logos`.
