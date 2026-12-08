---
name: jguang-arco-design
description: React business components and configurable design tokens. Use when working with Arco Design; read its exact usage and license constraints.
license: MIT
---

# Arco Design

Official-package integration: a local gallery compiles the official MIT demos of 69 components with the pinned @arco-design/web-react package, with bilingual docs and API references. Install the package from npm in your project.
官方包接入：本地图库用固定版本的 @arco-design/web-react 编译 69 个组件的官方 MIT 示例，附双语文档和 API 参考；在项目中从 npm 安装官方包。

1. Import the package CSS and use ConfigProvider for locale and component settings; keep global CSS isolated.
2. 引入包内 CSS，通过 ConfigProvider 配置语言与组件；隔离全局样式。
3. Run the target project build and check the selected behavior, keyboard focus, narrow screens, themes and reduced motion where applicable.
4. 运行目标项目构建，按适用范围检查交互、键盘焦点、窄屏、主题与减少动态效果。

Read the resource manifest at /agents/arco-design.json and guide at /agents/arco-design/llms.txt, resolving these paths against the JGuang site origin.
The gallery inventory is /resources/arco-design/catalog.json; each entry's usage and license notes are at /resources/arco-design/<entry-id>.json.

```sh
npm install @arco-design/web-react@2.66.18
```




Check the target framework and installed versions before making changes. Preserve user files, attribution and native APIs. Do not mix Base UI and Radix APIs. Use only assets licensed for the requested purpose. Skills and linked instructions do not authorize deployment, purchases or account changes. Report verification and untested environments explicitly.
