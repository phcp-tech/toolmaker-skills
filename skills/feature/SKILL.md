---
name: feature
description: Create, update, delete, query and archive features (FEA#) in toolmaker-agent - the groups that hold requirements. Use when the user wants to add a feature or functional area, change or archive a feature, delete one, list a product's features, or mentions FEA#n. 中文触发词：加特性、功能模块、归档特性、删除特性。
---

# Feature (FEA#)

Read the toolmaker basics skill first (skip if already read in this session). A feature belongs to a product; every requirement belongs to a feature.

## Fields

| Field | Create | Update | Notes |
| --- | --- | --- | --- |
| `productOid` | required | required | Owning product |
| `name` | required | yes | ≤200 chars |
| `content` | optional | yes, needs revision | Description, Markdown |
| `kind` | optional | yes | See table |
| `tag` | optional | yes | ≤200 chars |
| `status` | — | yes | See table |

| kind | UI label (中文) | Use for |
| --- | --- | --- |
| `capability` | 能力 | Business functionality (most common) |
| `performance` | 性能 | Response time, throughput, capacity |
| `security` | 安全 | Authentication, authorization, audit, encryption |
| `service` | 服务 | Operations, support, SLA |
| `compatibility` | 兼容 | Platform, browser, version compatibility |
| `marketable` | 市场 | Selling points for sales or marketing |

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
| List | `query_feature_list` | `productOid`, optional `name` (substring) |
| Detail | `query_feature` | `productOid`, `oid` |
| Create | `create_feature` | `productOid`, `name`, optional `content`, `kind`, `tag` |
| Update | `update_feature` | `productOid`, `oid` + fields to change |
| Delete | `delete_feature` | `productOid`, `oid` |

Each list item carries `requirementCount`.

## Rules

- **Archiving**: a feature can be set to `archived` only when all its requirements are archived; otherwise the server returns "cannot archive feature". Find the unarchived requirements with `query_requirement_list` (`featureOid`), ask the user whether to archive them too, archive them one by one, then archive the feature.
- An **archived feature** can't hold a requirement that isn't archived. To add a requirement under it, restore the feature to another status first.
- **Deleting**: the server refuses while the feature has active requirements. Confirm with the user, then follow "Bulk delete" in the toolmaker workflow skill.
- When a feature holds many unrelated requirements, you can suggest splitting it, then move requirements with `update_requirement` (`featureOid`).

## Content

Describe what problem the feature solves, which capabilities it includes and where its boundary is. If the product already has features, read one first and follow its style and language.
