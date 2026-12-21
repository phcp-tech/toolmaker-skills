---
name: basics
description: Shared rules for the toolmaker-agent MCP tools - OID vs internal id, entity hierarchy, revision locking, reading and patching long text, duplicate checks, delete confirmation and delete guards, error meanings. Read this before calling any toolmaker-agent tool, and whenever the user mentions toolmaker or an ID like PRD#/FEA#/REQ#/UML#/CMP#/TSC#/DEF#/TSK#/DOC#. 中文触发词：toolmaker、产品/特性/需求/用例/缺陷/任务/文档编号。
---

# toolmaker-agent shared rules

toolmaker-agent is a requirements and system-design workbench. Its MCP server exposes 51 tools. This skill holds the rules every entity shares. Fields, enums and procedures for each entity are in its own skill:

| Entity | ID | Tool suffix | Skill |
| --- | --- | --- | --- |
| Product | PRD# | product | `product` |
| Feature | FEA# | feature | `feature` |
| Requirement | REQ# | requirement | `requirement` |
| UML diagram | UML# | uml | `design` |
| Component | CMP# | component | `design` |
| Testcase | TSC# | testcase | `testcase` |
| Defect | DEF# | defect | `defect` |
| Task | TSK# | task | `task` |
| Document | DOC# | document | `document` |
| Cross-entity: traceability, coverage, bulk create, bulk delete | — | — | `workflow` |

Each entity has five tools: `create_<x>`, `update_<x>`, `delete_<x>`, `query_<x>` (one item in full) and `query_<x>_list` (summaries). Documents, components and tasks also have `query_<x>_tree`. Global tools: `query_content`, `patch_content`, `semantic_search`.

The tool schemas carry field descriptions. The entity skills add what the schemas don't: enum tables with the Chinese UI labels, delete guards, and recommended procedures.

## Language

Users may write in English or Chinese. The web UI shows enum values as labels, and Chinese users name them in Chinese (e.g. 评审中, 已归档). Map those labels to the English values with the tables in each entity skill; tools accept only the English values. Write content in the language the user writes in, or the language existing entities in the product use.

## Tool names

These skills use short tool names such as `create_product`. Your agent shows each tool with a prefix for its MCP server, e.g. `mcp__toolmaker-agent__create_product` or `mcp__plugin_toolmaker-skills_toolmaker-agent__create_product` in Claude Code. Use whichever full name your tool list has for the short name.

## Connection

If no toolmaker-agent tools are available, or a call fails to connect, the MCP server is not connected. Tell the user to:

1. Start toolmaker-agent v0.1.6 or later (default port 28080).
2. Register the MCP server, unless the toolmaker plugin already did. The URL is `http://127.0.0.1:28080/agtapi/v2/mcp` (streamable HTTP):
   - Claude Code: `claude mcp add --transport http toolmaker-agent http://127.0.0.1:28080/agtapi/v2/mcp`
   - Codex: `codex mcp add toolmaker-agent --url http://127.0.0.1:28080/agtapi/v2/mcp`
   - Other agents: add a streamable HTTP MCP server with that URL in the agent's own settings.
3. Start a new agent session.

## Hierarchy and links

```
Product PRD
├── Feature FEA ── Requirement REQ (must belong to a feature)
├── UML diagram UML ··· may link to a REQ
├── Component CMP (tree: parentOid)
├── Testcase TSC ··· may link to a REQ
│     └── Defect DEF ··· may link to a TSC
├── Task TSK (tree: parentOid is the parent task) ··· may link to a REQ
└── Document DOC (tree: parentOid is the folder)
```

Every tool except the product tools takes `productOid`.

## OID vs internal id

