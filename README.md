# Sonoran Agents

Official plugins and agent workflows for Sonoran CAD, CMS, Radio, and supported game integrations.

The repository keeps two distinct products: `sonoran-software` for developers building integrations and `sonoran-customer` for customers administering communities through their Sonoran account.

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

### Latest release: 0.2.5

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

It connects to the Sonoran documentation and developer-action MCPs. API credentials are requested only when a tool requires them and must never be committed to source control.

## Customer plugin

The separate customer plugin signs users in with their Sonoran account. Its first release provides read-only discovery of the CAD communities they can access. Administrative tools will require live product permissions and explicit confirmation.

## Availability

The GitHub marketplaces in this repository support direct installation in Claude Cowork, Claude Code, and Codex. Public discovery in the universal ChatGPT and Codex plugin directory requires a separate OpenAI submission and review.

## License

This repository is licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE).
