---
name: magic-ui
description: Use Magic UI in React projects with native installation, correct API and isolated theme setup.
---

# Magic UI

1. Inspect package.json, framework, React version, Tailwind version, aliases and existing components. Preserve user changes.
2. Use the versioned native installation in the resource manifest. Never substitute Base UI or Radix APIs.
3. Install the selected namespaced Registry item. Review the included foundation CSS and preserve upstream license notices.
4. Preserve light/dark themes, focus, keyboard behavior, responsive layouts and reduced motion.
5. Run typecheck, tests and build. Inspect the resulting UI; do not claim verification without running it.

License: MIT. Source: https://github.com/magicuidesign/magicui @ cdb348cb4c72a9b54b554d8617801e479fbc8714.
Paid templates, Studio presets and commercial Central Icons are excluded. Preview demo data is not a backend service.

## Complete examples / 完整示例

- A core component item is not an entire demo. Use the `examples` array in `/resources/magic-ui/<component>.json` or `/r/magic-ui/examples/index.json` to find the exact bundled demo command; never guess an example name. Each bundle includes native support UI, utilities, dependent effects and pinned dependencies. Helpers are not additional components.
- Initialize Tailwind v4 semantic CSS variables and the dark variant. Reuse the existing next-themes ThemeProvider; do not add a competing provider. Next Link demos require Next.js, while the native component API stays independent.
- Read the source-generated parameter reference, preserving discriminated unions and never exclusions. Review online-media requirements. Example forms and mock data are not an authentication/backend implementation.
- 组件安装与完整示例安装不同；按组件详情的 examples 清单选择真实命令，不猜测路径。保留原生 Provider、联合类型、主题与许可证，安装后实际检查类型、构建和交互。

## Practical native guidance / 实用原生指南

- Read the bilingual practical guide in /resources/magic-ui/<component>.json before installing. Prop explanations are extracted from all actual example JSX and grouped by imported module and owner. terminal.tsx TypingAnimation is not the standalone typing-animation.tsx API. Example keys select bundled entry points, not universal variant props.
- Preserve MagicCard's gradient/orb discriminated union, actual AnimatedBeam DOM refs, and native timing units. Do not mix CoolMode options with ConfettiButton options. The TweetCard browser gallery uses ClientTweetCard; the async server API needs a compatible server runtime.
- Canvas/WebGL and external image/video/tweet failures need real fallback paths. Honor reduced motion, mount only when relevant, and verify timers/RAF/observers/listeners are released on unmount. CSS-only pauses are not evidence that a graphics engine stopped. Never inject remote tweet text as raw HTML.
- 本地实用指南及示例标签已适配中文；上游详细参考与演示文本仍保留原文。动画终端不执行命令，光束不传输数据，图像特效不提供 AI 生成服务，庆祝动画不证明业务成功。使用完整示例的真实命令并保留 MIT 来源。
