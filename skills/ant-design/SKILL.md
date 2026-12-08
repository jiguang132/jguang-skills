---
name: ant-design
description: Install and use the Ant Design resource distributed by JGuang, preserving native antd components, ConfigProvider themes, locale and example dependencies. Use for Ant Design interfaces and their integration, not other JGuang UI design systems.
---

# Ant Design through JGuang

Use native `antd@6.6.5`, `@ant-design/icons@6.3.4` and `dayjs@1.11.23`. Inspect the target React/React DOM versions, package manager, existing providers, styling and SSR before merging dependencies. The independent JGuang consumer verified React 19.2.8; other supported peers and framework integrations need host-specific checks. Preserve the existing React version and resolve peer conflicts explicitly.

Configure native `ConfigProvider` with `theme.defaultAlgorithm` or `theme.darkAlgorithm`, and `antd/locale/zh_CN` or `en_US`. Configure dayjs locale separately. Put native `App` inside ConfigProvider and call `App.useApp()` from its descendants when message, notification or modal must inherit context. Static methods outside this tree do not automatically inherit theme or locale.

Install native npm packages; npm does not copy example source into the project. Fetch the chosen JGuang UI component detail and copy all files in the chosen example's `sourceFiles`, preserving relative imports. Install its exact `dependencies`; the resource's base command alone is insufficient for demos using drag-and-drop, virtualization or animation packages. Examples using `motion/react` require the pinned native Motion 13 version; inspect an existing Motion dependency before changing it. The JGuang workspace alias is not an npm installation name for consumers.

Use the chosen component's native API and composition. Machine example names select demos and are not universal `variant` props. Keep source notices and the MIT license; dependency notices can have different licenses, including react-sticky-box's ISC notice. Ant Design Pro is outside this resource.

Use the local bilingual component documentation and its setup guide for initialization, API and examples. Preserve full source types and inherited declarations. Do not replace Ant controls with Base UI, Radix or HeroUI components. In a multi-system gallery keep providers, CSS and demo side effects inside the Ant preview boundary.

Remote upload examples require an application-owned endpoint; JGuang UI previews block outbound upload/form requests. An error preview is not a working backend. Use synthetic fixtures for testing; do not send user files to upstream demonstration endpoints. Honor reduced motion and avoid automatic microphone/camera requests.

Verify strict types, production build, actual styling and the chosen interaction after installation, including keyboard, locale and both themes. With Vite 8, published react-fast-marquee/react-countup CommonJS defaults may need the narrowly scoped interop described by the resource; do not apply that workaround to unrelated modules or every bundler. Framework SSR requires its native Ant style-cache integration and hydration checks. Report installation only after executing the checks.
