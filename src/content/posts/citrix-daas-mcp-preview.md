---
title: "Citrix DaaS has an MCP server in preview, and the tools are read-only"
description: "Citrix's DaaS MCP server is in preview, hosted in Citrix Cloud, and the tools only read. What the docs actually say, and how I'd start if I tried it."
ogImage: ../../assets/images/post-citrix-daas-mcp-preview.webp
ogImageAlt: "A cartoon bearded man in a baseball cap and headphones studies a monitoring dashboard with an AI assistant, a magnifying glass, an eye icon, a lock, and a sticky note that says LOOK, DON'T TOUCH, with a green soda bottle beside him."
pubDatetime: 2026-12-01T14:00:00.000Z
updated: 2026-11-29T14:00:00.000Z
author: Jamie Terrell
tags:
  - Citrix
  - Citrix DaaS
  - MCP
  - AI
  - Beginner
level: beginner
topic: Citrix
draft: false
unlisted: true
---

So I'm still early with AI in my day-to-day work, and I've got one rule I don't bend. Read-only first. Look around, ask questions, and don't change anything until I understand what the tool can actually do.

Citrix's November 2026 What's new page lists the Citrix DaaS MCP Server Cloud as available in preview. The docs were last published November 25, 2026. MCP, the Model Context Protocol, is how an AI assistant connects to a tool. Here, the tool is your Citrix DaaS environment.

## What it actually is

Per Citrix's [Citrix DaaS MCP Server Cloud](https://docs.citrix.com/us/en/citrix-daas/monitor/citrix-daas-mcp-cloud.html) page, the server is hosted in Citrix Cloud. Once an MCP-capable AI client is connected, you can query site information, investigate session and machine issues, and retrieve performance data in natural language.

