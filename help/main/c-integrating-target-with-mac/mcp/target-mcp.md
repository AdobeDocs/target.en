---
solution: Target
product: target
title: Adobe Target MCP server overview
description: Learn what the Adobe Target MCP server is, its key capabilities, and how it connects to your AI assistant.
feature: Integrations
topic: Experimentation, Personalization, Artificial Intelligence
role: User, Developer
level: Beginner, Intermediate
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
---
# [!DNL Adobe Target] MCP server {#target-mcp}

The [!DNL Adobe Target] MCP integration lets you inspect, analyze, and manage A/B tests and personalization activities directly from your AI assistant. Turn [!DNL Target]'s experimentation and personalization data into plain-language workflows — audit your experiment portfolio, review performance reports, explore audiences and offers, create activities, and make updates without navigating the UI or writing API calls.

>[!AVAILABILITY]
>
>The [!DNL Adobe Target] MCP server is currently supported in **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor**, and **ChatGPT**. Support for additional MCP-compatible applications will be added in future releases.


## What is the Model Context Protocol? {#mcp-overview}

Marketing and optimization teams increasingly rely on chat-based applications and developer tools — such as Anthropic Claude, OpenAI ChatGPT, Cursor, and Microsoft Copilot Studio — to streamline their day-to-day work. These applications support the **Model Context Protocol (MCP)**, an open standard that lets applications expose back-end tools to large language models (LLMs) in a uniform way.

[!DNL Adobe Target] now provides an MCP server that surfaces experimentation and personalization operations directly inside any MCP-compatible application. [!DNL Adobe Target] acts as the decisioning and execution layer while the AI assistant handles reasoning and explanation — giving teams faster access to optimization insights without navigating multiple product screens or writing queries against the [!DNL Adobe Target] REST API.


>[!IMPORTANT]
>
>The Model Context Protocol (MCP) is an emerging open-source standard and may present security or reliability risks. Adobe MCP server integrations and related documentation are provided "as is," without warranties of any kind.
>
>Connecting MCP clients or servers to Adobe products is a customer-elected configuration, and customers are responsible for evaluating the security and suitability of any MCP integration. Adobe is not responsible for issues arising from misconfiguration, misuse of the MCP, vulnerabilities in third-party implementations, or unintended actions performed through MCP-enabled workflows.
>
>To reduce risk, Adobe encourages testing integrations in a sandbox environment prior to productive use and carefully reviewing and validating all MCP-initiated actions and responses before confirming or relying on them.

## Key capabilities {#mcp-capabilities}

The [!DNL Adobe Target] MCP server provides both read and write access to activities, audiences, offers, and implementation configuration. With the integration, you can:

* **Inspect and audit experiments** - Get status, performance, change history, and QA preview links for any activity without navigating the UI.
* **Analyze results** - Retrieve performance, revenue, and A4T reports for A/B, XT, AP, and Auto-Target activities.
* **Explore activities** - List, inspect, and analyze A/B and XT activities.
* **Create and update activities** - Create new A/B and Experience Targeting activities, update configurations, manage traffic splits, add or remove variants, and control activity state (activate, pause, deactivate).
* **Explore and manage audiences and offers** - List, inspect, create, and update audiences, HTML offers, and JSON offers.
* **Manage Recommendations** - List, inspect, create, and update criteria, collections, designs, promotions, and exclusions, and search the product catalog. Requires a Target Premium entitlement.
* **Audit implementation** - Review at.js settings, response tokens, and per-entity revision history.

The [!DNL Adobe Target] MCP server exposes 62 tools across 11 categories — from activity creation and reporting to audience management, QA previews, and Recommendations configuration. For the complete parameter reference, see [MCP server tools reference](target-mcp-tools-reference.md).

To explore what you can do with the [!DNL Adobe Target] MCP server — including step-by-step prompt walkthroughs — see [Use cases and walkthroughs](target-mcp-use-cases.md).

To connect the [!DNL Adobe Target] MCP server to your AI assistant — including prerequisites, client-specific configuration, and troubleshooting — see [Get started](target-mcp-get-started.md).

## Frequently asked questions {#mcp-faq}

+++Which MCP clients are supported?

The [!DNL Adobe Target] MCP server is currently available for **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor**, and **ChatGPT**. Support for additional MCP-compatible applications may be added in future releases.
+++

+++What [!DNL Adobe Target] objects can I access via MCP?

You can access and manage activities (A/B, XT, AP), audiences, offers, properties, mboxes, response tokens, at.js configuration, A4T reports, entity revision history, and Recommendations configuration (criteria, collections, designs, promotions, exclusions, and catalog search). The MCP server exposes 62 tools covering both read and write operations. Recommendations tools require a Target Premium entitlement and are not available on non-Premium accounts.
+++

+++Can the MCP server create or modify activities?

Yes. The MCP server supports write operations including creating A/B and Experience Targeting activities, updating activity configurations, managing traffic splits, adding or removing variants, activating, pausing, and deactivating activities. Editor role or higher is required for write operations; Approver role is required for activation and deactivation.
+++

+++Do I need developer access to use the MCP server?

No. The MCP server is designed for both marketing and technical personas. Marketers can interact with it using natural language prompts in any supported MCP client, while developers can use it in tools like Claude Code or Cursor.
+++

+++Is my [!DNL Adobe Target] data sent to the MCP client provider?

When you submit a prompt, the MCP client may send relevant context (including [!DNL Adobe Target] data returned by the MCP server) to its model for processing. Review the privacy and data-handling policies of your MCP client provider before connecting to production data. Adobe's data handling is governed by the [Adobe Privacy Policy](https://www.adobe.com/privacy.html) and [Data Protection Terms](https://www.adobe.com/go/dpt-ww).
+++

+++Can write operations cause unintended changes to live activities?

Write tools include safety annotations and confirmation gates so that no state-changing action is executed without explicit user confirmation. Adobe recommends testing integrations in a sandbox environment before using write tools in production, and carefully reviewing all MCP-initiated actions before confirming them.
+++

+++What permissions do I need in [!DNL Adobe Target]?

**Observer** role or higher grants access to all read-only tools. **Editor** role or higher is required for write tools (create, update). **Approver** role is required for state-change tools (activate, deactivate). Contact your [!DNL Adobe Target] administrator if you are unsure about your current access level.
+++

+++Can I use the MCP server across multiple Target organizations or properties?

The MCP server scopes operations to the organization associated with your authenticated Adobe IMS credentials. If you have access to multiple properties within that organization, you can query by property using the `list_target_properties` tool and filter subsequent requests accordingly.
+++

## Related resources {#mcp-related}

* [Get started](target-mcp-get-started.md)
* [Use cases and walkthroughs](target-mcp-use-cases.md)
* [MCP server tools reference](target-mcp-tools-reference.md)
* [Model Context Protocol documentation](https://modelcontextprotocol.io/introduction){target="_blank"}
* [[!DNL Adobe Target] Admin API reference](https://developers.adobe.com/target/administer/admin-api/){target="_blank"}
* [Cursor documentation](https://docs.cursor.com/){target="_blank"}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-mcp-target-mcp.md}}
