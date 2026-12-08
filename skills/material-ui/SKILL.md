---
name: material-ui
description: Integrate the JGuang-pinned Material UI Core package in React projects using its native Emotion theme, composition and initialization APIs. Use for Material UI requests, not for MUI X, Lab or Pigment integrations.
---

# Material UI Core through JGuang

Read the resource manifest supplied by the user or the JGuang prompt first. If its integration status is not `ready`, this private draft does not authorize installation or provide a completed integration. Use the provided resource origin; do not invent a JGuang UI Registry address.

## Native installation

Check the host React/React DOM versions, lockfile, existing theme providers, styling engine and SSR setup before changing files. Core is pinned to `@mui/material@9.4.0`, `@emotion/react@11.14.0` and `@emotion/styled@11.14.1`. Only React 19.2.8 has independent consumer evidence in this batch; a peer range is not proof of host compatibility. React 18 and below need `react-is` aligned to the host React version per the native installation guide. Do not conceal peer conflicts with force flags or silently upgrade React.

Use the npm command from the manifest. A component example may directly import Icons/System/Utils: use the exact matching additional dependencies and `sourceFiles` listed for that example in `/resources/material-ui/<family>.json`. npm installs packages only, not the example's local data/helpers. Copy the selected native source closure together, preserving relative imports and licenses. Inspect existing files before choosing a destination; do not overwrite custom implementations. JGuang-authored SSR/baseline fixtures are acceptance code, not new package exports or framework templates.

## Composition and themes

Use native `ThemeProvider`/`createTheme` and choose native `CssBaseline` or `ScopedCssBaseline` according to the host boundary. Read `/resources/material-ui/setup.json` for bilingual initialization guidance and the selected family's local guide for prop owners, callbacks, slots, nullable values and business boundaries. Keep native component/DOM inheritance and conditional generic types; the API metadata tables do not replace source declarations.

Do not substitute Base UI, Radix, HeroUI or Mantine APIs. Example machine keys select demo entries, not universal `variant`/`disabled`/`error` props. In v9 use `slotProps.tooltip.title` for SpeedDialAction's tooltip, not removed `tooltipTitle`. Exclusive ToggleButtonGroup may deselect to null. Pagination starts at 1; TablePagination starts at 0. Core Table does not include DataGrid, and TransferList is a composition rather than a single export.

For CSS-variable SSR, align native script/Provider selectors, default mode and namespaced storage keys; place native InitColorSchemeScript before application content. Preserve the host's framework-specific Emotion cache/hydration strategy. The static SSR fixtures do not verify Next.js cache integration or every CSP/storage policy. Do not install Lab/MUI X/Pigment or force engine swaps as if they were verified Core.

## Acceptance and provenance

Check strict types, production bundling and actual interactions, including narrow layouts, both themes, labels/focus, disabled/read-only/error semantics where native, and reduced-motion behavior. Respect existing user data and routes. Images, simulated submits and loading states are not backend services. When adapting timed demos, release timers/listeners/RAF on unmount rather than relying on CSS to stop JavaScript.

Source: https://github.com/mui/material-ui/tree/809a7717b4c050ba3f69b75300689f07c050a16e · MIT. Preserve notices. Source declarations/demo JSX remain original; local practical guidance is bilingual, not a claim of fully translated upstream documentation.

中文要点：先检查资源是否已接入及目标项目兼容性；按真实 npm 命令安装。npm 不复制示例源码，必须同时保留示例数据／辅助文件闭包。只使用 Material UI Core 原生 API、Emotion 与 Provider，不混用其他库的同名属性；按资源中的双语 setup 与组件指南完成初始化及交互检查。复制提示词或 Skill 不等于安装完成。
