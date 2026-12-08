---
name: jguang-astryx
description: Build React 19 interfaces with the pinned Astryx 0.7.1 design system, its native components, CSS and themes. Use for Astryx components, installation, theming and page templates.
---

# Astryx through JGuang

Read the resource manifest `/agents/astryx.json`, the setup guide `/resources/astryx/docs/getting-started`, and the selected component documentation before editing. JGuang is a multi-system platform; Astryx is one independent system, not a replacement for every other resource.

## Compatibility and setup

- Core and all theme packages: **0.7.1** (Beta). CLI: **0.7.1**. React/react-dom >=19. StyleX peer: **0.19.0**. CLI Node >=22.13.
- Inspect the package manager, lockfile, installed React, routing, existing styling and agent instructions. Do not force incompatible peer dependencies or silently upgrade a host React major version.
- Install only the selected system and theme: `npm install @astryxdesign/core@0.7.1 @astryxdesign/theme-neutral@0.7.1 @stylexjs/stylex@0.19.0`.
- Import CSS in this order: `@astryxdesign/core/reset.css`, `@astryxdesign/core/astryx.css`, `@astryxdesign/theme-neutral/theme.css`.
- Import `Theme` from `@astryxdesign/core/theme`, `neutralTheme` from `@astryxdesign/theme-neutral/built`; wrap the app and set mode to light/dark/system as appropriate. Next.js providers belong in a client component. SSR should set the initial HTML mode consistently.
- Ordinary package consumption uses prebuilt CSS/JS, not a new StyleX compiler. A copied example containing `stylex.create` does require a source compilation setup; inspect and explain this before copying it.
- For a complete example, read its `examples` entry in `/resources/astryx/<component>.json`. Its install command and dependencies include any required Heroicons or Lucide package; a core-only command does not install these optional example dependencies. `requiresStylexCompilation` identifies examples that need an appropriate StyleX source build setup.
- Preserve Tailwind layer ordering if the host already uses Tailwind. Do not replace another design system’s CSS tokens indiscriminately.

## Discover native APIs

Use `npx @astryxdesign/cli@0.7.1 component Button`, `component --list`, `docs`, `template --list` and `doctor`.
Use scoped `@astryxdesign/cli`: bare `npx astryx` can resolve an unrelated npm package when the official CLI is not installed.
`npx @astryxdesign/cli@0.7.1 init` writes agent guidance; it does not finish CSS/provider integration. Review existing AGENTS.md / CLAUDE.md and preserve user-authored guidance. Do not run it in the JGuang platform root when onboarding a consumer project.
For local source customization use the native `swizzle` workflow; preserve the MIT license and inspect its output and build needs. Do not clone the full upstream repository or copy the entire JGuang preview gallery into a consumer project.

## Scope and correctness

- Page templates are separate from component examples: browse `/resources/astryx/templates`, read `/resources/astryx/templates/catalog.json`, then the selected `/resources/astryx/templates/<id>` guide (MCP `read_docs` also works). There are 57 page templates; `incident-console`, `messaging-shell` and `table` remain experimental upstream drafts, and `blank` is a minimal scaffold.
- Read each template's dependencies and `requiresStylexCompilation`. Run its pinned `npx @astryxdesign/cli@0.7.1 template <id> <target-path>` in the consumer project only after checking the target files. Never silently overwrite existing work. npm installs dependencies; the CLI copies the template. Neither connects real auth, payments, AI or data services.

- Published Core is the default scope. `lab` is unpublished; charts/vega are canary-only and must not be advertised as installed stable Core components.
- Read each example's actual import path and props. Do not translate APIs to shadcn, Base UI or Radix conventions. Subcomponents, hooks and context providers are not independent visible component cards.
- Chinese messages: `InternationalizationProvider` from `@astryxdesign/core/i18n`, messages from `@astryxdesign/core/locales/zh-CN.generated.js`. Keep API identifiers unchanged.
- Preview media and mock datasets are examples, not production files, an upload backend, live AI, or real destructive actions. Replace `/resource-previews/astryx/` media paths with assets owned by the consumer project.
- Preserve keyboard/focus behavior, accessible labels and reduced motion. Astryx uses modern Popover, CSS anchor positioning and light-dark(); test target browsers explicitly.
- Run type checks, production build and actual selected interactions, including narrow screens and both color modes. Report what was verified and what remains.

MCP is read-only: `get_resource` with resource `astryx`, then `search_components` and `read_docs`. Installation happens in the user's project, not on the MCP server.

## 中文操作要点

先检查项目框架与 React 版本，再阅读开始使用和对应组件文档。一次只接入需要的主题与组件，保留原生 API；不要把复制提示词、执行 init 或看到网页预览等同于安装成功。安装后验证样式、主题、交互与构建。保留 Meta MIT 版权与许可。
