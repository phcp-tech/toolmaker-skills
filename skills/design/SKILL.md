---
name: design
description: System design in toolmaker-agent - create, update, delete and query UML/architecture diagrams under the 4+1 views (Mermaid flowchart, class, sequence, state, architecture, ER and use case diagrams, UML#) and the component tree (solution/system/subsystem/module/submodule/class, CMP#). Use when the user wants a diagram drawn and saved to toolmaker, a diagram added to a view, UML#n changed, components created or restructured, or the component tree shown. 中文触发词：画时序图/类图/架构图/用例图、逻辑视图、组件设计、组件树。
---

# System design: UML diagrams (UML#) and components (CMP#)

Read the toolmaker basics skill first (skip if already read in this session). Both entities belong to a product.

## UML diagrams

A diagram is Mermaid source (`dsl`) filed under one of the 4+1 views, optionally linked to a requirement.

### Fields

| Field | Create | Update | Notes |
| --- | --- | --- | --- |
| `productOid` | required | required | Owning product |
| `view` | required | yes | See table |
| `kind` | required | yes | See table |
| `name` | required | yes | ≤200 chars |
| `dsl` | required | yes, needs revision | Mermaid source |
| `content` | optional | yes, needs revision | Plain-text description of the diagram, not Mermaid |
| `reqOid` | optional | yes | Linked requirement |

`dsl` and `content` share one `revision`. Changing either needs the current revision.

| view | UI label (中文) | Typical diagrams |
| --- | --- | --- |
| `usecaseview` | 用例视图 | Use case diagrams |
| `logicalview` | 逻辑视图 | Class, ER, state diagrams |
| `developmentview` | 开发视图 | Package/module structure, class diagrams |
| `processview` | 运行视图 | Sequence diagrams, flowcharts |
| `deploymentview` | 部署视图 | Architecture diagrams |

Any kind may go under any view. Use the view the user names; otherwise infer it from the table and say which in your report.

| kind | UI label (中文) | First dsl keyword |
| --- | --- | --- |
| `flowchart` | 流程图 | `flowchart TD` (or LR, ...) |
| `classdiagram` | 类图 | `classDiagram` |
| `sequencediagram` | 顺序图 | `sequenceDiagram` |
| `statediagram` | 状态图 | `stateDiagram-v2` |
| `architecturediagram` | 架构图 | `architecture-beta` |
| `erdiagram` | ER 图 | `erDiagram` |
| `usecasediagram` | 用例图 | `usecase-beta` |

The first keyword of `dsl` must match `kind`. Before writing `architecture-beta` or `usecase-beta`, read [references/mermaid-dsl.md](references/mermaid-dsl.md): both syntaxes are easy to get wrong, and the server doesn't validate them - errors show up only when the UI renders the diagram. If the mermaid-usecase-beta-syntax skill is available, read it too for use case diagrams.

### Tools

| Action | Tool | Arguments |
| --- | --- | --- |
| List | `query_uml_list` | `productOid`, optional `view`, `kind` |
| Detail | `query_uml` | `productOid`, `oid` |
| Create | `create_uml` | `productOid`, `view`, `kind`, `name`, `dsl`, optional `content`, `reqOid` |
| Update | `update_uml` | `productOid`, `oid` + fields to change |
| Partial dsl edit | `patch_content` | `entity: "uml"`, `field: "dsl"`, `replace` ops only |
| Delete | `delete_uml` | `productOid`, `oid` |

### Drawing a diagram

1. Gather the material: read the relevant requirements (`query_requirement`), the component tree or code the user points to, so every element in the diagram has a source.
2. Check `query_uml_list` for a diagram with the same name. If one exists, ask whether to update it or create a new one.
3. Write `dsl` with only what the user or the material describes. Labels may use the user's language.
4. Self-check: first keyword matches `kind`; brackets and `end` are balanced; the rules for this kind in the reference file hold.
5. Call `create_uml`. Put one or two sentences on what the diagram shows in `content`; omit it if the user didn't discuss the meaning.

### Updating

- A few lines: `patch_content` (`field: "dsl"`, `replace` op); `oldStr` must occur only once in the source.
- Larger changes: `query_uml` for the latest `dsl` and `revision`, then `update_uml` with the full new `dsl`.
- Changing only name, view, kind or linked requirement needs no revision.

## Components (CMP#)

Components form the product's architecture decomposition tree.

### Fields

| Field | Create | Update | Notes |
| --- | --- | --- | --- |
| `productOid` | required | required | Owning product |
| `name` | required | yes | ≤200 chars |
| `kind` | optional | yes | Level, see table |
| `parentOid` | optional | yes (moves it) | Parent component; omit for top level |
| `content` | optional | yes, needs revision | Responsibilities, Markdown |
| `tag` | optional | yes | ≤100 chars |

| kind | UI label (中文) | Level (outer → inner) |
| --- | --- | --- |
| `solution` | 解决方案 | 1 |
| `system` | 系统 | 2 |
| `subsystem` | 子系统 | 3 |
| `module` | 模块 | 4 |
| `submodule` | 子模块 | 5 |
| `class` | 类 | 6 |

**Level rule**: when both parent and child have a `kind`, the parent's level must be strictly higher than the child's (skipping levels is fine, e.g. a system may contain a module directly). The server rejects violations, including on moves. A component can't move under itself or its own descendants.

### Tools

| Action | Tool | Arguments |
| --- | --- | --- |
| Whole tree | `query_component_tree` | `productOid` |
| One level | `query_component_list` | `productOid`, optional `parentOid` |
| Detail | `query_component` | `productOid`, `oid` |
| Create | `create_component` | `productOid`, `name`, optional `kind`, `parentOid`, `content`, `tag` |
| Update | `update_component` | `productOid`, `oid` + fields to change |
| Delete | `delete_component` | `productOid`, `oid` |

`parentId` in the tree is an internal id; `children` holds child components.

### Building a component tree

1. Look at the current structure with `query_component_tree` and find where to attach.
2. Create top-down: create the parent, take its `oid`, then create the children with `parentOid`.
3. Set `kind` on every component so the level rule holds.
4. For 5 or more components, show the planned tree first and wait for the user's go-ahead.

### Delete

The server refuses while the component has children. List the subtree, confirm with the user, and delete bottom-up (see "Bulk delete" in the toolmaker workflow skill).
