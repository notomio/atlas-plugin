---
name: fix-tag
description: Use when correcting ONE existing Connect signal in Atlas — a single tag or its acquisition — NOT re-seeding a scope. Triggers on "fix this tag", "correct the tag", "rename/retype a signal", "update an acquisition", "fix the polling frequency / address", or "move this tag to another equipment/work unit".
---

# Fix a single Connect tag or acquisition

Correct ONE existing Connect signal with granular Connect tools — the surgical path, never a group sync.

First follow the [connector and recovery procedure](../configure-plc/references/session-and-recovery.md), retaining the chosen connector for every call. For an authorized bulk operation, read [seed-connect-tags](../seed-connect-tags/SKILL.md). Render every read, effect and refusal as [restitution](../configure-plc/references/restitution.md) prescribes.

## When to use

A one-off correction to an existing signal: fix its acquisition (the tag↔data-source link — `address`, `frequencyMs`, `enabled`), fix the tag's own metadata (label, physicalId, unit, dataType), or re-associate the tag to another equipment/work unit. To bulk-seed or re-sync every signal on a node, use the `seed-connect-tags` skill instead.

**Never run a group sync for a one-off fix.** `atlas_connect_apply_group_sync` rewrites every field of each tag it lists — an optional field left out is cleared — and it can neither delete nor re-bind an acquisition. Use the granular tools below: they change only what you send.

## Recipe

1. **Locate** the signal with `atlas_search` and `types: ["tag"]` (by label / identifier). Read `results` and `totals`; verify `type: "tag"`, `id` (the `tagId`), `siteId`, `identifier` and `target`. The input `siteId` only favors that site, so verify the returned site. Tags without a parent remain included by default: `target: null` still permits a granular correction by `tagId`, but supplies no parent or acquisition id. A non-null `target` identifies the equipment parent, or otherwise the work-unit parent; never use its id as the tag id. To see acquisitions and the referenced source, use `atlas_connect_get_group` on a verified parent, with the `groupKind` matching `target.type`. Resolve the parent's exact `identifier` through an ISA-95 search with `types: ["equipment", "workUnit"]` or a scoped read, matching `target.type`, `target.id` and `siteId`, then pass it unchanged as `physicalId`. Capture the real `acquisitionId` from that read; if no read establishes it, stop the acquisition correction and ask for the missing scope. Never guess an id or derive it from an OPC-UA node name. If several tags match or results are truncated, narrow or ask the user to pick the exact one.
2. **Preview** the proposed patch before mutating: entity, owner (including an unattached tag), stable id, and each field as `old -> new`. Read the existing metadata from the parent's state when needed; search does not return acquisitions, data type or unit. If the necessary baseline cannot be read, stop that patch rather than inventing old values. Confirm it is the right signal and the intended owner (`equipment` XOR `workUnit` when attached).
3. **Confirm before any deletion** — `atlas_connect_delete_tag` and `atlas_connect_delete_acquisition` are destructive. Say exactly what will disappear and get an explicit go.
4. **Apply the smallest granular tool:**
   - Fix acquisition fields (`address`, `frequencyMs`, `enabled`) → `atlas_connect_update_acquisition` with `acquisitionId` and only the changed fields. It can also patch the tag's `label`, `dataType`, and `unit` atomically.
   - Fix tag metadata or ownership (`physicalId`, `label`, `description`, `unit`, `dataType`, `equipmentId`, `workUnitId`) → `atlas_connect_update_tag` with `tagId` and only the changed fields.
   - Qualify the tag with a profile → `atlas_connect_list_tag_profiles`, keep only the profiles with `isActive: true` whose `dataTypeGroups` contain the group of the tag's `dataType` (`bool` is `boolean`, `string` is `text`, every integer or float type is `numeric`), show them with their label and let the user pick, then `atlas_connect_update_tag` with `tagId` and `profileCode`. A tag without a `dataType` has no compatible profile: say so and propose none. If the profile list cannot be read, set no profile. `profileCode: null` removes the profile.
   - Move the acquisition to another data source → `atlas_connect_create_acquisition` on the existing `tagId`, then `atlas_connect_delete_acquisition` for the old acquisition after confirmation. `dataSourceId` is not patchable.
   - Remove one acquisition → `atlas_connect_delete_acquisition`; if it is the tag's last acquisition and the tag should disappear too, pass `removeOrphanTag: true`.
   - Remove the tag → `atlas_connect_delete_tag` (cascades its acquisitions).
5. **Verify** the tag identity/site/identifier with `atlas_search` and `types: ["tag"]`, and other changed metadata/acquisitions through `atlas_connect_get_group` when a parent exists. For an unattached tag, use the mutation result and the fields search can reread; report any fields that cannot be independently verified. Report the final tag/acquisition state.

## Guardrails

- **Stop a series on a refusal.** When a correction takes several calls (re-binding an acquisition; removing a profile, retyping, then qualifying again), stop at the first refused call and report the calls already applied and the refused one. Undo nothing.
- **Granular only — never a group sync.** These tools touch exactly one entity and only the fields you send; a group sync rewrites whole tags. A one-off fix is never a sync.
- **Never touch the data source.** Fix the tag↔data-source _link_ (the acquisition) and the tag — not the source itself. To move a tag to another source, re-bind (create the new acquisition, then delete the old); `dataSourceId` is not patchable.
- **Locate before you mutate.** Resolve the real `tagId` / `acquisitionId` via `search` / `get_*` — never invent one.
- **Patch only what changed.** On an `update_*`, omitted fields are left untouched — unlike a sync, which clears an optional field left out of a tag it lists.
- **A profile locks the data type group.** Changing the `dataType` of a qualified tag to another group is refused (`CANNOT_CHANGE_DATA_TYPE`, reason `data_type_locked_by_profile`): remove the profile, change the type, then qualify again, each step after the user's go.
- **At most one owner per tag** (equipment XOR work unit when attached); an acquisition's `address` must stay coherent with its data source's protocol (MQTT => `frequencyMs 0`).
