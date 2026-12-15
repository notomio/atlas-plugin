---
name: seed-site
description: Use when bootstrapping or seeding an ISA-95 site's topology in Atlas — creating a site and populating its areas, work centers, work units and equipment in bulk. Triggers on "seed a site", "bootstrap the topology", "set up site X's areas / work centers / work units", or importing a plant hierarchy.
---

# Seed an ISA-95 site

Bootstrap a full ISA-95 topology for a site — safely — using the scoped-sync tools.

First follow the [connector and recovery procedure](../configure-plc/references/session-and-recovery.md), retaining the chosen connector for every call. For a request that also includes Connect signals, read [seed-connect-tags](../seed-connect-tags/SKILL.md) before starting.

## When to use

Populating a site's topology tree (Area → Work Center → Work Unit → Equipment) in bulk. For a one-off fix to a single node, use the granular `atlas_isa95_create_*` / `atlas_isa95_update_*` / `atlas_isa95_delete_*` tools instead — not this skill.

## Order matters (ISA-95)

Enterprise → Site → Area → Work Center → Work Unit → Equipment. Always create/sync a parent before its children.

## Recipe

1. **Site**: if it doesn't exist, `atlas_isa95_create_site`. Otherwise confirm with `atlas_isa95_list_sites` / `atlas_isa95_get_site`.
2. **Sync the required scopes top-down**, using preview → confirm → apply. For a combined request, use this cycle in the per-owner order in step 5:
   - Area: `atlas_isa95_preview_area_sync` → review the diff → `atlas_isa95_apply_area_sync`
   - Work center: `atlas_isa95_preview_workcenter_sync` → `atlas_isa95_apply_workcenter_sync`
   - Work unit: `atlas_isa95_preview_workunit_sync` → `atlas_isa95_apply_workunit_sync`
3. Each scoped sync is **additive**: it creates and updates the nodes the payload lists and never deletes one. Send what you create or change, plus the parents those nodes hang off: a work unit or an equipment must name a parent listed in the same payload. A listed node that already exists is overwritten with the payload's fields, so an optional attribute left out is cleared: base an update of existing equipment on a fresh scoped read and carry over what must stay. Preserve an entity's `id` to update it; without `id` it matches by `physicalId`, and is created when nothing matches.
4. **Remove what should disappear, separately.** When the scope already held nodes, compare a fresh scoped read with the target tree and present the nodes Atlas holds that the target does not. Delete only those the user confirms, with `atlas_isa95_delete_*`, saying exactly what disappears: deleting an area or a work center takes everything under it, with no confirmation step of its own.
5. **For topology plus Connect, work by equipment or work-unit owner.** Establish any shared parents first. Verify the current owner's topology, then seed its Connect signals immediately afterwards, before moving to the next owner. A topology sync may cover several owners because its scope is a whole subtree: apply it, then handle the affected owners' Connect payloads separately in order.

## Guardrails

- **Always preview before apply.** Show the user the diff (creates / updates) and get an explicit go before applying.
- **Never delete on your own initiative.** A node absent from the user's list is a question for the user, not a deletion to run.
- **Stop a series on a refusal.** When a sync or a confirmed deletion is refused, stop at the first refused call and report the calls already applied and the refused one. Undo nothing.
- **Bulk scoped sync is the primary path.** Reserve the granular `create_* / update_*` tools for surgical corrections.
- **Validate the hierarchy**: a node's parent must already exist in the tree before you sync it.
- **Separate calls.** Keep tags, acquisitions and data sources in Connect. A refused Connect apply leaves the confirmed topology and earlier groups in place. If the topology apply is refused, stop that group before Connect. Report the confirmed and blocked steps and follow the shared recovery procedure on the same connector.
