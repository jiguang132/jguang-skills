---
name: jguang-heroui
description: Build React interfaces with the versioned HeroUI v3 npm packages cataloged by JGuang while preserving HeroUI compound APIs, React Aria behavior, Tailwind CSS v4 styles, accessibility, and isolation from other design systems.
---

# HeroUI agent workflow

1. Install the exact package versions declared in the JGuang HeroUI manifest unless the user explicitly requests an upgrade.
2. Import components from `@heroui/react` and import `@heroui/styles` after Tailwind CSS v4 in the main CSS entry.
3. Prefer documented HeroUI compound APIs such as `Card.Header` and `Card.Content`.
4. Preserve React Aria keyboard, focus, labeling, validation, and screen-reader behavior.
5. Prefer HeroUI semantic variants before adding Tailwind overrides.
6. Synchronize HeroUI light and dark appearance with the containing application.
7. Do not reimplement HeroUI components with JGuang, Base UI, or Radix UI adapters, and do not present HeroUI npm packages as editable JGuang UI Registry source.
8. Validate the consuming project after changes.

## Distribution

- Install: `npm install @heroui/react@3.2.2 @heroui/styles@3.2.2`
- Components: `/systems/heroui/components`
- Documentation: `/systems/heroui/docs`
- Machine-readable manifest: `/agents/heroui.json`

HeroUI is an independent Apache-2.0 design system. Preserve its package provenance and license notices.