- The **OID** is the per-product number shown in the UI. "REQ#14" or "OID=14" means pass `14`. Product OIDs are global.
- Responses carry both `id` (internal, from 10001, unique across the database) and `oid`. Tool arguments take only OIDs. Passing an `id` as an OID hits the wrong record or returns record not found.
- Link fields in responses are **internal ids**: `productId`, `featureId`, `reqId`, `testcaseId`, `parentId`. To get the OID, query the matching list, find the item with that `id` and take its `oid`. Example: a requirement returns `featureId: 10060` → the item in `query_feature_list` with `id` 10060 has `oid` 1 → FEA#1.
- Show users prefixed OIDs (REQ#14), never internal ids.

## Choosing the product

1. If the conversation already names a product, use it.
2. If the user gives a product name, find its OID with `query_product_list` (`name` filters by substring).
3. If it is still unclear, list the products and ask. If there is only one product, use it.

Before writing, check that the entity you found matches what the user described.

## Reading

- List tools return no `content`. Call the detail tool for the body and `revision`.
- For long text, read the structure first: `query_content` (`entity`, `productOid`, `oid`, `outline: true`) returns the headings, `revision` and size. Then read one section with `heading`; use a path "A > B" when the heading text is not unique. For a UML diagram's Mermaid source, pass `field: "dsl"`.
- Find similar entities with `semantic_search` (`productOid`, `query`, optional `entityKind`, `topK` default 5). It returns kind, OID, name and score only, and may return archived or deprecated entities - check their status with the detail tool. It fails when the deployment has no semantic search configured; fall back to list tools with name filters.

## Writing

Every write **executes immediately**. There is no confirmation step and no undo.

### Create

1. Check for duplicates with `semantic_search` or the list tools. If a similar entity exists, tell the user and ask whether to create a new one or update the existing one.
2. If a required body field (e.g. a requirement's `content`) is missing and can't reasonably be taken from the conversation, ask the user. Don't invent business content.
3. Infer required enum fields (`kind`, `importance`, ...) from the user's words, using the entity skill's tables.
4. Create tools don't accept `status`. If the user wants a specific status, call `update_<x>` after creating.
5. Before creating 5 or more entities at once, show a plan table (name, key fields, parent) and wait for the user's go-ahead.

### Update

- Pass only the fields you are changing. Omitted fields stay as they are.
- `update_<x>` returns only `{oid}`. Call the detail tool for the new `revision` or the full result.
- An empty string or 0 means "no change", and the call still succeeds. MCP cannot clear a field (e.g. empty a tag or assignee, or unlink a reqOid). When the user wants a field cleared, tell them to do it in the web UI.
- Changing `content` (and `dsl` for UML) requires the current `revision` from a recent detail query or `query_content`. Other fields don't need it.

### Editing long text

- For small changes use `patch_content` instead of sending the whole text:
  - `entity`: product, feature, requirement, testcase, defect, task, document, component, uml.
  - `revision`: the current revision.
  - `ops`: applied in order; if any op fails, nothing is written. Each op is one of:
    - `{kind: "replace", oldStr, newStr}`: `oldStr` must occur exactly once; an empty `newStr` deletes it.
    - `{kind: "replace_section", heading, content}`: replaces the body under a Markdown heading (sub-headings included) and keeps the heading line. Not allowed on `dsl`.
  - It returns the new `revision`, so consecutive patches need no re-query.
  - The result can't be empty.
- To rewrite the whole text, use `update_<x>` with the full `content` and `revision`.

### Version conflicts

An error containing "content has been modified" (or version conflict) means someone else changed the text.

1. Query again for the latest text and `revision`.
2. Re-apply your change on top of the latest text. Never overwrite with your stale copy.
3. If your change conflicts with theirs, stop and show the user the difference.

### Referencing entities in content

Content is Markdown. IDs such as `REQ#5` or `DOC#10` render as links in the UI; `DOC#10 §2.5` links to section 2.5 of that document; `PRD#1 DOC#22` refers to another product. Use this form whenever you mention another entity.

## Deleting

**Confirm every deletion**: list the type, OID and name of each item and wait for the user's explicit yes. Do this every time, even mid-task, even if the user approved a different deletion earlier.

The server refuses to delete an entity that still has active children:

| Deleting | Must first be empty of |
| --- | --- |
| Product | features, defects, tasks, documents, UML diagrams, components, testcases not linked to a requirement |
| Feature | requirements |
| Requirement | linked testcases, linked tasks |
| Testcase | linked defects |
| Task | subtasks |
| Document | child documents |
| Component | child components |

When a delete is refused, list the children blocking it and ask the user how to proceed. Delete children only after the user approves the full list. For bulk deletion, follow "Bulk delete" in the toolmaker workflow skill.

## Common errors

| Error | Meaning | Action |
| --- | --- | --- |
| record not found | Wrong OID or product, or an internal id passed as an OID | Check with the list tools |
| content has been modified | Stale revision | See "Version conflicts" |
| ...oneof... / validation | Invalid enum value or length | Fix with the entity skill's tables |
| cannot delete X: it still has active Y | Delete guard | See "Deleting" |
| cannot archive feature... | The feature still has unarchived requirements | Archive the requirements first |
| free edition allows at most N products | Free edition product limit | Tell the user |
| semantic search isn't configured | No semantic search | Use the list tools |

## Reporting

After writing, report each entity on one line: `REQ#52 Lock account after failed logins — created (kind=functional, revision 1)`. State every enum value you inferred so the user can correct it.
