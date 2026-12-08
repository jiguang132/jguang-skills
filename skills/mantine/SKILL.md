---
name: mantine
description: Use Mantine Core in React projects with native installation, correct API and isolated theme setup.
---

# Mantine Core

1. Inspect package.json, framework, React version, Tailwind version, aliases and existing components. Preserve user changes.
2. Use the versioned native installation in the resource manifest. Never substitute Base UI or Radix APIs.
3. Import @mantine/core/styles.css once and wrap the application in MantineProvider. This resource covers @mantine/core only; dates/charts/forms need separate packages.
4. Preserve light/dark themes, focus, keyboard behavior, responsive layouts and reduced motion.
5. Run typecheck, tests and build. Inspect the resulting UI; do not claim verification without running it.

License: MIT. Source: https://github.com/mantinedev/mantine @ f0e2bc6d28b0f0b8aaefb5b859937bf77f539df7.
Paid templates, Studio presets and commercial Central Icons are excluded. Preview demo data is not a backend service.

## Native Core guidance / 原生 Core 指南

- Read /resources/mantine/<component>.json and its local bilingual practical guide for purpose, actual prop owners, controlled callback types and business boundaries. Copy the documented examples/<component>.tsx if useful; install the pinned official npm packages. Do not copy vendor internals as standalone engines.
- The example's variant/theme props belong to its host, not to every Mantine component. Use only the scenarios listed in the resource catalog; preserve native compound children, stores, controlled values and nullable selection/file callbacks. Source references retain shared Box/Input/ColorSlider types and explicit external inheritance.
- Import native styles once and retain MantineProvider.forceColorScheme. Keep website controls separate from this native preview runtime. For a standalone removable Pill, expose and label its removal control; compound PillsInput follows its own native keyboard behavior. Provide exits for FocusTrap and keep loading reset controls outside their overlay.
- 本地实用指南已适配中英文；上游详细正文与类型注释仍保留英文，不宣称全文翻译。示例状态只是本地演示，没有上传、后端保存或自动校验服务。仅覆盖 Core；日期、图表和表单扩展包需要另行评估安装。保留固定源码来源与 MIT 许可。

## Peer compatibility guard / 兼容性检查

Mantine Core 9.7.1 requires React and React DOM ^19.2.0 plus @mantine/hooks 9.7.1. Verify these peers before installing. Never use --force/--legacy-peer-deps to hide a mismatch or silently upgrade the host React major version. Explain impact and obtain the project owner's decision first. Enable native theme.respectReducedMotion and synchronize forceColorScheme. React 18 不满足当前固定版本要求；先说明兼容冲突和升级影响，不强行安装或擅自升级宿主。
