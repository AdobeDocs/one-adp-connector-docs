---
title: Getting started with the Adobe for Developers plugin
description: Install the Adobe for Developers plugin in a supported client to search docs, manage projects, and configure events.
---

# Getting started

Search Adobe documentation and build with Adobe APIs from your AI coding agent.
Once installed, you can search [Adobe's developer documentation](https://developer.adobe.com/), set up APIs, credentials, I/O Events, and start and deploy App Builder apps by describing what you want.

## Before you begin

* An Adobe account with access to the organization and services you want to use.
* A supported desktop app or CLI, signed in. Choose Claude Desktop, Claude Code, GitHub Copilot CLI, or the GitHub Copilot app.

<InlineAlert variant="warning" slots="text"/>

The connector uses a production endpoint, not a sandbox. Start with read-only requests and use a dedicated test project for changes.

Installing the plugin does not grant additional Adobe access. Your existing permissions still apply.

## Install the plugin

Choose an installation guide for your desktop app or CLI.

<Product-Card slots="icon, heading, text, buttons" repeat="2" />

![Claude icon](../assets/Claude_AI_symbol.svg)

### Claude

Install the plugin in Claude Code or Claude Desktop.

* [Install in Claude](getting-started/claude.md)

![GitHub icon](../assets/github.png)

### GitHub Copilot

Install the plugin in GitHub Copilot CLI or the GitHub Copilot app.

* [Install in GitHub Copilot](getting-started/copilot.md)

## If the Claude Desktop connector does not activate

If the plugin's skills are available but the hosted connector does not activate, [set up the connector manually](getting-started/manual-setup.md). This fallback is not a replacement for installing the plugin.
