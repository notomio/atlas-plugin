# Notom for Claude and Codex

Notom brings fourteen skills for production analysis, site topology, Connect signals
and Interact configuration to your assistant. The skills use the remote Atlas service to read
your existing configuration, prepare changes and check the saved result. They
also find the relevant pages in Atlas.

The public package connects to **Atlas production** through `atlas-prod`. You
need an Atlas account with access to the relevant tenant and permission for each
operation. Installing the plugin does not create an account or grant additional
roles.

## Install in Claude Desktop Chat

The Claude directory listing requires a separate review and publication. A
release in this repository does not mean that the listing is live.

When Notom is available in Claude's plugin directory, open the plugin browser,
find **Notom** by **Notom**, and install it. Start a new conversation in **Chat**
and check that the skills below are available. Complete the `atlas-prod`
connection when prompted. If your organization manages plugins, its
administrator may need to make the plugin and connector available first.

Use the [Claude plugin guide](https://support.claude.com/en/articles/13837440-use-plugins-in-claude)
for your plan's installation controls. An installation in Cowork or Claude Code
does not establish compatibility with Desktop Chat.

## Install in Codex

Use Codex CLI on the computer where you’ll use Notom. Follow OpenAI’s
[marketplace registration guide](https://developers.openai.com/plugins/build/plugins#add-a-marketplace-from-the-cli)
with the GitHub repository `notomio/atlas-plugin` and branch `main`. The
marketplace appears as **atlas-public**. It contains one plugin, **Notom**.

### Codex application

Restart the ChatGPT desktop app after registering the marketplace. In the
Plugins Directory, select **atlas-public** and install **Notom**. Connect
Atlas when prompted. In a new chat, check that the skills appear and
[verify site access](#connecter-atlas-par-oauth).

### Codex CLI

Follow the [plugin installation instructions](https://learn.chatgpt.com/docs/developer-commands?surface=cli#codex-plugin)
with the plugin ID `notom@atlas-public`. In a new session, confirm that Notom
is installed and enabled. [Connect Atlas and check site access](#connecter-atlas-par-oauth)
in that session, even if you already checked the desktop app.

### Receive an update

Use the [marketplace upgrade instructions](https://learn.chatgpt.com/docs/developer-commands?surface=cli#codex-plugin-marketplace)
to refresh **atlas-public**. Restart the app and open a fresh CLI session.
In each client, check the loaded Notom version, skills and `atlas-prod`
connection. If the previous version is still active, refresh or reinstall
Notom from **atlas-public** and repeat the checks.

### Move from public Atlas 0.7.0 to Notom

Starting with 0.7.1, the public plugin is **Notom**. A marketplace refresh
does not rename an existing installation. The Atlas service, production
connector and skill names stay the same.

1. Install **Notom** explicitly using the steps above for your client. In
   Codex, refresh **atlas-public** first.
2. Disable the old **public** Atlas plugin before starting a conversation.
   In Claude Desktop, use the plugin controls. In Codex, the old entry can
   disappear from the catalogue while its cached skills remain active.
   Follow [OpenAI’s guide to disabling a plugin](https://developers.openai.com/plugins/build/plugins#enable-or-disable-a-plugin-for-a-repo)
   for `atlas@atlas-public`. Update the existing entry where you enabled it,
   for your user account or project. Leave the private `atlas@notom` and the
   old cache intact.
3. Restart the client. In a fresh conversation, verify the version and
   check that skills come from Notom and the old public Atlas skills are
   absent. Where the client shows a namespace, look for `notom:…`.
4. Check the production connection in each client. Sign in and grant consent
   again if prompted. Never copy tokens or reuse object identifiers across
   identities.

## Connecter Atlas par OAuth

| Connector    | MCP endpoint                   | Atlas application      |
| ------------ | ------------------------------ | ---------------------- |
| `atlas-prod` | `https://app-api.notom.io/mcp` | `https://app.notom.io` |

Connect `atlas-prod` through the client's connector controls. Follow the Atlas
login and consent flow, then return to the assistant. Your client discovers
the OAuth details automatically. Never share a personal token or client
secret in a conversation or include one in the package.

The tenant comes from the signed-in identity. To change it, disconnect and
authenticate again with the appropriate Atlas account, then rediscover the
objects. Do not reuse object identifiers from the previous tenant.

Ask **“Using atlas-prod, list the sites I can access without changing
anything.”** Then try the `open-page` skill to find an existing site's page.
A browser may need its own Atlas login even when the MCP connection is
authenticated.

If Claude requires the connector to be added separately, use
`https://app-api.notom.io/mcp` and follow the
[remote connector guide](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).
Keep the selected connector when reconnecting. The public package does not
provide a staging connection.

## Choose a skill

| Skill                                                                    | Use it to                                                                             |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------- |
| [seed-site](skills/seed-site/SKILL.md)                                   | Prepare a site's ISA-95 topology                                                      |
| [seed-connect-tags](skills/seed-connect-tags/SKILL.md)                   | Prepare equipment tags and Connect acquisitions                                       |
| [fix-tag](skills/fix-tag/SKILL.md)                                       | Correct a specific tag or acquisition                                                 |
| [assign-asset-type](skills/assign-asset-type/SKILL.md)                   | Assign, change or remove the asset type of ISA-95 nodes                               |
| [analyze-production](skills/analyze-production/SKILL.md)                 | Compare shifts, trace line stops and prepare a one-page production report             |
| [link-gateway](skills/link-gateway/SKILL.md)                             | Link an existing data source to an acquisition module                                 |
| [link-plc-data-source](skills/link-plc-data-source/SKILL.md)             | Link a Modbus TCP or OPC-UA data source to a PLC                                      |
| [interact-guide](skills/interact-guide/SKILL.md)                         | Explain points, channels, polarity and scaling without changing Atlas                 |
| [configure-plc](skills/configure-plc/SKILL.md)                           | Prepare an existing PLC and explicitly select its version                             |
| [configure-equipment](skills/configure-equipment/SKILL.md)               | Configure equipment constants, fields and IO signals                                  |
| [import-register-map](skills/import-register-map/SKILL.md)               | Turn a register table into confirmed points and channels                              |
| [configure-conditions](skills/configure-conditions/SKILL.md)             | Prepare equipment interlocks and permissives (CI/CP)                                  |
| [configure-workunit-program](skills/configure-workunit-program/SKILL.md) | Edit Work Unit conduct, Grafcet and phase CI/CP when the required tools are available |
| [open-page](skills/open-page/SKILL.md)                                   | Find an Atlas page for a site, source, acquisition module, tag, PLC or condition      |

Skills discover the tools actually exposed by your connector. A missing tool
blocks the step that requires it; installing a skill does not add capabilities
to the server. An explanation request does not authorize a change. For changes,
the skills read the current state, show the proposal and its effects, apply the
authorized operations, and read back the result.

For Interact, the PLC must already exist. Choose a published standard version
when none is pinned; an existing pin is preserved unless a change is requested.
Saving configuration is not evidence of compilation, deployment or physical
machine operation.

Navigation always provides a clickable HTTPS link. Browser control and embedded
MCP views are optional. You can still use the text and data returned by
the remote Atlas service.

## Recover from an interrupted step

An operation can succeed even if its response is lost. Reconnect the same
`atlas-prod` identity and read the saved state before repeating a write. Keep the
completed steps visible in the conversation. The shared
[session and recovery guide](skills/configure-plc/references/session-and-recovery.md)
describes this process for the skills.

## Compatibility and support

The required clients are Claude Desktop Chat, the Codex application and Codex
CLI. Initial installation and update acceptance results have not yet been
recorded for this public package. Valid manifests and a published Git repository
are not a substitute for those checks.

For a reproducible plugin issue, use this repository's
[issue tracker](https://github.com/notomio/atlas-plugin/issues). Include the
client name and version, plugin version, installation source, failing step and
sanitized error. Keep access tokens, customer data and private configuration out
of public reports. Contact your Atlas administrator about account access or
tenant permissions.

## License

The files distributed in this plugin package are licensed under [MIT](LICENSE),
copyright 2026 Notom. This license covers the packaged skills, references,
manifests, connector configuration and documentation. It does not license the
hosted Atlas application or MCP server, or grant access to those services.
