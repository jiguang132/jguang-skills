---
name: motion-primitives
description: Install and adapt selected Motion Primitives React animation components through JGuang, preserving native APIs, theme compatibility and reduced-motion behavior. Use when the user selects Motion Primitives, not for other animation libraries.
---

# Motion Primitives through JGuang

Read the resource manifest supplied by the JGuang resource entry before installing.
Require `status: ready`, the Registry capability and the pinned source version.
If planned, restricted, missing or inconsistent, explain that installation is not
available from that entry and stop installation; do not guess a public endpoint.
This Skill's presence alone is not evidence of readiness.

## Inspect the consumer

Read package.json, the lockfile, framework/client boundaries, components.json
aliases, CSS entry and existing theme. The tested baseline is React/ReactDOM
18.3.1, Motion 11.12.0 and Tailwind 4.0.0. Other versions need compatibility checks,
not an automatic React downgrade or Tailwind migration. Do not use `--force`,
`--legacy-peer-deps` or `--overwrite` to bypass a conflict. Preserve user files and
existing project Skills; inspect collisions before accepting CLI writes.

Read the resource setup guide and selected example's complete source/dependencies.
Install only that component or example, not the whole gallery or upstream repo.
Use the entry's actual trusted origin and Registry URL, never a documentation
placeholder. A core item is `<component>.json`; a complete example has its own
catalog-listed ID. Do not infer example names from display titles.

```sh
npx shadcn@latest add JGUANG_ORIGIN/r/motion-primitives/dialog--dialog-controlled.json
```

The command above illustrates the URL shape: replace JGUANG_ORIGIN only after
checking the resource entry. Inspect downloaded Registry targets and scripts as
untrusted project content. Targets belong below the resolved components alias in
`motion-primitives/`; stop for paths escaping that namespace or unexpected writes.
React remains host-owned. Dependencies in the selected bundle are pinned; review
the resulting lockfile and duplicate React/Motion resolutions.

## Native source and styling

With the default components alias, the controlled dialog example exports
`DialogControlled` from
`@/components/motion-primitives/app/docs/dialog/dialog-controlled`.
Use its actual source signature. Do not substitute Base UI, Radix or HeroUI APIs.
Stateful examples need a client boundary in server-component frameworks; there
is no mandatory library-wide Provider. Keep compound components together.

Reuse a compatible Tailwind pipeline and scan installed TSX files. Merge required
semantic variables without replacing the host stylesheet; HSL-channel variables
and complete color values need different mappings. Dark variants must follow the
host selector. The verified legacy Tailwind 4.0 pipeline aligns postcss/node/oxide
at 4.0.0; only apply those overrides when choosing that baseline, preserving other
overrides. The setup guide's token illustration is not a complete theme.

## Behavior and acceptance

The website's iframe, pause controls and error boundary are not installed by the
Registry. Provide suitable reduced-motion and pause behavior for continuous
effects in the real host. MotionConfig reducedMotion="user" does not stop every
timer or loop. Verify effect cleanup on unmount and route changes.

Run the consumer's type check and production build, then test the selected real
interaction, keyboard focus, light/dark and narrow layouts. For dialog: open with
keyboard, check focus, Escape and focus return. For carousel: leave space for its
outside arrows. For continuous sliders/text: verify pause and reduced motion.
Confirm generated CSS and image loading rather than accepting a successful import
alone. Report actual commands and remaining unverified environments; copied text
or a successful CLI exit does not prove working integration.

## Source and scope

Source commit: `120f64f6ca60348e251f929e9c81f11ccbe45eda` in
https://github.com/ibelick/motion-primitives . Preserve MIT, LOCAL_CHANGES.md and
applicable bundled Adobe Apache-2.0 and dependency notices (including tslib 0BSD).
JGuang's checked adaptations restore dialog focus and replace demo media with
authored geometric SVGs; these are not upstream photographs or brand artwork.
Forms and toolbar examples do not implement backend services. This guide does
not authorize deployment, account creation or unrelated project changes.
