---
name: defect
description: Log, update, assign, close, delete and query defects (DEF#) in toolmaker-agent - bugs, requirement issues, design issues - optionally linked to the testcase that found them. Use when the user wants to file a bug, log a defect, close a fixed issue, assign a defect, list open defects, or mentions DEF#n. 中文触发词：提 bug、登记缺陷、关闭缺陷、指派缺陷、未关闭的缺陷。
---

# Defect (DEF#)

Read the toolmaker basics skill first (skip if already read in this session). A defect belongs to a product and may link to the testcase that found it (`testcaseOid`).

## Fields

| Field | Create | Update | Notes |
| --- | --- | --- | --- |
| `productOid` | required | required | Owning product |
| `name` | required | yes | ≤200 chars; describe the symptom, e.g. "Excel export garbles non-ASCII file names" |
| `content` | required | yes, needs revision | Symptom, reproduction, analysis, Markdown |
| `kind` | required | yes | See table |
| `testcaseOid` | optional | yes | Testcase that found it |
| `assignee` | optional | yes | Free-text name, ≤50 chars, not checked against any user list |
| `tag` | optional | yes | ≤200 chars, comma-separated |
| `status` | — | yes | See table |

| kind | UI label (中文) | Use for |
| --- | --- | --- |
| `bug` | 缺陷 | Implementation doesn't match the requirement (most common) |
| `requirementissue` | 需求问题 | The requirement itself is missing, contradictory or unclear |
| `designissue` | 设计问题 | The architecture or design is wrong |
| `duplicate` | 重复 | Duplicate of an existing defect |
| `question` | 疑问 | Not yet confirmed to be a defect |

Existing data may contain legacy values not in this table (e.g. "Defect"). Write only the values above.

| status | UI label (中文) |
| --- | --- |
| `initial` | 初始 |
| `reviewing` | 评审中 |
| `fixing` | 修复中 |
| `testing` | 测试中 |
| `closed` | 已关闭 |

Setting `closed` records the close time; moving back to any other status clears it.

## Tools

| Action | Tool | Arguments |
| --- | --- | --- |
| List | `query_defect_list` | `productOid`, optional `testcaseOid` |
| Detail | `query_defect` | `productOid`, `oid` |
| Create | `create_defect` | `productOid`, `name`, `content`, `kind`, optional `testcaseOid`, `assignee`, `tag` |
| Update | `update_defect` | `productOid`, `oid` + fields to change |
| Delete | `delete_defect` | `productOid`, `oid` |

The list can't filter by status. For "open defects", fetch the full list and filter `status != closed` yourself.

## Logging a defect

1. Check for duplicates with `semantic_search` (`entityKind: "defect"`). Tell the user about similar defects.
2. Collect the symptom, reproduction steps, and expected vs actual behaviour from the conversation. Put error messages or logs verbatim in a code block.
3. Pass `testcaseOid` when a testcase found it.
4. Call `create_defect`.

## Content template

Follow the language the user writes in.

```markdown
## Symptom
<what the user sees; error text in a code block>

## Steps to reproduce
1. ...

## Expected / actual
- Expected: ...
- Actual: ...

## Environment
<version, OS, configuration>

## Root cause
<when known>

## Fix
<when known>
```

After the fix, fill in root cause and fix with `patch_content` (`replace_section`) instead of rewriting the whole text.

## Status flow

The usual flow is `initial` → `reviewing` → `fixing` → `testing` → `closed`. The server doesn't enforce the order. When the user says "it's fixed", ask whether it moves to `testing` (awaiting verification) or straight to `closed`.
