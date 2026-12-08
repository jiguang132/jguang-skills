---
name: chakra-ui
description: Install and compose native Chakra UI v3 interfaces with Emotion, provider setup and example dependencies. Use when the user selects Chakra UI, not for unrelated JGuang systems or platform shell controls.
---

# Native Chakra UI through JGuang

Install the native npm packages and copy only the selected example's complete
source closure. Resource availability is declared by the JGuang manifest; do not
invent source endpoints or infer installation success from a copied command.

## Match the target project

Inspect React/React DOM, the lockfile, bundler/SSR, existing Chakra major version,
theme and component paths. This resource pins `@chakra-ui/react@3.37.0` and
`@emotion/react@11.14.0`; the independent consumer used React/React DOM 19.2.8.
Do not replace the consumer's React version merely to match a preview. Chakra v2
Provider and color-mode snippets are not interchangeable with v3.

For a minimal application, install the two native packages using the project's
package manager, then wrap native components in
`<ChakraProvider value={defaultSystem}>`. Merge with existing initialization;
preserve user files and ask about overlapping custom provider behavior when needed.

## Preserve actual APIs and dependency closure

Use native Chakra components, compound parts and event-detail callbacks. For
example Select values are arrays and Combobox input text is not its selected value.
Do not map every example name to a `variant` prop or replace native components with
Base UI/Radix controls. Chakra uses Emotion/system recipes, not Tailwind classes as
its implementation contract.

Official npm installation does not copy composition examples. Copy only the chosen
example and its complete relative/`compositions/*` source closure, preserving
copyright notices. `compositions/*` is an upstream workspace alias, not an npm
package; resolve it to the consumer's actual files. Install only dependencies used
by that closure, not every gallery dependency for a simple button.

Rich Text Editor is a composition using Tiptap, not a universal Chakra export. This
resource's candidate aligns Tiptap modules at 3.31.4; do not mix the upstream
3.13/3.14/3.26 versions. Async examples use react-use 17.6.1. The tested Vite 8
react-lorem-ipsum default-export adaptation is narrowly scoped; apply it only after
reproducing that module's export shape, not as a universal bundler workaround.

Use the selected generated example's `sourceFiles`, `dependencies` and
`devDependencies`, not dependencies inferred from its entry file alone. Examples
using react-lorem-ipsum@1.4.10 also need prop-types@15.8.1: the upstream package
does not declare it. Payment input examples need @types/react-payment-inputs@1.1.4;
source using NodeJS timer types needs the documented @types/node development pin.

When `sourceFiles` includes `authored/tiptap-commands.d.ts`, copy it into the
consumer's TypeScript include scope. It imports real extension command types used
by the shared toolbar; do not replace it with any casts or fabricated declarations.
Those imports do not register runtime extensions. Every visible editor control
still needs the corresponding extension in useEditor's `extensions` array. Test
the chosen example independently: compiling a whole gallery can hide missing
types and undeclared runtime dependencies.

## Theme, environment and real services

Native color-mode examples use next-themes 0.4.6 plus the complete color-mode
composition. `LocaleProvider` affects locale-aware controls; it does not translate
business labels. Preserve selected examples that intentionally demonstrate another
locale. Keep gallery Provider/CSS/effects isolated from unrelated design systems.

In iframe or ShadowRoot usage, native EnvironmentProvider must resolve the actual
root. Insert Emotion styles into that document head or shadow root; a parent
document style cache does not style an inner document. Avoid manually flushing a
reused cache during React StrictMode effect cleanup.

JGuang UI preview CSP blocks external requests and its iframe does not grant downloads.
These are preview restrictions, not missing Chakra functionality. Configure the
consumer's own authorized endpoints and distinguish loading, no results and errors.
Do not send private data/files to example APIs or claim that a ready preview proves
a file was saved. Do not relax browser security to conceal a failing demo.

## Verify and retain provenance

Run target-project strict types, production build and actual chosen interactions:
keyboard/focus, both themes, locale, responsive layout and error recovery. A Vite
consumer does not prove Next.js/SSR hydration works; verify the actual framework's
Emotion setup. Report installation only after executed checks, not copied commands.

Chakra React source is pinned at commit
`2e7517745cff2fcde0b8012f136cf99611ff262a`. Preserve repository MIT and compositions
ISC metadata rather than silently relabeling all source. Direct dependencies and
react-icons collections have their own notices. react-payment-inputs has an
original README MIT declaration; retain it alongside the clearly identified JGuang
notice supplement and pinned SPDX terms. The supplement is not an upstream file.
The compositions ISC supplement likewise preserves, rather than replaces, the
repository MIT notice and package ISC metadata. See LICENSE_REVIEW.md for scope;
retain THIRD_PARTY_NOTICES.md and the source/collection notices for the selected
examples. react-icons includes separately licensed collections, including CC BY
and Apache content; its own MIT wrapper license does not replace those terms.
Do not include Chakra Pro or paid templates or infer publishing authorization.
