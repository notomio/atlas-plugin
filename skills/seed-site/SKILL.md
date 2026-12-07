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
2. **Sync the required scopes top-down**, using preview → confirm → apply. For a combined request, use this cycle in the per-owner order in step 4:
   - Area: `atlas_isa95_preview_area_sync` → review the diff → `atlas_isa95_apply_area_sync`
   - Work center: `atlas_isa95_preview_workcenter_sync` → `atlas_isa95_apply_workcenter_sync`
   - Work unit: `atlas_isa95_preview_workunit_sync` → `atlas_isa95_apply_workunit_sync`
3. Each scoped sync is the **complete truth for that scope**: omitted descendants inside the scope are **deleted** after confirmation. Base a replacement on a fresh scoped read and include every descendant to retain, even those outside the current Connect group. Preserve each entity's `id` to update it; drop `id` to create. If the full desired scope is unavailable, stop before proposing a replacement.
4. **For topology plus Connect, work by equipment or work-unit owner.** Establish any shared parents first. Verify the current owner's topology, then seed its Connect signals immediately afterwards, before moving to the next owner. A topology sync may cover several owners because its scope is a whole subtree. Keep that replacement complete, then handle the affected owners' Connect payloads separately in order.

## Guardrails

- **Always preview before apply.** Show the user the diff (creates / updates / deletions) and get an explicit go before applying. Apply tools require `confirmDeletions: true` (or the elicitation form) whenever the sync would delete anything.
- **Bulk scoped sync is the primary path.** Reserve the granular `create_* / update_* / delete_*` tools for surgical corrections.
- **Validate the hierarchy**: a node's parent must already exist in the tree before you sync it.
- **Separate calls.** Keep tags, acquisitions and data sources in Connect. A refused Connect apply leaves the confirmed topology and earlier groups in place. If the topology apply is refused, stop that group before Connect. Report the confirmed and blocked steps and follow the shared recovery procedure on the same connector.
