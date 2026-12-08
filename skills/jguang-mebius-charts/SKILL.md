---
name: jguang-mebius-charts
description: Install Mebius animated React chart cards with complete source, native Radix controls, anime.js, scoped tokens and verified per-item licensing.
license: MIT
---

# Mebius Charts

1. Inspect the host's React, Tailwind CSS and shadcn configuration. This pinned collection targets React 19 and Tailwind CSS 4. Preserve user files and do not silently upgrade React or replace Base UI with Radix.
2. Read /resources/mebius-charts/getting-started.json, then /resources/mebius-charts/<chart-id>.json. Resolve these paths against the JGuang site origin. All 62 charts have local previews and Registry items: ten use the official MIT versions, 52 use the user-supplied local snapshots and retain Mebius Design terms. Respect each item's actual license; the collection is not wholly MIT. Figma, ZIP and combined archives are excluded. Some missing shared helpers have clearly marked JGuang compatibility implementations.
3. Install a complete namespaced bundle with npx shadcn@latest add {origin}/r/mebius-charts/<chart-id>.json. Its dependencies, source helpers, scoped theme and per-chart license/source notices belong together. Reuse the native Radix API inside the chart, and keep the host's Base UI controls separate.
4. Read actual source-backed props. Supply real data through the documented arrays and controlled callbacks; demo financial figures are not an API, exchange rate or backend service. Numbers in the preview are USD sample data.
5. The original charts use a light card theme. Keep data-charts on cards and menus; never move their variables to :root or substitute the host's tokens. Configure host dark mode without claiming native dark designs. Preserve prefers-reduced-motion, keyboard sliders, focus, resize and animation cleanup.
6. Keep licenses/mebius-charts/<chart-id>.txt and <chart-id>-provenance.md. Run typecheck and build; inspect each selected chart at mobile and desktop sizes and exercise its actual interactions. Skills do not authorize deployment or account changes.

本地包含全部 62 个动画图表的完整安装包与交互预览，其中 10 个为 MIT，52 个保留用户提供源码的原许可，均附官方链接。Figma 未分发。安装后使用 components/mebius-charts、hooks/mebius-charts 和 lib/mebius-charts 下的文件，保留原生 Radix API、独立变量、键盘行为与减少动态效果支持。
