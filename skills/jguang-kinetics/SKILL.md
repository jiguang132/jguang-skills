---
name: jguang-kinetics
description: Add interface motion using JGuang's original Kinetics catalog implementations, with deliberate interaction states, performant transforms, reduced-motion fallbacks, bilingual examples, and strict upstream provenance boundaries.
---

# Kinetics agent workflow

1. Search the Kinetics catalog and choose the smallest motion pattern that communicates the requested state or relationship.
2. Start from the local JGuang React and CSS example, not from restricted upstream implementation source.
3. Keep animation parameters explicit: trigger, duration, easing or spring values, transform origin, interruption behavior, and exit behavior.
4. Prefer transform and opacity animation. Avoid layout thrashing and continuously running off-screen animation.
5. Preserve keyboard interaction, visible focus, touch behavior, light and dark appearance, and a useful `prefers-reduced-motion` fallback.
6. Keep motion components isolated from JGuang and HeroUI primitive implementations. Compose them around a system component instead of replacing that component's accessibility behavior.
7. Validate interaction cleanup, repeated triggers, unmounting, and reduced-motion behavior.

## Catalog

- Overview: `/systems/kinetics`
- Interactive catalog: `/systems/kinetics/components`
- Machine-readable manifest: `/agents/kinetics.json`

Kinetics and transitions.dev are factual behavior references only. Redistribute only the original JGuang implementations and retain the provenance notice.
