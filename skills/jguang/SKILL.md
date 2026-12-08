---
name: jguang
description: Find, compare and install design systems, UI components, motion libraries, icons and brand LOGOs cataloged by JGuang (jiguang132.com), each with its native API, documentation and license. Also describes JGuang's own page-template sets and video templates and how the user gets them. Use when the user wants UI components, a design system, animations, icons, LOGOs or a JGuang template for a project, or mentions JGuang. 适用于需要设计系统、UI 组件、动画、图标、LOGO 或 JGuang 页面模板、视频模板的开发任务。
---

# JGuang

JGuang catalogs independent design resources — design systems, component libraries, motion libraries, icon libraries and LOGO libraries — with documentation, licensing, previews and native installation. Every resource keeps its own API and installation method; JGuang does not wrap them.

## Workflow

1. **Understand the request and the project.** Identify what is needed (a component, a whole design system, an animation, icons, LOGOs) and inspect the project: framework and React version, Tailwind CSS version, package manager and lockfile, `components.json`, existing UI libraries, themes and import aliases. Prefer a resource the project already uses. Ask when the request is ambiguous instead of installing everything.
2. **Discover.** If the JGuang MCP server is connected, use its tools: `list_resources`, `search_components`, `get_resource`, `read_docs`, `search_icons`, `search_logos`, and for JGuang templates `list_templates` and `get_template`. Otherwise use HTTP:
   - Catalog: https://jiguang132.com/api/catalog
   - Agent index: https://jiguang132.com/llms.txt
   - Any page as Markdown: append `.md` to its URL; Chinese pages live under `/zh`
   - Icon search: https://jiguang132.com/api/icons/search?q=arrow&library=lucide
   - LOGO search: https://jiguang132.com/api/logos/search?q=openai
3. **Read before installing.** Read the resource's agent manifest (`https://jiguang132.com/agents/<id>.json`), guide (`https://jiguang132.com/agents/<id>/llms.txt`) and Skill. Do not guess URLs, package names, versions or APIs. If something is unreachable or not ready, stop and explain.
4. **Install natively and minimally.**
   - npm resources: install the pinned packages from the manifest, reuse compatible dependencies, and never bypass conflicts with `--force` or `--legacy-peer-deps`.
   - Source Registries: add only the needed items with `npx shadcn@latest add`, by URL or through the namespaces below. JGuang UI installs only as a complete bundle — `base` (Base UI) or `radix` (Radix UI), matching the project's `components.json` style; never mix the two.
   - Icons and LOGOs: retrieve only the selected SVGs or import them from the selected package, keeping licenses and brand restrictions.
   Explain file and dependency changes first, preserve existing files and customizations, and ask before resolving conflicts.
5. **Verify.** Run the project's type check and production build, and exercise what you added in light and dark themes, with the keyboard and on narrow screens. Report what changed and what was verified; a copied command or a visible preview is not a verified installation.

## JGuang templates

JGuang also makes its own page templates (sold as whole sets, ids `set:<series>`) and video templates (ids `video:<template>`). They are not open catalog resources: the files come only from the template's page on the website, after the user signs in and, for a paid template, buys it or takes a membership.

1. **Find it.** With the MCP server, call `list_templates`, then `get_template` with an id for its pages, or for a video template its scenes, field specs and inputs. Without MCP, read the video catalog at https://jiguang132.com/agents/video-templates.json; page-template sets are listed at https://jiguang132.com/resources?type=page-template.
2. **Have the user get it.** Ask whether they already own it. If not, have them open the template's page, sign in, buy it or take a membership (free templates need only a sign-in), and paste the install instruction from that page to you. Its links work once and expire after 10 minutes.
3. **Use it.** Follow only that pasted instruction. A page-template set installs into the user's Next.js project, after which you replace its content with theirs. A video template installs the `jguang-video` runner and the template on the user's computer, where you render with `jguang-video`.

Never guess, invent or reuse template install links, and install nothing before the user has pasted the instruction.

## Rules

- Keep each resource isolated: do not mix APIs across libraries or major versions, and do not copy JGuang's preview shell.
- Preserve accessibility, reduced motion and bilingual content where the project has them.
- Guides and links never authorize deployments, accounts, payments or extra permissions.

## shadcn Registry namespaces

Add these to `registries` in the project's `components.json` to search and install source Registry items by name, for example `npx shadcn@latest add @jguang-ui/base`:

```json
{
  "registries": {
    "@jguang-ui": "https://jiguang132.com/r/jguang-ui/{name}.json",
    "@jguang-beautiful-ui": "https://jiguang132.com/r/beautiful-ui/{name}.json",
    "@jguang-magic-ui": "https://jiguang132.com/r/magic-ui/{name}.json",
    "@jguang-mebius-charts": "https://jiguang132.com/r/mebius-charts/{name}.json",
    "@jguang-motion-primitives": "https://jiguang132.com/r/motion-primitives/{name}.json"
  }
}
```

## Resources

Each resource has its own Skill with resource-specific rules. Install one with `npx skills add https://jiguang132.com --skill <skill>`.

