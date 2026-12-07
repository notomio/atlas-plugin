---
name: seed-connect-tags
description: Use when syncing or seeding Connect signals — tags, acquisitions, data sources — for a site's equipment or work units in Atlas. Triggers on "sync the tags", "seed Connect signals", "load the tags for equipment X", or importing a tag list into Atlas.
---

# Seed Connect tags & acquisitions

Sync a site's Connect signals one equipment or work-unit owner at a time.

First follow the [connector and recovery procedure](../configure-plc/references/session-and-recovery.md), retaining the chosen connector for every call. For missing topology, read [seed-site](../seed-site/SKILL.md).

## Prerequisite: topology first

Every Connect tag hangs off exactly one topology node, an **equipment** or a **work unit**. Before syncing the **current group**, confirm its owner exists in the ISA-95 topology (use `atlas_search` with `types: ["equipment", "workUnit"]` or `atlas_isa95_get_*`). In search `results`, verify `type`, `id`, `siteId`, `identifier` and `target`. The `totals` field counts all matches beyond the limited list. The input `siteId` only favors that site. Use the exact owner `identifier` as the call's `physicalId` and in the matching `equipmentPhysicalId` or `workUnitPhysicalId` on its tags. Resolve ambiguous or truncated results with a scoped read before applying. If the owner is missing, follow `seed-site` to establish and verify its topology before this group's Connect apply.

## Recipe

1. **Partition** the tags by their owner: group them by the equipment or work unit each tag hangs off.
2. **Pair topology and Connect within the group.** In a combined request, finish the current owner's topology and Connect signals before moving to the next group. Establish shared parents first. If the required topology scope covers several owners, send its complete replacement and then process each owner's Connect payload in order.
3. **Sync each group** with preview → confirm → apply, using the tool that matches the owner:
   - Tags on an **equipment**: `atlas_connect_preview_equipment_sync` → `atlas_connect_apply_equipment_sync`
   - Tags on a **work unit**: `atlas_connect_preview_workunit_sync` → `atlas_connect_apply_workunit_sync`
4. Each sync is the **complete truth for that scope's signals**: omitted tags/acquisitions inside the scope are **deleted** after confirmation. Read the current owner with `atlas_connect_get_equipment` or `atlas_connect_get_workunit` before proposing a replacement and include all tags and acquisitions to retain. Data sources referenced by the payload are created/updated but never deleted.

## Guardrails

- **Topology before Connect** — never sync tags for a node absent from the topology.
- **Always preview before apply.** Show the diff, get explicit approval for the apply and for any deletions, then reread the saved group before moving on.
- **≤ 100 tags per group.** The cap applies to the complete replacement for one owner. If it cannot fit, report the blocked replacement. Splitting one owner's list across sync calls would delete entries omitted from each call.
- **Recover per call.** The topology and Connect calls are separate writes. On a confirmed refusal, stop the group, report prior confirmed effects and the refused step, and wait for an authorized correction. Reread the affected scope on the same connector and preview the revised full payload before applying. An unknown outcome requires the shared recovery procedure before any dependent call or retry.
- **One tag = one owner** (equipment XOR work unit). The owner fixes which tool to use — it's not a free choice.
- For a single tag/acquisition correction, use the granular `atlas_connect_update_tag` / `atlas_connect_update_acquisition` tools instead of a full scope sync.
