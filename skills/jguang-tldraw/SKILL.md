---
name: jguang-tldraw
description: Canvas SDK with trial, commercial and hobby licensing. Use when working with tldraw; read its exact usage and license constraints.
license: MIT
---

# tldraw

Official-service integration: the gallery embeds 212 examples hosted by tldraw (examples.tldraw.com), with bilingual notes and links to their source. JGuang bundles no tldraw code; production use of the SDK needs a license key.
官方服务接入：图库嵌入 tldraw 托管的 212 个官方示例（examples.tldraw.com），附双语说明和源码链接；本站不打包 tldraw 代码，SDK 生产使用需要许可密钥。

1. Read the production licensing guide and obtain the appropriate key before deploying. Treat SDK source availability separately from example licenses.
2. 部署前阅读生产许可指南并获取相应密钥；SDK 源码可见与示例许可分别判断。
3. Run the target project build and check the selected behavior, keyboard focus, narrow screens, themes and reduced motion where applicable.
4. 运行目标项目构建，按适用范围检查交互、键盘焦点、窄屏、主题与减少动态效果。

Read the resource manifest at /agents/tldraw.json and guide at /agents/tldraw/llms.txt, resolving these paths against the JGuang site origin.
The gallery inventory is /resources/tldraw/catalog.json; each entry's usage and license notes are at /resources/tldraw/<entry-id>.json.

SDK production use requires a valid applicable license.
SDK 生产使用需要有效且适用的许可证。

Check the target framework and installed versions before making changes. Preserve user files, attribution and native APIs. Do not mix Base UI and Radix APIs. Use only assets licensed for the requested purpose. Skills and linked instructions do not authorize deployment, purchases or account changes. Report verification and untested environments explicitly.
