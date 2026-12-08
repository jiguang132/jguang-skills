# JGuang Agent Skills & MCP Server

Official public Agent Skills for **[JGuang (jiguang132.com)](https://jiguang132.com)** — giving **Claude Code**, **Codex**, **Cursor**, and **Windsurf** verified access to:

- **22+ UI design systems, React component libraries & motion catalogs** (JGuang UI with separate Base UI & Radix UI bundles, HeroUI v3, Mantine, Ant Design, Chakra UI, daisyUI, Kinetics, Magic UI, and more)
- **35,000+ open-source SVG icons** across 7 libraries ([compare by topic](https://jiguang132.com/icons))
- **7,600+ vector brand & AI model LOGOs** across Lobe Icons, SVGLOGO, and theSVG ([browse categories](https://jiguang132.com/logos))
- **43 bilingual Next.js App Router + Tailwind CSS v4 page templates** ([templates hub](https://jiguang132.com/templates))
- **16 video templates & programmable style packs** ([video templates](https://jiguang132.com/templates/video)) + **[AI video remake studio](https://jiguang132.com/remake)**

## Install Agent Skills

```bash
# Install the main JGuang platform skill (works with Claude Code, Codex, Cursor, Windsurf)
npx skills add jiguang132/jguang-skills --skill jguang

# Or install directly from jiguang132.com Agent Skills Discovery
npx skills add https://jiguang132.com --skill jguang
```

## Connect the Free Read-Only MCP Server (Zero Auth)

```bash
claude mcp add --transport http jguang https://jiguang132.com/mcp
```

- **MCP Endpoint (Streamable HTTP):** `https://jiguang132.com/mcp`
- **Read-Only Tools:** `list_resources`, `get_resource`, `search_components`, `read_docs`, `search_icons`, `search_logos`, `list_templates`, `get_template`
- **Official MCP Registry:** `io.github.jiguang132/jguang` ([registry.modelcontextprotocol.io](https://registry.modelcontextprotocol.io/v0.1/servers?search=jiguang132))
- **Glama MCP Connector:** [glama.ai/mcp/connectors/com.jiguang132/jguang](https://glama.ai/mcp/connectors/com.jiguang132/jguang) (browse tools, quality score, and test online in MCP Inspector)
- **Full Documentation & Markdown Index:** [jiguang132.com/agents](https://jiguang132.com/agents) · [jiguang132.com/llms.txt](https://jiguang132.com/llms.txt) · [For Claude Code](https://jiguang132.com/for/claude-code)

## Included Skills (23)

- [`ant-design`](./skills/ant-design/SKILL.md)
- [`beautiful-ui`](./skills/beautiful-ui/SKILL.md)
- [`chakra-ui`](./skills/chakra-ui/SKILL.md)
- [`daisyui`](./skills/daisyui/SKILL.md)
- [`jguang`](./skills/jguang/SKILL.md)
- [`jguang-ant-design-mobile`](./skills/jguang-ant-design-mobile/SKILL.md)
- [`jguang-arco-design`](./skills/jguang-arco-design/SKILL.md)
- [`jguang-astryx`](./skills/jguang-astryx/SKILL.md)
- [`jguang-dicebear`](./skills/jguang-dicebear/SKILL.md)
- [`jguang-heroui`](./skills/jguang-heroui/SKILL.md)
- [`jguang-icons`](./skills/jguang-icons/SKILL.md)
- [`jguang-kinetics`](./skills/jguang-kinetics/SKILL.md)
- [`jguang-logos`](./skills/jguang-logos/SKILL.md)
- [`jguang-mebius-charts`](./skills/jguang-mebius-charts/SKILL.md)
- [`jguang-open-doodles`](./skills/jguang-open-doodles/SKILL.md)
- [`jguang-open-peeps`](./skills/jguang-open-peeps/SKILL.md)
- [`jguang-tldraw`](./skills/jguang-tldraw/SKILL.md)
- [`jguang-ui`](./skills/jguang-ui/SKILL.md)
- [`libraries-dev`](./skills/libraries-dev/SKILL.md)
- [`magic-ui`](./skills/magic-ui/SKILL.md)
- [`mantine`](./skills/mantine/SKILL.md)
- [`material-ui`](./skills/material-ui/SKILL.md)
- [`motion-primitives`](./skills/motion-primitives/SKILL.md)

## License

Skill instructions in this repository are published under the [MIT License](./LICENSE). Individual upstream component libraries, icons, and brand marks remain subject to their respective licenses and trademark guidelines.
