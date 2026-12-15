---
name: assign-asset-type
description: Use when giving, changing or removing the asset type of ISA-95 nodes in Atlas — a site, area, work center, work unit or equipment. Triggers on "assign an asset type", "type this equipment as a pump", "set the asset type of these lines", "change the type of this node", "remove the asset type", or typing several nodes from a list.
---

# Assign asset types to ISA-95 nodes

Give library asset types to ISA-95 nodes one node at a time, after showing the user what each node will receive or lose.

First follow the [connector and recovery procedure](../configure-plc/references/session-and-recovery.md), retaining the chosen connector for every call. Render every read, effect and refusal as [restitution](../configure-plc/references/restitution.md) prescribes. For a missing node, read [seed-site](../seed-site/SKILL.md).

## What an asset type is

An asset type comes from a library shared by every tenant. Assigning one gives the node the type's states, its default state rules and its properties. A node carries at most one type. Assigning, changing and removing require the tenant `admin` role; reading does not.

This skill does not edit a node's state rules or properties: that stays in the Connect screen, and so do the per-function parameters of a property, which the read does not return.

## Recipe

1. **Resolve each node.** Find it with `atlas_search` (`types` among `area`, `workCenter`, `workUnit`, `equipment`) or, for a site, `atlas_isa95_list_sites`. Keep its `id` and its level. The asset tools name levels `site`, `area`, `work_center`, `work_unit`, `equipment`: translate `workCenter` and `workUnit`. If several nodes match, ask the user to pick; never guess an id.
2. **List the library** once with `atlas_connect_list_asset_types`. For each node, keep the types of its level whose `archivedAt` is null. If the user named a type that is archived or of another level, that node is refused: say why and offer the eligible types.
3. **Read each chosen type** with `atlas_connect_get_asset_type`, once per type, to know the states and the property keys it brings.
4. **Read each node** with `atlas_connect_get_node_asset`. Keep `asset.assignmentId` and `asset.revision` when it is typed.
5. **Present the plan, one line per node,** before any write:
   - **Assign** — the node has no type: name the type, its states and the keys of the properties it will create.
   - **Change** — the node carries another type: name both types and warn that the node's current properties, states and state rules are deleted and replaced by those of the new type. List the property keys that disappear.
   - **Already this type** — no call. Only if the user explicitly asks to reset the node, plan a change to the same type, with the same warning.
   - **Refused** — archived type, wrong level or unknown node: give the cause; no call.
   - **Remove** — the user asked to untype the node: warn that its properties, states and state rules are deleted.
6. **Wait for approval.** The user may approve some nodes and not others. A change or a removal needs an explicit yes for that node.
7. **Apply node by node,** only the approved ones: `atlas_connect_assign_asset_type`, `atlas_connect_change_asset_type` or `atlas_connect_remove_asset_type`, with the `assignmentId` and `revision` read in step 4.
8. **On a refusal, stop.** Report the nodes already written, the refused node and its cause, and the nodes not attempted. Nothing is undone: each call is its own transaction. If a node changed since it was read, read it again and present its line again before retrying. If the outcome of a call is unknown, read the node before any other write.
9. **Verify** each written node with `atlas_connect_get_node_asset` and report its type and property keys.

## Guardrails

- **Plan before writing.** No assignment, change or removal without the plan shown and approved.
- **One node per call.** There is no batch tool; a series can stop halfway and the report must say where.
- **Never turn a refused assignment into a change on your own.** An already typed node needs the change warning and its own approval.
- **Use the revision you read.** Never reuse an `assignmentId` or `revision` from an earlier turn without reading the node again.
- **A role refusal ends the series.** An `operator` cannot write asset types: say that the tenant `admin` role is required and stop.
