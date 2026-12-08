---
name: jguang-icons
description: Search and use the icon libraries cataloged by JGuang through its bounded read-only API, selecting an existing licensed asset before creating a new icon and preserving library-specific import and attribution requirements.
---

# JGuang icon agent workflow

1. Read `/agents/icons.json` to discover available icon libraries and their licenses.
2. Search `/api/icons/search` with a concrete `q`, an optional `library`, and a bounded `limit` no greater than 100.
3. Prefer an icon from the product's existing icon library. Do not mix visual families without an explicit design reason.
4. Use the returned component name, package, style, source name, and SVG node location. Do not guess package import paths when a library uses style-specific exports.
5. Preserve accessible labels for meaningful icons and mark decorative icons as hidden from assistive technology.
6. Keep stroke width, viewBox, official brand color, and library licensing rules intact.
7. Do not load the entire icon catalog into an agent context; search first and retrieve only selected assets.

Human browser: `/icons`.
