---
name: task
description: Create, split into subtasks, update, assign, move through statuses, delete and query tasks (TSK#) in toolmaker-agent; priority is computed from importance and urgency, and tasks may link to a requirement. Use when the user wants a task created, a requirement broken into development tasks, a task started or finished, a task assigned, the task tree shown, or mentions TSK#n. 中文触发词：建任务、拆任务、任务开始/完成、指派任务、任务树。
---

# Task (TSK#)

Read the toolmaker basics skill first (skip if already read in this session). A task belongs to a product, may link to one requirement (`reqOid`), and may be a subtask of another task (`parentOid`).

## Fields

| Field | Create | Update | Notes |
| --- | --- | --- | --- |
| `productOid` | required | required | Owning product |
| `name` | required | yes | ≤200 chars, verb phrase |
| `content` | required | yes, needs revision | Task description, Markdown |
| `kind` | required | yes | See table |
| `importance` | optional | yes | `high` / `medium` / `low` (重要性) |
| `emergency` | optional | yes | Urgency: `high` / `medium` / `low` (紧急程度) |
| `reqOid` | optional | yes | Linked requirement |
| `parentOid` | optional | yes | Parent task; set it to make a subtask |
| `assignee` | optional | yes | Free-text name, ≤50 chars, not checked against any user list |
| `tag` | optional | yes | ≤100 chars |
| `status` | — | yes | See table |

| kind | UI label (中文) | Use for |
| --- | --- | --- |
| `task` | 任务 | General work item |
| `requirement` | 需求 | Implementing a requirement |
| `function` | 功能 | Implementing a function point |
| `risk` | 风险 | Tracking and mitigating a risk |

| status | UI label (中文) |
| --- | --- |
| `backlog` | 待规划 |
| `todo` | 待办 |
| `doing` | 进行中 |
| `verifying` | 验证中 |
| `done` | 已完成 |
| `archived` | 已归档 |
| `cancel` | 已取消 |

Setting `done`, `archived` or `cancel` records the close time; moving back to any other status clears it.

## Priority

`priority` is read-only. The server computes it as importance × urgency (high=3, medium=2, low=1):

| Product | priority |
| --- | --- |
| ≥ 6 | high |
| 3–4 | medium |
| 1–2 | low |

If either value is missing, priority is empty. When the user says "set priority to high", set `importance` and `emergency` so the product reaches the target - e.g. both `high`, or `high` + `medium`.

## Tools

| Action | Tool | Arguments |
| --- | --- | --- |
| List | `query_task_list` | `productOid`, optional `reqOid`, `parentOid` (subtasks) |
| Tree | `query_task_tree` | `productOid`, optional `archived` |
| Detail | `query_task` | `productOid`, `oid` |
| Create | `create_task` | `productOid`, `name`, `content`, `kind`, others optional |
| Update | `update_task` | `productOid`, `oid` + fields to change |
| Delete | `delete_task` | `productOid`, `oid` |

`query_task_tree` leaves out archived tasks by default; `archived: true` returns only archived tasks. A task whose parent isn't in the result appears as a root. `reqId` and `parentId` in responses are internal ids.

## Breaking a requirement into tasks

1. Read the requirement with `query_requirement` and its existing tasks with `query_task_list` (`reqOid`).
2. Split it into tasks that can each be finished and verified on their own. For many tasks, create one parent task and put the rest under it as subtasks (`parentOid`).
3. For 5 or more tasks, show the plan first and wait for the user's go-ahead (see the toolmaker basics skill).
4. Pass `reqOid` on each task; use `kind` `requirement` or `function`.

## Delete

The server refuses while the task has active subtasks. List them with `query_task_list` (`parentOid`), show the user, and after confirmation delete the subtasks first. If the user doesn't really need it gone, suggest `cancel` or `archived`.
