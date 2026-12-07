---
title: Install the plugin in Claude
description: Install the Adobe for Developers plugin and its skills in Claude Code or Claude Desktop.
---

# Install in Claude

The Adobe for Developers plugin includes the connector and companion [skills](../skills.md) for common Adobe developer workflows. Follow the steps for Claude Desktop or Claude Code.

## Before you begin

* An Adobe account with access to the organization and services you want to use.
* Claude Desktop or Claude Code, signed in.

<InlineAlert variant="warning" slots="text"/>

The connector uses a production endpoint, not a sandbox. Start with read-only requests and use a dedicated test project for changes.

Installing the plugin does not grant additional Adobe access. Your existing permissions still apply.

## Claude Desktop

1. Open Claude Desktop and select **Customize**.
1. Open **Plugins**, then select **+ Add > Add marketplace**.

   ![Claude Desktop Customize page with Add marketplace selected in the Plugins menu](../../assets/installation/claude-desktop-add-marketplace.png)

1. Enter `https://github.com/adobe/skills` as the repository URL and press Enter. Select **Sync**.

   ![Claude Desktop Add marketplace dialog with the Adobe skills repository URL and Sync button](../../assets/installation/claude-desktop-sync-marketplace.png)

1. Search for **Adobe for Developers**. Select **Add**, then **Continue** to complete the installation.

   ![Adobe for Developers plugin in the Claude Desktop marketplace with its Add button](../../assets/installation/claude-desktop-install-plugin.png)

1. Complete Adobe sign-in when prompted.
1. Start a new chat and [verify the installation](#verify-the-installation).

If the plugin's skills are available but the connector does not activate, [set up the connector manually](#set-up-the-connector-manually). This fallback is not a replacement for installing the plugin.

## Claude Code

1. Add the Adobe skills marketplace from a terminal:

   ```shell
   claude plugin marketplace add adobe/skills
   ```

1. Install the plugin:

   ```shell
   claude plugin install adobe-for-developers@adobe-skills
   ```

1. Check that the plugin is installed and enabled:

   ```shell
   claude plugin list
   ```

1. Start a new Claude Code session.
1. Complete Adobe sign-in when prompted.
1. [Verify the installation](#verify-the-installation). Confirm that the companion skills are available and a connector tool returns data matching your Adobe access.

If you are already in a Claude Code session, the equivalent installation commands are:

```text
/plugin marketplace add adobe/skills
/plugin install adobe-for-developers@adobe-skills
```

After installing this way, continue from step 3 above.

## Verify the installation

1. Check that the plugin's skills are available:

   * **Claude Code:** Type `/` and look for skills with the `adobe-for-developers:` prefix.
   * **Claude Desktop:** Open the installed plugin and check its skills list.

1. Start a new chat and make a read-only request:

   > Use Adobe for Developers to list the Adobe organizations I can access, without creating or changing anything.

1. Choose an organization, then ask the plugin to list its projects.
1. Confirm that a connector tool runs and returns real data matching your expected access. An installed plugin alone does not prove that the connector is authenticated and working.

<InlineAlert variant="warning" slots="text"/>

Before any write operation, verify the target organization and test project. Review proposed changes and approval prompts because client approval behavior varies.

## Set up the connector manually

Use this fallback only when both conditions apply:

* You use Claude Desktop.
* The plugin's skills are available, but the hosted connector does not activate.

If plugin installation itself fails, [contact support](../../support/index.md). An MCP-only connection is not a complete plugin installation.

Before you begin:

* Install a current [Node.js LTS release](https://nodejs.org/) and make sure `npx` is accessible to Claude Desktop.
* Check that your organization's policies allow manual MCP connections.

<InlineAlert variant="warning" slots="text"/>

The plugin's own approval hooks may not apply to a manually configured server. Review client permissions and every proposed change.

1. Locate `claude_desktop_config.json`:

   * **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
   * **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

1. Create the file if it is absent. If it already exists, back it up and add the connection inside its existing `mcpServers` object. Preserve other servers and avoid adding a duplicate Adobe for Developers connection.

   For a new file, use this complete configuration:

   ```json
   {
     "mcpServers": {
       "adobe-for-developers": {
         "command": "npx",
         "args": [
           "mcp-remote@latest",
           "https://adp-connector.adobe.io/mcp"
         ]
       }
     }
   }
   ```

1. Save valid JSON without comments or trailing commas. On first use, `npx` may need network access to download `mcp-remote`.
1. Fully quit Claude Desktop, rather than only closing its window, and reopen it. On macOS, use **Command + Q**.
1. Complete Adobe sign-in in the browser when prompted, then repeat the [verification steps](#verify-the-installation).

[Back to Getting started](../index.md)
