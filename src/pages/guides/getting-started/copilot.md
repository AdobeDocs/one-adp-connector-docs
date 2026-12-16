---
title: Install in GitHub Copilot (Beta)
description: Install the beta Adobe for Developers integration and its skills in GitHub Copilot CLI or the GitHub Copilot app.
---

# Install in GitHub Copilot (Beta)

The Adobe for Developers plugin includes the connector and companion [skills](../skills.md) for common Adobe developer workflows. Follow the steps for GitHub Copilot CLI or the GitHub Copilot app.

<InlineAlert variant="info" slots="text"/>

The Adobe for Developers integration with GitHub Copilot is in beta.

## Before you begin

Review the [shared prerequisites](../index.md#before-you-begin). For this guide, use GitHub Copilot CLI or the GitHub Copilot app, signed in.

<InlineAlert variant="info" slots="text"/>

Installing the plugin does not grant additional Adobe access; your existing permissions still apply.

## GitHub Copilot CLI

1. Add the Adobe skills marketplace from a terminal:

   ```shell
   copilot plugin marketplace add adobe/skills
   ```

1. Install the plugin:

   ```shell
   copilot plugin install adobe-for-developers@adobe-skills
   ```

1. Check that the plugin is installed and enabled:

   ```shell
   copilot plugin list
   ```

1. Start a new GitHub Copilot CLI session.
1. Complete Adobe sign-in when prompted.
1. Run `/mcp` inside the session to check that the **Adobe for Developers** server is available.
1. [Verify the installation](#verify-the-installation). Confirm that the companion skills are available and a connector tool returns data matching your Adobe access.

If you are already in a Copilot CLI session, the equivalent installation commands are:

```text
/plugin marketplace add adobe/skills
/plugin install adobe-for-developers@adobe-skills
```

After installing this way, continue from step 3 above.

## GitHub Copilot app

1. Open the GitHub Copilot app and select **Customize** in the sidebar.
1. Select **+ Add > Manage marketplaces**.

   ![GitHub Copilot app Customize page with Manage marketplaces selected in the Add menu](../../assets/installation/copilot-app-manage-marketplaces.png)

1. Enter `https://github.com/adobe/skills` as the source URL and select **Add**.

   ![GitHub Copilot app Manage marketplaces dialog with the Adobe skills repository URL and Add button](../../assets/installation/copilot-app-add-marketplace.png)

1. Wait for the marketplace to sync, then close the **Manage marketplaces** dialog.
1. Search for **Adobe for Developers** on the **Customize** page and select **Install**.

   ![Adobe for Developers plugin in the GitHub Copilot app with its Install button](../../assets/installation/copilot-app-install-plugin.png)

1. Open **Customize > Installed** and confirm that the plugin is enabled.
1. Complete Adobe sign-in when prompted.
1. Start a new session.
1. [Verify the installation](#verify-the-installation).

## Verify the installation

1. Check that the plugin's skills are available:

   * **Copilot CLI:** Run `/skills` in the session.
   * **GitHub Copilot app:** Check the plugin under **Customize > Installed**.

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
* [Install in Claude](claude.md)
* [FAQ](../../support/faq.md)
* [Support](../../support/index.md)