Citrix says the server provides 28 tools. All of them are read-only queries and diagnostics, including one tool that runs the built-in VDA health check. No tool changes the configuration or state of your Citrix DaaS environment. The [What's new](https://docs.citrix.com/us/en/citrix-daas/whats-new-node/whats-new.html) page says the same thing. The server exposes read and diagnostic tools only, and it uses a Citrix Cloud service principal to control access.

If you run on-premises sites, Citrix also documents a Citrix DaaS MCP Server Local option. This post is about the Cloud server only. I haven't used the Local one, and I'm not going to describe it from the title alone.

## How it works

You don't point the AI client straight at Citrix Cloud. A local helper, `@citrix/mcp-daas-proxy`, runs as a stdio process on the machine that has the AI client. The helper exchanges the service principal Client ID and Client Secret for a short-lived token from Citrix Cloud. It forwards each request to the MCP server over HTTPS, and it renews the token automatically before it expires. The MCP server validates the token against the Customer ID in the request, then calls the Citrix DaaS APIs.

![The same cartoon man in a cap smiles and points at a four-step flow: a laptop labeled AI, a helper box, a cloud, and a DaaS cluster, with locks and keys on the arrows.](../../assets/images/post-citrix-daas-mcp-preview-inline-1.webp)

A few details from the same page I'd want written down before I tried this:

- Citrix Cloud enforces the role of the service principal on every API call. With a read-only role, any operation beyond reading is rejected. Citrix recommends a read-only role, such as Read Only Administrator scoped to DaaS.
- The tool catalog is fixed. Power actions, session controls, and catalog or delivery group changes are not available.
- Every request is bound to the Customer ID in the service URL. Access to other Citrix Cloud accounts is not possible.
- All traffic uses HTTPS, TLS 1.2 or later.
- By default, the Client Secret is stored in the AI client configuration. Citrix recommends storing it in the OS credential vault instead. That vault is Windows Credential Manager or the Linux Secret Service.

## What you can ask

Citrix's own example questions are the kind of thing I'd already be clicking through in Monitor:

- Why did the logon fail for this user?
- Show me the session performance metrics for this user
- Show me machines stuck on boot in the past hour
- Which machines are in maintenance mode?
- Which multi-session VDAs are the most loaded right now?
- Why did this session launch fail, given a transaction ID?

The tools are grouped the way you'd expect if you already live in Monitor and Studio: site overview, Delivery Groups, Machine Catalogs, VDA machines, sessions, users and endpoints, session launch transactions, and advanced queries against the Citrix Monitor OData service.

I'm not going to list every tool. We'd be here all day. The official page has the full catalog.

## What you need to try it

To try this, you need:

- Citrix DaaS
- A Windows or Linux machine running an AI client
- Node.js 24 LTS (recommended) or Node.js 22 LTS
- A Citrix Cloud service principal
- Administrator permissions in Citrix Cloud to create that service principal
- Outbound HTTPS on port 443 to the hosts Citrix lists

No inbound ports, no VPN, and no changes to your Citrix environment are required.

The documented AI clients are Claude Code, Codex CLI, and MCP Inspector. MCP Inspector is there to verify the connection. Citrix also describes a manual setup for other AI clients. I haven't hooked any of this up yet, so I'm not going to walk through an install I haven't done. The official page has the steps.

The US region endpoint is `copilot.cloud.com`. The EU region uses `copilot-eu.cloud.com`.

Citrix recommends setting the service principal expiry to no more than 60 days, and rotating secrets at least every 60 days. If you revoke the service principal, new tokens are blocked immediately. A token already issued remains valid for up to one hour.

The built-in VDA health check tool is optional, and it needs more than a read-only role. The service principal needs the Perform Built-In Scripted Task on Machines/Sessions permission, and you have to meet that feature's prerequisites.

Word of warning on telemetry. I'd want this in writing before I pointed an AI client at a site. The helper and the MCP server do not collect telemetry from user devices. For each tool call, the service records the time, tool name, outcome, AI client user agent, Customer ID, and the Citrix Cloud user ID from the access token. With a service principal, that user ID is the administrator who created the service principal. Citrix says the data stored in Citrix Cloud is used to measure adoption, improve reliability, and performance.

## Limits and caveats

This feature is in preview. Treat it that way. I wouldn't build a production process around it yet.

A few limits from the docs I'd keep in mind:

- `get_session_metrics` and `get_endpoint_metrics` return data for the last 2 hours only.
- `get_connection_failures` supports up to 7 days by username. The tool description also says it can look back up to 90 days by transaction ID.
- `run_dynamic_odata` returns a maximum of 10,000 rows per query.
- Tools that retrieve configuration details have a limit of up to 500, and machine and session lists may be truncated. Citrix says to add filters, such as Delivery Group, catalog, state, or time window, or use the Monitor OData API for full exports.
- Each server is bound to one Customer ID, and the tool names are identical across servers, so enable only one server per AI session.
- An expired service principal returns the same error as an incorrect Client Secret. The helper includes a doctor command that tests the connection stage by stage. Citrix says the output never includes the Client Secret or tokens.

## How I'd start

I haven't connected this to a DaaS site, in a lab or anywhere else. When I do, I'd start with a tightly scoped service principal, a read-only role, and the Client Secret in the OS vault, not sitting in a config file.

The first question I'd ask is one I can already answer in Monitor, like which machines are in maintenance mode, just to see whether the answer matches what I already know.

![The cartoon man in a cap compares an AI chat window on one monitor with a matching operations dashboard on the other, a green check mark floating above both screens.](../../assets/images/post-citrix-daas-mcp-preview-inline-2.webp)

## Sources

- Citrix, [Citrix DaaS MCP Server Cloud](https://docs.citrix.com/us/en/citrix-daas/monitor/citrix-daas-mcp-cloud.html) (last published November 25, 2026)
- Citrix, [What's new](https://docs.citrix.com/us/en/citrix-daas/whats-new-node/whats-new.html), November 2026 section (last published November 25, 2026)

## Bottom Line

Citrix DaaS MCP Server Cloud is in preview. It's hosted in Citrix Cloud. MCP-capable AI clients connect through a local helper, and the tools are read-only queries and diagnostics. Access is a Citrix Cloud service principal, and Citrix recommends a read-only role. I haven't tried it yet. When I do, I'll start there. Look, don't touch, and check the answer against Monitor.
