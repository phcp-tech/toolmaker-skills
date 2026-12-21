---
name: document
description: Create, update, move, delete and query documents and folders (DOC#) in toolmaker-agent, and read or edit long documents section by section. Use when the user wants a design doc saved to toolmaker, a document folder created, one section of DOC#n changed, a document moved, the document tree shown, or a document deleted. 中文触发词：存文档、建文档目录、改 DOC 第 n 节、移动文档、文档目录树。
---

# Document (DOC#)

Read the toolmaker basics skill first (skip if already read in this session). Documents belong to a product and form a tree: any document can act as a folder (another document's `parentOid` points to it).

## Fields

| Field | Create | Update | Notes |
| --- | --- | --- | --- |
| `productOid` | required | required | Owning product |
| `name` | required | yes | ≤200 chars |
| `content` | required (may be empty) | yes, needs revision | Markdown, ≤1,000,000 chars |
| `parentOid` | optional | yes (moves it) | Parent folder; omit for top level |
| `kind` | optional | yes | Free text, ≤50 chars, values not yet defined |
| `tag` | optional | yes | ≤200 chars, comma-separated |
| `status` | — | yes | See table |

| status | UI label (中文) |
| --- | --- |
| `draft` | 草稿 |
| `reviewing` | 评审中 |
| `released` | 已发布 |
| `deprecated` | 已废弃 |

## Tools

| Action | Tool | Arguments |
| --- | --- | --- |
| Tree | `query_document_tree` | `productOid` |
| One level | `query_document_list` | `productOid`, optional `parentOid` |
| Detail | `query_document` | `productOid`, `oid` |
| Outline / one section | `query_content` | `entity: "document"`, `productOid`, `oid`, `outline: true` or `heading` |
| Create | `create_document` | `productOid`, `name`, `content`, optional `parentOid`, `kind`, `tag` |
| Update | `update_document` | `productOid`, `oid` + fields to change |
| Partial edit | `patch_content` | See the toolmaker basics skill |
| Delete | `delete_document` | `productOid`, `oid` |

`parentId` in the tree and list is an internal id. `children` holds child documents.

## Create

1. Look at the folder structure with `query_document_tree` and pick a place. If the user didn't say, choose a folder whose topic matches, or the top level, and say which in your report.
2. To create a folder, create a document to act as one. `content` may be an empty string or a one-line description of the folder.
3. To save a local file, read it in full and put it into `content` verbatim. Don't rewrite or summarise it unless the user asks.

## Reading long documents

1. Call `query_content` with `outline: true` for the headings, line numbers, revision and size.
2. Read the sections you need with `heading`. For duplicate heading text use a path such as "Chapter 2 > Design".
3. Call `query_document` only when you really need the whole text.

## Editing long documents

- Replace a section: `patch_content` with a `replace_section` op, `heading` set to the section heading and `content` to the new body. The heading line stays; change it with `replace`.
- Change a few sentences: `patch_content` with a `replace` op. Make `oldStr` long enough to occur only once in the whole text.
- Put several edits in one `patch_content` call's `ops` array.
- Use `update_document` only to rewrite the whole text.

## Move and delete

- Move: `update_document` with a new `parentOid`. A document can't move under itself or its own descendants.
- Delete: the server refuses while the document has child documents. List them, confirm with the user, and delete bottom-up (see "Bulk delete" in the toolmaker workflow skill). If the user doesn't really need it gone, suggest `deprecated` instead.
- Attachments (uploaded files) are not available over MCP; tell the user to manage them in the web UI.