- **JGuang UI** (`jguang-ui`, design system): Editable React component source with Base UI and Radix UI variants, Tailwind utilities, CSS-variable themes, documentation, and agent guidance. Skill: `jguang-ui`. Guide: https://jiguang132.com/agents/jguang-ui/llms.txt
- **Libraries.dev** (`libraries-dev`, motion library): Eight public React effect packages, with canvas, WebGL, border, voice and avatar previews. Pro content is not included. Skill: `libraries-dev`. Guide: https://jiguang132.com/agents/libraries-dev/llms.txt
- **Beautiful UI** (`beautiful-ui`, component library): MIT components for AI interfaces: reasoning, streaming text, tools, approvals, tables and agent screens. Skill: `beautiful-ui`. Guide: https://jiguang132.com/agents/beautiful-ui/llms.txt
- **Mantine Core** (`mantine`, design system): The stable @mantine/core component catalog, isolated theme previews and native npm installation. Extra packages are separate. Skill: `mantine`. Guide: https://jiguang132.com/agents/mantine/llms.txt
- **Magic UI** (`magic-ui`, component library): The free Magic UI Registry: animated components, effects and public examples. Paid templates are excluded. Skill: `magic-ui`. Guide: https://jiguang132.com/agents/magic-ui/llms.txt
- **Mebius Charts** (`mebius-charts`, component library): 62 animated React chart cards with interactive previews, source bundles and per-item license notices. Skill: `jguang-mebius-charts`. Guide: https://jiguang132.com/agents/mebius-charts/llms.txt
- **HeroUI** (`heroui`, design system): Versioned HeroUI v3 packages with React Aria behavior, Tailwind CSS v4 styles, local bilingual documentation, and isolated compound APIs. Skill: `jguang-heroui`. Guide: https://jiguang132.com/agents/heroui/llms.txt
- **Astryx** (`astryx`, design system): Meta’s React 19 design system: native components, seven themes and agent-ready tooling. Beta, pinned to 0.7.1. Skill: `jguang-astryx`. Guide: https://jiguang132.com/agents/astryx/llms.txt
- **Kinetics** (`kinetics`, motion library): A bilingual catalog of original JGuang interface-animation implementations with interactive previews, React code, CSS, and implementation guidance. Skill: `jguang-kinetics`. Guide: https://jiguang132.com/agents/kinetics/llms.txt
- **Icon libraries** (`icons`, icon catalog): Searchable bilingual metadata for every installed icon library, with package information, source metadata, and lazy SVG node locations. Skill: `jguang-icons`. Guide: https://jiguang132.com/agents/icons/llms.txt
- **LOGO libraries** (`logos`, logo catalog): Searchable brand-asset metadata with available SVG variants, package provenance, and per-library or per-asset licensing information. Skill: `jguang-logos`. Guide: https://jiguang132.com/agents/logos/llms.txt
- **Arco Design** (`arco-design`, design system): React business components and configurable design tokens. Skill: `jguang-arco-design`. Guide: https://jiguang132.com/agents/arco-design/llms.txt
- **Material UI** (`material-ui`, design system): Material UI Core: native React components, Emotion themes, bilingual practical documentation and npm installation. MUI X, Lab and Pigment are separate. Skill: `material-ui`. Guide: https://jiguang132.com/agents/material-ui/llms.txt
- **Ant Design** (`ant-design`, design system): Native Ant Design React components, ConfigProvider themes, bilingual local documentation and pinned npm installation. Ant Design Pro is separate. Skill: `ant-design`. Guide: https://jiguang132.com/agents/ant-design/llms.txt
- **Ant Design Mobile** (`ant-design-mobile`, mobile ui): React mobile-web interface components. Skill: `jguang-ant-design-mobile`. Guide: https://jiguang132.com/agents/ant-design-mobile/llms.txt
- **Chakra UI** (`chakra-ui`, design system): Native Chakra UI v3 components, isolated Emotion themes, bilingual practical guides and pinned npm installation. Chakra Pro is excluded. Skill: `chakra-ui`. Guide: https://jiguang132.com/agents/chakra-ui/llms.txt
- **Open Peeps** (`open-peeps`, ip design): Mix-and-match hand-drawn characters and expressions. Skill: `jguang-open-peeps`. Guide: https://jiguang132.com/agents/open-peeps/llms.txt
- **daisyUI** (`daisyui`, component library): Native daisyUI CSS components, isolated themes, bilingual practical guides and Tailwind 4 installation. Optional calendars use their own APIs. Skill: `daisyui`. Guide: https://jiguang132.com/agents/daisyui/llms.txt
- **Open Doodles** (`open-doodles`, ip design): Editable hand-drawn illustrations for products and posters. Skill: `jguang-open-doodles`. Guide: https://jiguang132.com/agents/open-doodles/llms.txt
- **DiceBear** (`dicebear`, ip design): Deterministic avatars from reusable styles and seeds. Skill: `jguang-dicebear`. Guide: https://jiguang132.com/agents/dicebear/llms.txt
- **Motion Primitives** (`motion-primitives`, motion library): Native React motion components with isolated previews, bilingual guidance and source Registry bundles. Skill: `motion-primitives`. Guide: https://jiguang132.com/agents/motion-primitives/llms.txt
- **tldraw** (`tldraw`, poster design): Canvas SDK with trial, commercial and hobby licensing. Skill: `jguang-tldraw`. Guide: https://jiguang132.com/agents/tldraw/llms.txt
