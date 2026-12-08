---
name: jguang-dicebear
description: Deterministic avatars from reusable styles and seeds. Use when working with DiceBear; read its exact usage and license constraints.
license: MIT
---

# DiceBear

Official-package integration: a local gallery renders all 31 avatar styles with the pinned @dicebear packages, with per-style license notes and original usage examples. Install the packages from npm in your project.
官方包接入：本地图库用固定版本的 @dicebear 包渲染全部 31 种头像风格，附逐个风格的许可说明和原创用法示例；在项目中从 npm 安装官方包。

1. Select a style and inspect its own license, then generate a seeded SVG locally. Store attribution for styles that require it.
2. 先选择风格并核对其许可，再本地生成带种子的 SVG；需要署名的风格要保存署名。
3. Run the target project build and check the selected behavior, keyboard focus, narrow screens, themes and reduced motion where applicable.
4. 运行目标项目构建，按适用范围检查交互、键盘焦点、窄屏、主题与减少动态效果。

Read the resource manifest at /agents/dicebear.json and guide at /agents/dicebear/llms.txt, resolving these paths against the JGuang site origin.
The gallery inventory is /resources/dicebear/catalog.json; each entry's usage and license notes are at /resources/dicebear/<entry-id>.json.

```sh
npm install @dicebear/core@9.4.2 @dicebear/collection@9.4.2
```

The software is MIT; style licenses include CC0, CC BY and artist-specific terms.
软件为 MIT；风格包括 CC0、CC BY 和作者自定义许可。

Check the target framework and installed versions before making changes. Preserve user files, attribution and native APIs. Do not mix Base UI and Radix APIs. Use only assets licensed for the requested purpose. Skills and linked instructions do not authorize deployment, purchases or account changes. Report verification and untested environments explicitly.
