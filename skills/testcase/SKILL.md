---
name: testcase
description: Create, update, delete and query testcases (TSC#) in toolmaker-agent, record test results (pass/fail/blocked), and link them to requirements. Use when the user wants testcases written for a requirement, missing tests added, a test marked passed or failed, a testcase deleted, or mentions TSC#n. 中文触发词：写测试用例、补用例、测试通过/失败、删除用例。
---

# Testcase (TSC#)

Read the toolmaker basics skill first (skip if already read in this session). A testcase belongs to a product and may link to one requirement (`reqOid`).

## Fields

| Field | Create | Update | Notes |
| --- | --- | --- | --- |
| `productOid` | required | required | Owning product |
| `name` | required | yes | ≤200 chars, e.g. "Create product - duplicate name check" |
| `content` | required | yes, needs revision | Steps and expected results, Markdown |
| `kind` | required | yes | See table |
| `reqOid` | optional | yes | Requirement it verifies |
| `tag` | optional | yes | ≤200 chars |
| `status` | — | yes | See table |

| kind | UI label (中文) | Use for |
| --- | --- | --- |
| `verificationtest` | 验证测试 | Verifying a requirement's acceptance criteria (default when linked to a requirement) |
| `systemtest` | 系统测试 | End-to-end, cross-module scenarios |
| `moduletest` | 模块测试 | One module or interface |
| `unittest` | 单元测试 | Function or class level |

| status | UI label (中文) |
| --- | --- |
| `initial` | 初始 |
| `reviewing` | 评审中 |
| `testing` | 测试中 |
| `block` | 阻塞 |
| `fail` | 未通过 |
| `pass` | 通过 |

## Tools

| Action | Tool | Arguments |
| --- | --- | --- |
| List | `query_testcase_list` | `productOid`, optional `reqOid` |
| Detail | `query_testcase` | `productOid`, `oid` |
| Create | `create_testcase` | `productOid`, `name`, `content`, `kind`, optional `reqOid`, `tag` |
| Update | `update_testcase` | `productOid`, `oid` + fields to change |
| Delete | `delete_testcase` | `productOid`, `oid` |

Responses carry `reqId` (internal id), not the requirement OID; see the toolmaker basics skill for the mapping.

## Writing testcases from a requirement

1. Read the requirement with `query_requirement` and find its acceptance criteria.
2. Check existing testcases with `query_testcase_list` (`reqOid`) to avoid duplicates.
3. One testcase per scenario: one for the main flow, one for each important error or boundary case.
4. Pair each step with its expected result, written as an observable outcome.
5. Pass `reqOid` when creating; `kind` defaults to `verificationtest`.

## Content template

If the product already has testcases, read one and follow its structure and language. Otherwise use:

```markdown
## Objective
Verify <which acceptance criterion> of REQ#n.

## Preconditions
1. ...

## Test data
| Field | Value |
| --- | --- |

## Steps
1. ...

## Expected results
1. Step 1: ...

## Error and boundary cases
- ...
```

## Recording results

1. Set `status` with `update_testcase`: `pass`, `fail` or `block`. A status-only change needs no revision.
2. On `fail`, ask whether to log a defect. If yes, create it per the toolmaker defect skill with `testcaseOid`.

## Delete

The server refuses while the testcase has linked defects. List them with `query_defect_list` (`testcaseOid`), show the user, and proceed only after confirmation.
