# vividus-skill

An [agentskills.io](https://agentskills.io) skill for the [Vividus](https://vividus.dev) test automation framework. Works in Claude Code, Cursor, Copilot, and 35+ other agent products that consume the open agentskills standard.

The skill teaches your AI agent how to:

- **Bootstrap** a new Vividus project from `vividus-starter` (with the JDK 21 / git-submodule pitfalls handled).
- **Add plugins** correctly via the BOM (`org.vividus:vividus-bom`) — full 47-plugin catalog with a need → plugin map.
- **Author `.story` files** with verbatim, plugin-grounded step phrasings (web, REST, JSON, DB, mobile) and the right syntax: backtick parameters, locator visibility/filter chains, variable scopes, lifecycle hooks, composite steps.
- **Configure** suites/profiles/environments — including the surprising "first-declared-wins-inside-a-tier" precedence and the `-Pvividus.<key>=<v>` CLI form.
- **Run, filter, and debug** tests (`runStories`, `debugStories`, meta-filters, `printSteps`).
- **Read Allure reports** with the standard `file://` blank-page workaround.
- **Diagnose** the most common failure modes (submodule, JDK, backticks vs quotes, locator visibility, parallel-story flakiness, AI-hallucinated step phrasings).

## Install

```bash
# Project-scoped (recommended)
npx skills add bermudas/vividus-skill

# User-scoped (global)
npx skills add bermudas/vividus-skill -g
```

The installer discovers the skill at `vividus/SKILL.md` and links it into your agent's skills directory (e.g. `.claude/skills/vividus/`, `.agents/skills/vividus/`). After installation, your AI agent picks it up automatically when you mention Vividus, `.story` files, `./gradlew runStories`, or related triggers.

### Manual install

If you prefer not to use `npx skills`:

```bash
git clone https://github.com/bermudas/vividus-skill.git
ln -s "$(pwd)/vividus-skill/vividus" ~/.claude/skills/vividus
# or copy: cp -r vividus-skill/vividus ~/.claude/skills/vividus
```

## Layout

```
vividus-skill/
├── README.md              # this file
├── LICENSE                # Apache 2.0
├── skill-spec.md          # the agentskills.io spec this skill targets
└── vividus/               # ← the skill itself (install target)
    ├── SKILL.md           # ~265 lines: orientation + decision tree + core workflows
    ├── references/        # progressive-disclosure deep dives
    │   ├── steps-cheatsheet.md       # exact step phrasings (web/REST/JSON/DB/mobile)
    │   ├── configuration.md          # suites, profiles, environments, batches
    │   ├── plugins.md                # 47-plugin catalog grouped by domain
    │   ├── variables-and-tables.md   # scopes, expressions, ExamplesTable transformers
    │   └── troubleshooting.md        # common pitfalls + fixes
    └── assets/            # copy-able templates
        ├── build.gradle.template
        ├── gradle.properties.template
        ├── configuration.properties.template
        ├── suite.properties.template
        ├── profile.web-chrome.properties.template
        ├── environment.properties.template
        ├── example-web.story
        ├── example-rest.story
        └── example.steps
```

The skill follows the **progressive disclosure** model from the agentskills.io spec:

1. **Tier 1 (always loaded)** — `name` + `description` in SKILL.md frontmatter, ~100 tokens.
2. **Tier 2 (loaded when skill activates)** — full SKILL.md body, under 500 lines.
3. **Tier 3 (loaded on demand)** — `references/` and `assets/`, only when the agent needs them.

This keeps idle context cost low while still giving the agent deep knowledge to draw from.

## What the skill knows

The skill is grounded against the live Vividus project as of skill authoring:

- **Framework version target**: Vividus 0.6.x (BOM `org.vividus:vividus-bom:0.6.16`–`0.6.18` at writing). Bump the BOM in `assets/build.gradle.template` to track newer releases.
- **JDK requirement**: Java 21 (Temurin recommended), per the official starter's CI.
- **Plugin coverage**: all 47 published plugins from `github.com/vividus-framework/vividus`, grouped by domain in `references/plugins.md`.
- **Step phrasings**: copied verbatim from the official docs and `vividus-tests` integration stories. The skill explicitly warns the agent not to invent step wordings — every new phrasing should be grounded against `./gradlew printSteps` output or the docs.

## Sources of truth

If the framework moves and something in the skill drifts, these are authoritative:

- **Docs**: <https://docs.vividus.dev/vividus/latest/>
- **Core repo**: <https://github.com/vividus-framework/vividus>
- **Starter**: <https://github.com/vividus-framework/vividus-starter>
- **Sample tests**: <https://github.com/vividus-framework/vividus-sample-tests>
- **Releases (current BOM version)**: <https://github.com/vividus-framework/vividus/releases>

## Spec compliance

This skill targets the [agentskills.io](https://agentskills.io) open standard as documented in [`skill-spec.md`](./skill-spec.md). It passes every checklist item in that spec:

- Directory name (`vividus`) matches the `name:` field in frontmatter
- `description` is 889 chars (within 1–1024) with explicit trigger phrases, third person
- SKILL.md body is 265 lines (under 500)
- No `dependencies` / `permissions` blocks in frontmatter (would belong in `setup.yaml` if needed)
- No `setup.yaml` shipped — the skill needs no MCP servers at the agent side. (The framework *ships* `vividus-mcp-server`, but it's launched from inside the test project via `./gradlew startMcpServer`, not as an agent-side tool.)
- No hardcoded absolute paths; forward slashes throughout

## License

Apache License 2.0 — same license as the upstream Vividus framework. See [`LICENSE`](./LICENSE).

## Contributing

Issues and PRs welcome. If you spot a step phrasing that doesn't match the current Vividus version, or a property that's been renamed, please open an issue with the docs link or the `./gradlew printSteps` output that contradicts the skill.

## Credits

- The [Vividus framework](https://vividus.dev) by EPAM and contributors.
- The [agentskills.io](https://agentskills.io) open spec by [Octobots](https://skills.sh).
