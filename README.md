# toolmaker-skills

Agent skills for managing requirements and system-design data through the toolmaker-agent MCP server. They cover all 51 MCP tools - creating, querying, updating and deleting products, features, requirements, system design (UML diagrams, components), testcases, defects, tasks and documents - plus cross-entity workflows.

The MCP tools provide plain CRUD. These skills add the rules the tools don't state: OID vs internal id, enum values with their UI labels, revision locking, delete guards, recommended content templates and procedures.

Skill text is in English. Each skill's description also carries Chinese trigger words, and the enum tables keep the Chinese UI labels, so the skills work for users writing in either language.

Supported agents: Claude Code, Codex, and any agent that [skills.sh](https://skills.sh) supports.

## Skills

| Skill | ID | Covers |
| --- | --- | --- |
| `basics` | — | Shared rules: tool names, connection, hierarchy, OID mapping, long-text reading/patching, duplicate checks, delete confirmation, error meanings. Every other skill reads it first |
| `product` | PRD# | Products |
| `feature` | FEA# | Features (groups of requirements), archiving rules |
| `requirement` | REQ# | Requirements, MoSCoW importance, priority, content template |
| `design` | UML# / CMP# | Mermaid diagrams under the 4+1 views, component tree and level rules |
| `testcase` | TSC# | Testcases, test results |
| `defect` | DEF# | Defects, status flow |
| `task` | TSK# | Tasks, subtasks, priority computation |
| `document` | DOC# | Document tree, section-by-section reading and editing |
| `workflow` | — | Traceability matrix, coverage check, bulk import, bulk generation, failed test to defect, bulk delete |

In Claude Code the skills appear as `toolmaker-skills:basics`, `toolmaker-skills:product`, and so on.

## Prerequisites

toolmaker-agent v0.1.7 or later is running (default port 28080). Its MCP server is at `http://127.0.0.1:28080/agtapi/v2/mcp`.

## Installation

### Claude Code

```
claude plugin marketplace add phcp-tech/toolmaker-skills
claude plugin install toolmaker-skills@toolmaker
```

The plugin registers the toolmaker-agent MCP server for you. If you registered it by hand before, remove that entry (`claude mcp remove toolmaker-agent`) so the tools are not listed twice. Start a new session and run `/skills` to check that the 10 skills are loaded.

Update:

```
claude plugin marketplace update toolmaker
claude plugin update toolmaker-skills@toolmaker
```

Then start a new session to load the new version.

### Codex

```
codex plugin marketplace add phcp-tech/toolmaker-skills
codex plugin add toolmaker-skills@toolmaker
```

The plugin registers the toolmaker-agent MCP server for you. Start a new session.

Update:

```
codex plugin marketplace upgrade toolmaker
codex plugin remove toolmaker-skills@toolmaker
codex plugin add toolmaker-skills@toolmaker
```

### Other agents (skills.sh)

```
npx skills add phcp-tech/toolmaker-skills
```

The skills CLI detects your agents, copies the skills into the folder each agent reads, and prints every path it wrote. By default it installs into the current project:

| Agent | Folder |
| --- | --- |
| Cursor, Gemini CLI, OpenCode, GitHub Copilot, Cline, Codex and others | `.agents/skills/` (shared) |
| Agents with their own folder, for example Windsurf | `.windsurf/skills/` |

It also writes `skills-lock.json`, which `npx skills update` uses. Common options:

| Option | Effect |
| --- | --- |
| `-g` | Install at user level, for all projects |
| `-a <agent>` | Install for this agent only; repeat for more, for example `-a cursor -a windsurf` |

skills.sh installs the skills only. Register the MCP server in your agent as a streamable HTTP server with the URL above.

Update:

```
npx skills update      # project skills; run it in the project folder
npx skills update -g   # user-level skills
```

`npx skills list` shows the installed skills.

### Recommended companion: mermaid-skill

The `design` skill covers the diagram kinds toolmaker-agent uses. For the full Mermaid 13 syntax and script validation, install [mermaid-skill](https://github.com/WH-2099/mermaid-skill) as well. It is a third-party skill, not included here; install it yourself:

```
# Claude Code
claude plugin marketplace add WH-2099/mermaid-skill
claude plugin install mermaid@mermaid-skill

# other agents
npx skills add WH-2099/mermaid-skill
```

## Usage

Describe the task in plain language. The agent picks the skills by their descriptions. For example:

| You say | Skills used |
| --- | --- |
| Add a requirement under the "Account security" feature of PRD#1: lock the account for 15 minutes after 5 failed logins | requirement |
| Write verification testcases for REQ#12 | testcase |
| Draw a class diagram of the order module in the logical view | design |
| TSC#3 failed, log a defect | workflow, testcase, defect |
| List the requirements in PRD#1 that have no testcases | workflow |
| Replace the "Deployment" section of DOC#10 with the text below | document |
| Delete FEA#5 | basics, feature, workflow |

## Key rules

- **Writes take effect immediately.** MCP has no confirmation step and no undo.
- **Deletions are confirmed first.** The skills list the items to delete and wait for your yes. The server refuses to delete an entity that still has children; the skills delete bottom-up.
- **Bulk creation is planned first.** Before creating 5 or more entities, the skills show a plan and wait for your go-ahead.
- **Editing content needs the revision.** On a version conflict, the skills re-read the latest text and re-apply the change instead of overwriting someone else's edit.
- **MCP cannot clear fields.** An empty string or 0 means "no change". Clear a tag or assignee, or remove a link, in the web UI.
- **Without semantic search**, `semantic_search` fails and the skills fall back to list tools for duplicate checks.

## Layout

```
toolmaker-skills/
├── .claude-plugin/
│   ├── plugin.json                 # Claude Code plugin
│   └── marketplace.json            # Claude Code marketplace
├── .codex-plugin/plugin.json       # Codex plugin
├── .agents/plugins/marketplace.json  # Codex marketplace
├── .mcp.json                       # MCP server registered by both plugins
├── skills/
│   ├── basics/SKILL.md
│   ├── product/SKILL.md
│   ├── feature/SKILL.md
│   ├── requirement/SKILL.md
│   ├── design/
│   │   ├── SKILL.md
│   │   └── references/mermaid-dsl.md   # Mermaid syntax and pitfalls per diagram kind
│   ├── testcase/SKILL.md
│   ├── defect/SKILL.md
│   ├── task/SKILL.md
│   ├── document/SKILL.md
│   └── workflow/SKILL.md
├── AGENTS.md                       # guidance for coding agents editing this repo
├── LICENSE
├── README.md
└── README.zh.md
```
