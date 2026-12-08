---
name: jguang-ant-design-mobile
description: React mobile-web interface components. Use when working with Ant Design Mobile; read its exact usage and license constraints.
license: MIT
---

# Ant Design Mobile

Official-package integration: a local gallery compiles the official MIT demos of 71 components with the pinned antd-mobile package in a phone-width frame, with bilingual docs and API references. Install the package from npm in your project.
官方包接入：本地图库用固定版本的 antd-mobile 在手机宽度画面中编译 71 个组件的官方 MIT 示例，附双语文档和 API 参考；在项目中从 npm 安装官方包。

1. Use antd-mobile exports, CSS variables and ConfigProvider. This is mobile web, not React Native or WeChat components.
2. 使用 antd-mobile 导出、CSS 变量和 ConfigProvider；这是移动网页库，不是原生或微信组件。
3. Run the target project build and check the selected behavior, keyboard focus, narrow screens, themes and reduced motion where applicable.
4. 运行目标项目构建，按适用范围检查交互、键盘焦点、窄屏、主题与减少动态效果。

Read the resource manifest at /agents/ant-design-mobile.json and guide at /agents/ant-design-mobile/llms.txt, resolving these paths against the JGuang site origin.
The gallery inventory is /resources/ant-design-mobile/catalog.json; each entry's usage and license notes are at /resources/ant-design-mobile/<entry-id>.json.

```sh
npm install antd-mobile@5.43.0
```




Check the target framework and installed versions before making changes. Preserve user files, attribution and native APIs. Do not mix Base UI and Radix APIs. Use only assets licensed for the requested purpose. Skills and linked instructions do not authorize deployment, purchases or account changes. Report verification and untested environments explicitly.
