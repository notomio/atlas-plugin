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
2. **Pair topology and Connect within the group.** In a combined request, finish the current owner's topology and Connect signals before moving to the next group. Establish shared parents first. If the required topology scope covers several owners, apply it once and then process each owner's Connect payload in order.
3. **Sync each group** with preview → confirm → apply: `atlas_connect_preview_group_sync` → `atlas_connect_apply_group_sync`, with the owner's `physicalId` and `groupKind: "equipment"` or `"workUnit"` to match it.
4. Each sync is **additive**: it creates and updates the tags and acquisitions the payload lists and never deletes one. A listed tag that already exists is overwritten with the payload's fields, so a `description`, `unit` or `dataType` left out is cleared. An acquisition is matched by its data source and address: a changed address creates a second acquisition beside the old one. When the group may already hold signals, read it with `atlas_connect_get_group` first and build the payload from that state. List a data source only to create or change it; reference an existing one by `dataSourceName`.
5. **Remove what should disappear, separately.** After the apply, reread the group and compare it with the source list. Present the tags and acquisitions Atlas holds that the list does not, including the old half of a changed address, and delete only those the user confirms, with `atlas_connect_delete_tag` / `atlas_connect_delete_acquisition`. A deletion acts on an id, wherever the tag is attached by then: reread the group just before deleting, and if a confirmed tag or acquisition is no longer in it, do not delete it; report the move and ask again.
6. **Qualify tags with a profile only on request.** A sync carries no profile. When the user asks to qualify the synced tags, call `atlas_connect_list_tag_profiles` once, and for each tag propose only the profiles with `isActive: true` whose `dataTypeGroups` contain the group of the tag's `dataType` (`bool` is `boolean`, `string` is `text`, every integer or float type is `numeric`). A tag without a `dataType` has no compatible profile: say so and propose none. After the user approves the list of tag → profile, set `profileCode` with `atlas_connect_update_tag`, tag by tag; on a refusal, stop and report the tags already qualified and the refused one. If the profile list cannot be read, set no profile.

## Guardrails

- **Topology before Connect** — never sync tags for a node absent from the topology.
- **Always preview before apply.** Show the diff, get explicit approval for the apply, then reread the saved group before moving on.
- **Never delete on your own initiative.** A signal absent from the user's list is a question for the user, not a deletion to run.
- **≤ 100 tags per call.** Send a larger group in several calls of at most 100 tags, each previewed and applied in turn: a sync is additive, so a later call never removes what an earlier one wrote. If one call is refused, the earlier ones stay applied: report which.
- **Recover per call.** The topology and Connect calls are separate writes. On a confirmed refusal, stop the group, report prior confirmed effects and the refused step, and wait for an authorized correction. Reread the affected scope on the same connector and preview the revised payload before applying. An unknown outcome requires the shared recovery procedure before any dependent call or retry.
- **A profile locks the data type group.** A later sync that changes a qualified tag's `dataType` to another group is refused (`DATA_TYPE_LOCKED_BY_PROFILE`): remove the profile with `atlas_connect_update_tag` (`profileCode: null`) after the user's go, sync, then qualify again.
- **One tag = one owner** (equipment XOR work unit). The owner fixes `groupKind` — it's not a free choice.
- For a single tag/acquisition correction, use the granular `atlas_connect_update_tag` / `atlas_connect_update_acquisition` tools instead of a group sync.
