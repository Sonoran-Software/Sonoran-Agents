# Sonoran Agents

Official plugins and agent workflows for Sonoran CAD, CMS, Radio, and supported game integrations.

The `sonoran-software` plugin combines development tools with signed-in CMS and CAD administration. The smaller `sonoran-customer` plugin focuses on CAD.

## Claude Cowork

1. Open **Customize** in the Claude sidebar and select **Plugins**.
2. Select **Add marketplace**.
3. Enter `Sonoran-Software/Sonoran-Agents`.
4. Install the **Sonoran Software** plugin.

## Claude Code

Add the marketplace and install the plugin from inside Claude Code:

```text
/plugin marketplace add Sonoran-Software/Sonoran-Agents
/plugin install sonoran-software@sonoran-software
```

## Codex

Add the marketplace and install the plugin:

```text
codex plugin marketplace add Sonoran-Software/Sonoran-Agents
codex plugin add sonoran-software@sonoran-software
```

Restart the ChatGPT desktop app after installation, then begin a new chat so the plugin's skills and MCP tools are loaded.

## Updates

The plugin checks the hosted Sonoran release metadata once per active conversation and displays a notice when a newer release is available. This check provides update instructions; it does not install an update.

Claude Code updates installed plugins in the background only when their marketplace has auto-update enabled. Third-party marketplaces such as `sonoran-software` have it disabled by default. To enable it, open `/plugin`, select **Marketplaces**, choose **sonoran-software**, then select **Enable auto-update**. Reload plugins or start a new session to apply a downloaded update. See [Claude Code's update guide](https://code.claude.com/docs/en/discover-plugins#keep-plugins-updated).

For directly installed Codex Git marketplaces, use the explicit refresh below when you need the latest release. See [OpenAI's plugin distribution guide](https://developers.openai.com/plugins/build/plugins#add-a-marketplace-from-the-cli). Updating a hosted MCP server changes its responses after deployment; changing a bundled MCP URL or skill requires an updated plugin installation.

Force an update in Claude Code:

```text
/plugin marketplace update sonoran-software
/plugin update sonoran-software@sonoran-software
/reload-plugins
```

Force an update in Codex:

```text
codex plugin marketplace upgrade sonoran-software
codex plugin add sonoran-software@sonoran-software
```

Restart Codex or ChatGPT and begin a new conversation after updating.

### Latest release 0.3.0

- Connect Sonoran CMS or CAD from Claude and Codex through Sonoran Accounts.
- The first login requests the selected product's read and write permissions together. Reconnect older limited grants to approve the additional scopes. If your previous registration only supports listing communities, add a new connection for that product.
- Use the built-in community servers for supported admin tasks. The developer tool `get_community_connector` returns setup details for either product.

### 0.2.5

- Remove the optional `$schema` field from the Claude plugin manifest to prevent a warning during marketplace sync.

### 0.2.4

- Connect documentation tools to the new public Mintlify MCP at `https://docs.sonoransoftware.com/mcp`.
- Discover the current documentation search and read-only source tools instead of relying on GitBook tool names.

## Developer plugin

- Search current Sonoran product and API documentation.
- Install and configure official game resources.
- Inspect official integration repositories.
- Build custom integrations for Sonoran products.
- Preview and create supported Sonoran CAD API actions with confirmation safeguards.

It includes the public documentation and developer MCPs, plus separate [CMS](https://sonoransoftware.com/mcp/customer/cms) and [CAD](https://sonoransoftware.com/mcp/customer) connectors. Sign in through your host when you need community access. Admin tasks use your existing permissions. API credentials are requested only when a tool requires them and must never be committed to source control.

## Customer plugin

The separate customer plugin connects to CAD through Sonoran Accounts. It retains its own configuration and approval requirements.

## Availability

The GitHub marketplaces in this repository support direct installation in Claude Cowork, Claude Code, and Codex. Public discovery in the universal ChatGPT and Codex plugin directory requires a separate OpenAI submission and review.

## License

This repository is licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE).
