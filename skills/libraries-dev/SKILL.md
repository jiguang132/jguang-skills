---
name: libraries-dev
description: Use Libraries.dev in React projects with native installation, correct API and isolated theme setup.
---

# Libraries.dev

1. Inspect package.json, framework, React version, Tailwind version, aliases and existing components. Preserve user changes.
2. Use the versioned native installation in the resource manifest. Never substitute Base UI or Radix APIs.
3. Use browser-only Canvas/WebGL effects with SSR guards, offscreen cleanup and static fallbacks. Do not request a microphone without a user gesture.
4. Preserve light/dark themes, focus, keyboard behavior, responsive layouts and reduced motion.
5. Run typecheck, tests and build. Inspect the resulting UI; do not claim verification without running it.

License: MIT. Source: https://github.com/Jakubantalik/Libraries.dev @ 387b049ca8fe97b5d72999b5bf61a19ab1ccff81.
Paid templates, Studio presets and commercial Central Icons are excluded. Preview demo data is not a backend service.

## Native npm examples / 原生 npm 示例

- Read each local bilingual practical guide and source-backed parameter reference before adapting. Copy examples/<package>.tsx and shared.tsx together from /resources/libraries-dev/<package>.json; install the pinned native npm version, not a guessed Registry URL. Example helpers are MIT and not extra component packages.
- Explicitly pass the app's light/dark value where native auto only follows OS preference. Keep browser-only Canvas/WebGL guards, reduced-motion alternatives and cleanup. Image FX needs the pinned three peer dependency and a nonempty image pool for reveal. Regenerate is visual, not an AI generation API.
- Voice level demos never acquire a microphone; a real MediaStream is a separate, consented integration and takes precedence over level. Do not invoke useMicrophone/getUserMedia on mount. MetalText and MetalFx have different APIs; do not pass an unsupported paused prop to MetalText.
- 模拟声音、光球状态、头像和图像重新生成都只是原生视觉状态，不代表真实后端服务。按实际类型使用参数，示例名称不是组件属性。保留原生库 MIT 和 JGuang UI 示例 MIT，排除 Pro Studio、付费预设和商业素材。
