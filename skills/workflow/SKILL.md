---
name: workflow
description: Cross-entity workflows in toolmaker-agent - traceability matrix and coverage checks (requirements missing testcases, tasks or diagrams), importing features and requirements from a PRD or document, generating testcases and tasks from requirements, turning a failed test into a defect, bulk archiving, and bulk deletion in dependency order. Use when a request spans two or more toolmaker entity types, or mentions traceability, coverage, bulk, import, or cleaning up a product. 中文触发词：追踪矩阵、覆盖率、批量导入、批量生成、清理产品。
---

# Cross-entity workflows

Read the toolmaker basics skill first (skip if already read in this session). For each entity you write, follow that entity skill's field and enum rules.

## Traceability matrix and coverage check

Done when every unarchived requirement in the product is in the table and every column has a value.

1. Query in parallel: `query_feature_list`, `query_requirement_list`, `query_testcase_list`, `query_task_list`, `query_uml_list`, `query_defect_list`.
2. Build internal id → OID maps: feature `id` → FEA#, requirement `id` → REQ#, testcase `id` → TSC#.
3. Group testcases, tasks and UML diagrams under requirements by `reqId`; group defects under testcases by `testcaseId`, then under requirements.
4. Output a table:

| Feature | Requirement | Status | Testcases (status) | Tasks (status) | Diagrams | Open defects |
| --- | --- | --- | --- | --- | --- | --- |
| FEA#1 Product management | REQ#1 Create product | draft | TSC#1 (initial) | — | — | — |

5. After the table, list the gaps: requirements without testcases, requirements without tasks, testcases failed or blocked, open defects.
6. Ask whether to fill the gaps; if yes, follow "Generating testcases or tasks" below.

## Importing features and requirements from a PRD or document

1. Read the source (local file, DOC#, or conversation) and group it by topic: one feature per group, one requirement per independently verifiable statement.
2. Check for duplicates: the existing feature list, and `semantic_search` (`entityKind: "requirement"`) for each requirement.
3. Show a plan table: feature (new / existing FEA#n), requirement name, importance, priority, kind, duplicate check result.
4. After the user agrees, create features first, take their `oid`, then create their requirements. Take requirement `content` from the source text; don't add content the source doesn't contain.
5. Report two tables: created and skipped.

## Generating testcases or tasks from requirements

1. Fix the scope: one requirement, all requirements of a feature, or the gaps from a coverage check.
2. Read each requirement (`query_requirement`) and its existing testcases or tasks (filter by `reqOid`); add only what is missing.
3. Show the plan and create after the user agrees. Follow the toolmaker testcase skill for testcases and the toolmaker task skill for tasks; pass `reqOid` on each.

## Failed test to defect

1. Set the testcase to `status: "fail"` with `update_testcase`.
2. Read the testcase body to find the failing step and expected result.
3. `create_defect` with `testcaseOid` set to that testcase and `kind: "bug"`; the body states the failing step and expected vs actual.
4. If there is fix work, ask whether to create a task too, linked (`reqOid`) to the testcase's requirement.

## Bulk archiving a feature

1. Find its unarchived requirements with `query_requirement_list` (`featureOid`).
2. Show the list to be archived and, after confirmation, set each to `archived` with `update_requirement`.
3. Finally set the feature to `archived` with `update_feature`.

## Bulk delete

Deletion can't be undone. Done when every item on the list is deleted or reported with the reason it failed.

1. Collect the subtree: from the target down, every child that blocks deletion (guard table in the toolmaker basics skill).
   - Product: features → requirements → linked testcases → linked defects; linked tasks and subtasks; UML diagrams; component tree; document tree; testcases with no requirement; all defects and tasks.
   - Feature: requirements → linked testcases → defects; linked tasks → subtasks.
2. Show the full list (type, OID, name), state that it can't be undone, and wait for the user to confirm this list.
3. Delete bottom-up: defects → testcases → subtasks → tasks → requirements → features; child documents → documents; child components → components; UML diagrams; the product last.
4. If one delete fails, stop and report the reason; don't move on to its parents.
5. Report what was deleted and what wasn't.

Delete only what is on the confirmed list. If new children appear after the user confirmed, confirm again.
