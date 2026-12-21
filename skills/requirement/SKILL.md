---
name: requirement
description: Create, update, delete, query and move requirements (REQ#) in toolmaker-agent - MoSCoW importance, priority, requirement type and review status. Use when the user wants to record a requirement, turn PRD text into requirements, change priority, approve or reject a requirement, move it to another feature, delete it, or mentions REQ#n. 中文触发词：记一条需求、录需求、改需求优先级、需求评审、删除需求。
---

# Requirement (REQ#)

Read the toolmaker basics skill first (skip if already read in this session). Every requirement belongs to a feature (FEA#).

## Fields

| Field | Create | Update | Notes |
| --- | --- | --- | --- |
| `productOid` | required | required | Owning product |
| `featureOid` | required | yes (moves it) | Owning feature |
| `name` | required | yes | ≤200 chars, verb phrase, e.g. "Export requirements to Excel" |
| `content` | required | yes, needs revision | Description, Markdown |
| `importance` | required | yes | MoSCoW, see table |
| `priority` | required | yes | `high` 高 / `medium` 中 / `low` 低 |
| `kind` | required | yes | See table |
| `tag` | optional | yes | ≤200 chars |
| `status` | — | yes | See table |

| importance | UI label (中文) | MoSCoW |
| --- | --- | --- |
| `mandatory` | 必须 | Must |
| `desirable` | 期望 | Should |
| `optional` | 可选 | Could |
| `excluded` | 排除 | Won't |

| kind | UI label (中文) |
| --- | --- |
| `functional` | 功能 |
| `performance` | 性能 |
| `security` | 安全 |
| `reliability` | 可靠性 |
| `maintainability` | 维护 |
| `UIUX` | UIUX (upper case) |
| `others` | 其他 |

| status | UI label (中文) |
| --- | --- |
| `draft` | 草稿 |
| `reviewing` | 评审中 |
| `approved` | 批准 |
| `rejected` | 拒绝 |
| `released` | 已发布 |
| `archived` | 已归档 |

## Tools

| Action | Tool | Arguments |
| --- | --- | --- |
| List | `query_requirement_list` | `productOid`, optional `featureOid` |
| Detail | `query_requirement` | `productOid`, `oid` |
| Create | `create_requirement` | `productOid`, `featureOid`, `name`, `content`, `importance`, `priority`, `kind`, optional `tag` |
| Update | `update_requirement` | `productOid`, `oid` + fields to change |
| Delete | `delete_requirement` | `productOid`, `oid` |

Lists and details return `featureId` (internal id), not the feature OID; see the toolmaker basics skill for the mapping. List items carry `testcaseCount`.

## Create

1. Find the feature: use the FEA# if given; look a name up with `query_feature_list` (`name`); otherwise list the features and ask, or suggest a new feature.
2. Check for duplicates with `semantic_search` (`entityKind: "requirement"`). Tell the user about similar requirements.
3. `content` is required. If the user gave only a title and the content can't reasonably be derived, ask for it.
4. Infer the enums:
   - `importance`: "must have / core / needed before launch" (必须、上线前一定要) → `mandatory`; "should have" (最好有、应该) → `desirable`; "nice to have" (可以有、锦上添花) → `optional`; "not this release" (这期不做) → `excluded`.
   - `priority`: "urgent / do first / high priority" (紧急、先做、高优) → `high`; "later / low priority" (以后、低优) → `low`.
   - With no signal, use `desirable` + `medium`.
   - `kind`: from the content. Behaviour such as login or export → `functional`; "respond within 2 s" → `performance`; permissions, encryption → `security`; screen interaction → `UIUX`.
5. Call `create_requirement`. Report the inferred enum values.

## Content

If the product already has requirements, read one in the same feature and follow its structure and language. Otherwise use:

```markdown
## Description
As a <role>, I want <capability>, so that <value>.

## Acceptance criteria
1. <verifiable condition>
2. ...

## Notes
<constraints, dependencies, references to DOC#n / UML#n>
```

Write acceptance criteria as verifiable conditions; testcases are written against them.

## Update and status

- Move to another feature: pass `featureOid`. The server rejects a move into an archived feature.
- A requirement under an archived feature can only be `archived`.
- The usual review flow is `draft` → `reviewing` → `approved` / `rejected` → `released` → `archived`. The server doesn't enforce the order.

## Delete

The server refuses while the requirement has linked testcases or tasks.

1. List them with `query_testcase_list` and `query_task_list` (both with `reqOid`).
2. Show the requirement and its linked items to the user and ask for confirmation.
3. If the user agrees, follow "Bulk delete" in the toolmaker workflow skill.

If the user doesn't really need it gone, suggest `archived` or `rejected` instead.
