---
title: Set up the connector manually
description: Configure a manual MCP connection in Claude Desktop when the plugin's skills are available but the hosted connector does not activate.
---

# Set up the connector manually

Use this fallback only when both conditions apply:

* You use Claude Desktop.
* The plugin's skills are available, but the hosted connector does not activate.

If plugin installation itself fails, [contact support](../../support/index.md). An MCP-only connection is not a complete plugin installation.

## Before you begin

Review the [shared prerequisites and production warning](../index.md#before-you-begin).

* Install a current [Node.js LTS release](https://nodejs.org/) and make sure `npx` is accessible to Claude Desktop.
* Check that your organization's policies allow manual MCP connections.

<InlineAlert variant="warning" slots="text"/>

The plugin's own approval hooks may not apply to a manually configured server. Review client permissions and every proposed change.

## Configure the connection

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
1. Complete Adobe sign-in in the browser when prompted.

## Verify the installation

Follow the [Claude verification steps](claude.md#verify-the-installation). Confirm that the companion skills are available and a connector tool returns data matching your Adobe access.

## Next steps

Use the [skills guide](../skills.md) to choose a workflow. Check the [tool reference](../reference.md) for available operations and inputs.

## Related links

* [Getting started](../index.md)
* [Install in Claude](claude.md)
* [FAQ](../../support/faq.md)
* [Support](../../support/index.md)
