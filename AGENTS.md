# AGENTS.md

Guidance for AI coding agents working in this repository. This repo is published as `phcp-tech/toolmaker-skills`: one plugin (`toolmaker-skills`) in one marketplace (`toolmaker`), for Claude Code, Codex and skills.sh. It contains no code, only skills and manifests.

The repo layout is in the README.

## Rules

- **Skills:** one folder per skill under `skills/`, each with a `SKILL.md` whose frontmatter `name` equals the folder name. `basics` holds the shared rules every other skill reads first. Material loaded only when needed goes in `references/`.
- **Manifests:** the Claude Code plugin and marketplace are in `.claude-plugin/`. The Codex plugin is in `.codex-plugin/plugin.json`, but the Codex marketplace must stay at `.agents/plugins/marketplace.json`: Codex does not read a marketplace file in `.codex-plugin/`.
- **MCP:** `.mcp.json` registers the toolmaker-agent MCP server for both plugins. If the default address changes, also update the READMEs and `skills/basics/SKILL.md`, which show it.
- **Docs:** `README.md` (English) and `README.zh.md` (Chinese) must stay in sync.
- **Skill text is English.** Keep the Chinese trigger words at the end of each `description` and the Chinese UI-label column in enum tables; users write in both languages.
- **Refer to other skills as "the toolmaker <name> skill"**, never by bare name. Short names like `task` or `document` can collide with other installed skills in agents without namespaces.
- **Use short MCP tool names** (`create_product`). The full name depends on the agent and the install method; `skills/basics` explains this.
- **Facts come from the running toolmaker-agent MCP server**, not from memory: tool descriptions, enum values, Chinese UI labels and delete guards. Verify a behaviour with a real tool call before writing it into a skill. When an MCP tool is added, add it to the tool table of its entity skill.
- **Mermaid:** the rules in `skills/design/references/mermaid-dsl.md` target the Mermaid version in toolmaker-agent (13). Render each example again when that version changes. `WH-2099/mermaid-skill` is only recommended to users; don't copy it into this repo.
- **Versions:** keep `version` the same in `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json`. The README states the minimum toolmaker-agent version (currently v0.1.7); update it when a skill depends on a newer backend. To release: bump both versions, run `claude plugin validate .`, then `claude plugin tag .`.
- **Before finishing a change**, run `claude plugin validate .`. It must pass (the missing icon and privacy-URL warnings are known).
- **MCP writes real data.** When you test a skill, ask the owner which product may receive test data. Never delete toolmaker data without the owner's confirmation.
- Do not commit or push unless asked.
