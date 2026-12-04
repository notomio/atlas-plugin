# Acquisition module ownership

The acquisition module holds the site's Connect collection links.
A `platform_admin` manages the module's lifecycle and measurement MQTT client ID.
Tenants can list their site's modules and choose which existing data sources they collect.

When a source is created, Atlas attempts to link it to every acquisition module
on the site. A source can still be created if a link fails. Creating a module
associates it with the site's existing sources. Tenants can refine those links
afterwards. An additive link preserves the module's other sources.
A Connect release applies the resulting collection configuration.

The site's transport gateway carries configuration updates. It is a separate
resource from the acquisition module, which owns the data source links.
