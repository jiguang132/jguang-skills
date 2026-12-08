---
name: jguang-ui
description: Build React interfaces with the JGuang UI source distribution, choosing either its Base UI or Radix UI implementation and preserving Tailwind CSS utilities, semantic CSS variables, accessibility, and component APIs.
---

# JGuang UI agent workflow

1. Inspect `components.json` and the installed `components/ui` directory before adding components.
2. Choose one primitive base for the project. Use the Base UI Registry for Base UI projects and the Radix UI Registry for Radix projects; never silently translate one primitive API into the other.
3. Install or reuse the smallest JGuang UI components needed for the requested interface.
4. Compose product-specific interfaces outside `components/ui` so installed primitives remain updateable.
5. Style compositions with Tailwind CSS utility classes and semantic CSS variables. Keep global CSS limited to tokens, base rules, and reusable animations.
6. Preserve `data-slot` attributes, forwarded props, variants, visible focus, keyboard behavior, labels, disabled and invalid states, dark mode, responsive layouts, and reduced motion.
7. Keep JGuang UI examples isolated from HeroUI and Kinetics preview implementations.
8. Run the consuming repository's typecheck, lint, tests, and build after changes.

## Distribution

- Base UI Registry: `/r/jguang-ui/base.json`
- Radix UI Registry: `/r/jguang-ui/radix.json`
- Documentation: `/systems/jguang-ui/docs`
- Machine-readable manifest: `/agents/jguang-ui.json`

JGuang UI includes code and documentation adapted from shadcn/ui under the MIT License. Preserve distributed license and provenance files.
