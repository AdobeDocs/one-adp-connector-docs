---
title: Install in Claude
description: Install the Adobe for Developers plugin and its skills in Claude Code or Claude Desktop.
---

# Install in Claude

The Adobe for Developers plugin includes the connector and companion [skills](../skills.md) for common Adobe developer workflows. Follow the steps for Claude Desktop or Claude Code.

## Before you begin

Review the [shared prerequisites](../index.md#before-you-begin). For this guide, use Claude Desktop or Claude Code, signed in.

<InlineAlert variant="info" slots="text"/>

Installing the plugin does not grant additional Adobe access; your existing permissions still apply.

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

## Set up the connector manually

If you use Claude Desktop and the plugin's skills are available but the connector does not activate, follow the [manual setup guide](manual-setup.md). This fallback is not a replacement for installing the plugin.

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

## Next steps

Use the [skills guide](../skills.md) to choose a workflow. Check the [tool reference](../reference.md) for available operations and inputs.

## Related links

* [Getting started](../index.md)
* [Install in GitHub Copilot (Beta)](copilot.md)
* [Set up the connector manually](manual-setup.md)
* [FAQ](../../support/faq.md)
* [Support](../../support/index.md)
