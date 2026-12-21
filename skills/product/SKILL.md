---
name: product
description: Create, update, delete and query products (PRD#) in toolmaker-agent - intro, content, status (planning/active/released/archived), and version products. Use when the user wants to create a product, change a product's status, delete or list products, or mentions PRD#n. 中文触发词：新建产品、改产品状态、删除产品、列出产品。
---

# Product (PRD#)

Read the toolmaker basics skill first (skip if already read in this session).

## Fields

| Field | Create | Update | Notes |
| --- | --- | --- | --- |
| `name` | required | yes | ≤200 chars |
| `intro` | optional | yes | Short summary shown in product pickers, ≤500 chars |
| `content` | optional | yes, needs revision | Full description, Markdown |
| `tag` | optional | yes | ≤200 chars |
| `kind` | — | yes | See table |
| `status` | — | yes | See table |

Responses also carry `version` (e.g. "V2"). MCP cannot change it.

| kind | UI label (中文) |
| --- | --- |
| `product` | 产品 |
| `version` | 版本 (one version of a product, managed as its own product) |

| status | UI label (中文) |
| --- | --- |
| `planning` | 规划中 |
| `active` | 开发中 |
| `released` | 已发布 |
| `archived` | 已归档 |

## Tools

| Action | Tool | Arguments |
| --- | --- | --- |
| List | `query_product_list` | optional `name` (substring, case-insensitive) |
| Detail | `query_product` | `oid` |
| Create | `create_product` | `name`, optional `intro`, `content`, `tag` |
| Update | `update_product` | `oid` + fields to change; `revision` when changing `content` |
| Delete | `delete_product` | `oid` |

Product tools take `oid`, not `productOid`.

## Create

1. Check for a product with the same name with `query_product_list`.
2. Call `create_product`. If the user gave only a one-line description, put it in `intro`.
3. If the user asked for a status or kind, set it with `update_product`.
4. If the call fails with "free edition allows at most N products", tell the user the free edition limit is reached.

## Delete

Deleting a product has the widest impact.

1. Count the product's active entities: features, UML diagrams, components, testcases, defects, tasks, documents (`total` from each list tool).
2. Show the counts and the product name to the user and ask for confirmation.
3. If it has children, the server will refuse. Ask whether to delete the children first; if the user agrees, follow "Bulk delete" in the toolmaker workflow skill.
4. Call `delete_product` once the children are gone.

If the user doesn't really need it gone, suggest setting `status` to `archived` instead.
