---
name: beautiful-ui
description: Use Beautiful UI in React projects with native installation, correct API and isolated theme setup.
---

# Beautiful UI

1. Inspect package.json, framework, React version, Tailwind version, aliases and existing components. Preserve user changes.
2. Use the versioned native installation in the resource manifest. Never substitute Base UI or Radix APIs.
3. Install the selected namespaced Registry item. Review the included foundation CSS and preserve upstream license notices.
4. Preserve light/dark themes, focus, keyboard behavior, responsive layouts and reduced motion.
5. Run typecheck, tests and build. Inspect the resulting UI; do not claim verification without running it.

License: MIT. Source: https://github.com/slev12397/beautiful-ui @ 44a274e598395ab61e7c96c26fda2758780253b7.
Paid templates, Studio presets and commercial Central Icons are excluded. Preview demo data is not a backend service.

## Native API boundaries / 原生 API 边界

- Read the component's local bilingual practical guide and actual source parameter reference in `/resources/beautiful-ui/<component>.json` before connecting business data. The generic gallery `variant` prop is ignored by most components; only documented native variants change their visuals. Do not invent universal disabled/loading/error props.
- ApprovalCard submission contains selected option indices, not custom text. ChatComposer messages and StreamingText tokens are scripted/timed demos, not a backend stream. PromptBar onSend passes text only, not attachment or model selections. RecommendationCard and the tables do not expose business persistence callbacks.
- Keep Base UI/Radix APIs separate. Copy the example using the installed Beautiful UI namespace, initialize its own CSS once, and preserve MIT notices. Review `/resources/beautiful-ui/ADAPTATIONS.md` for checked local correctness/safety changes; vendor originals remain unchanged.
- 按实际参数和回调连接后端，不把演示按钮当成已完成的业务接口。确认卡片仅提交选项索引，提示词输入只发送文本；流式回答是本地演示，不提供真实 SSE。更换初始化数据时按使用指南处理实例重置。

## Complete usage examples / 完整用法示例

- Find the real `examples` list in `/resources/beautiful-ui/<component>.json` or `/r/beautiful-ui/examples/index.json`. Install the chosen complete example, not only the native component, when you need its typed data, callbacks and shared helpers. Do not guess Registry paths.
- Native showcase states and JGuang-authored scenarios remain distinct. Example entries pin a valid scenario; the native component API is not expanded with these scenario names. Import the installed preset entry directly and adapt its bundled source where needed.
- Import the independent stylesheet once, initialize Tailwind v4, set html lang before mounting for localized data, and synchronize the html dark class. Preserve both upstream and JGuang-example MIT licenses.
- 完整示例已打包参数化源码、辅助函数、原生组件、CSS 和固定依赖。按详情给出的真实命令安装；示例场景名不是新的原生属性，也不是额外组件数量。不包含真实后端、认证、录屏或保存服务。
