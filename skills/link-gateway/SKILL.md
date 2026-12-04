---
name: link-gateway
description: Use when an Atlas user wants to link, attach, associate or "rattacher" an existing Connect data source to an acquisition module. Triggers on "add this source to the acquisition module", "rattache cette source au module d’acquisition", or a request to change what a site module collects.
---

# Link an existing data source to an acquisition module

First follow the [connector and recovery procedure](../configure-plc/references/session-and-recovery.md), retaining the chosen connector for every call.

Atlas attempts to link new Connect data sources to every acquisition module on the site. Use this recipe to add a missing link or restore one after the set of links was narrowed. A `platform_admin` creates the module and manages its lifecycle. See [acquisition module ownership](references/gateway-ownership.md).

1. Resolve the site with `atlas_isa95_list_sites` if the user only gave its name.
2. Call `atlas_acquisition_module_list` with `siteId`. If `modules` is empty, explain that a platform admin must create a module on that site. If several modules match, ask the user to choose before writing.
3. Verify the existing Connect data source ID and its site. Use [seed-connect-tags](../seed-connect-tags/SKILL.md) for a source that needs to be created or reconciled first.
4. Call `atlas_acquisition_module_link_data_source` with `siteId`, `moduleId` and `dataSourceId`. Pass the selected module's `id` as `moduleId`. The server adds the source atomically and preserves existing links. For an existing link it returns `alreadyLinked: true`.
5. Report `alreadyLinked` and the returned `dataSourceIds`. The link updates collection configuration. Active collection requires a subsequent Connect release.

If the module or data source is missing, stop and resolve the relevant ID before retrying. If a transport failure leaves the outcome unclear, list the module's links before retrying.
