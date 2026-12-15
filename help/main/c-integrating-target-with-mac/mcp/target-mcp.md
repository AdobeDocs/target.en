---
solution: Target
product: target
title: Adobe Target MCP server overview
description: Learn what the Adobe Target MCP server is, what it can do, and how it connects Target to an AI assistant.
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

>[!BEGINSHADEBOX]

**On this page:** Learn what the [!DNL Adobe Target] MCP server is, what it can do, and how it connects [!DNL Target] to an AI assistant.

>[!ENDSHADEBOX]

The [!DNL Adobe Target] MCP integration gives an AI assistant direct access to A/B tests and personalization activities, to inspect, analyze, and manage them. The experimentation and personalization data of [!DNL Target] becomes available through workflows in plain language: auditing the experiment portfolio, reviewing performance reports, exploring audiences and offers, creating activities, and making updates, without navigating the UI or writing API calls.

>[!AVAILABILITY]
>
>The [!DNL Adobe Target] MCP server is currently supported in **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor**, and **ChatGPT**. Support for additional MCP-compatible applications will be added in future releases.

## What is the Model Context Protocol? {#mcp-overview}

Marketing and optimization teams increasingly rely on chat-based applications and developer tools, such as Anthropic Claude, OpenAI ChatGPT, Cursor, and Microsoft Copilot Studio, for their day-to-day work. These applications support the **Model Context Protocol (MCP)**, an open standard that lets applications expose back-end tools to large language models (LLMs) in a uniform way.

[!DNL Adobe Target] provides an MCP server that makes experimentation and personalization operations available inside any MCP-compatible application. [!DNL Adobe Target] acts as the decisioning and execution layer, and the AI assistant handles reasoning and explanation. Teams then reach optimization insights without navigating several product screens or writing queries against the [!DNL Adobe Target] REST API.

>[!IMPORTANT]
>
>The Model Context Protocol (MCP) is an emerging open-source standard and may present security or reliability risks. Adobe MCP server integrations and related documentation are provided "as is," without warranties of any kind.
>
>Connecting MCP clients or servers to Adobe products is a customer-elected configuration, and customers are responsible for evaluating the security and suitability of any MCP integration. Adobe is not responsible for issues arising from misconfiguration, misuse of the MCP, vulnerabilities in third-party implementations, or unintended actions performed through MCP-enabled workflows.
>
>To reduce risk, Adobe encourages testing integrations in a sandbox environment prior to productive use and carefully reviewing and validating all MCP-initiated actions and responses before confirming or relying on them.

## Key capabilities {#mcp-capabilities}

The [!DNL Adobe Target] MCP server provides read and write access to activities, audiences, offers, and the implementation configuration. The integration supports the following tasks:

* **Inspect and audit experiments**: get the status, performance, change history, and QA preview links of any activity without navigating the UI.
* **Analyze results**: retrieve performance, revenue, and A4T reports for A/B, XT, AP, and Auto-Target activities.
* **Explore activities**: list, inspect, and analyze A/B and XT activities.
* **Create and update activities**: create A/B and Experience Targeting activities, update configurations, manage traffic splits, add or remove variants, and control the activity state (activate, pause, deactivate).
* **Explore and manage audiences and offers**: list, inspect, create, and update audiences, HTML offers, and JSON offers.
* **Manage Recommendations**: list, inspect, create, and update criteria, collections, designs, promotions, and exclusions, and search the product catalog. This requires a [!DNL Target Premium] entitlement.
* **Audit the implementation**: review the at.js settings, the response tokens, and the revision history of each entity.

The [!DNL Adobe Target] MCP server exposes 62 tools in 11 categories, from activity creation and reporting to audience management, QA previews, and Recommendations configuration. For the complete parameter reference, see [MCP server tools reference](target-mcp-tools-reference.md).

For examples of tasks with the [!DNL Adobe Target] MCP server, including step-by-step prompt walkthroughs, see [Use cases and walkthroughs](target-mcp-use-cases.md).

For the connection of the [!DNL Adobe Target] MCP server to an AI assistant, including prerequisites, client-specific configuration, and troubleshooting, see [Get started](target-mcp-get-started.md).

## Frequently asked questions {#mcp-faq}

+++Which MCP clients are supported?

The [!DNL Adobe Target] MCP server is currently available for **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor**, and **ChatGPT**. Support for additional MCP-compatible applications may be added in future releases.
+++

+++Which [!DNL Adobe Target] objects are available through MCP?

The MCP server gives access to activities (A/B, XT, AP), audiences, offers, properties, mboxes, response tokens, the at.js configuration, A4T reports, the revision history of entities, and the Recommendations configuration (criteria, collections, designs, promotions, exclusions, and catalog search). Its 62 tools cover read and write operations. The Recommendations tools require a [!DNL Target Premium] entitlement and are not available on other accounts.
+++

+++Can the MCP server create or modify activities?

Yes. The MCP server supports write operations, including creating A/B and Experience Targeting activities, updating activity configurations, managing traffic splits, adding or removing variants, and activating, pausing, and deactivating activities. Write operations require the Editor role or higher, and activation and deactivation require the Approver role.
+++

+++Is developer access required to use the MCP server?

No. The MCP server is designed for marketing and technical personas. Marketers interact with it through natural language prompts in any supported MCP client, and developers can use it in tools such as Claude Code or Cursor.
+++

+++Is [!DNL Adobe Target] data sent to the MCP client provider?

When a prompt is submitted, the MCP client may send relevant context, including [!DNL Adobe Target] data returned by the MCP server, to its model for processing. Review the privacy and data-handling policies of the MCP client provider before connecting to production data. The data handling of Adobe is governed by the [Adobe Privacy Policy](https://www.adobe.com/privacy.html) and the [Data Protection Terms](https://www.adobe.com/go/dpt-ww).
+++

+++Can write operations cause unintended changes to live activities?

Write tools include safety annotations and confirmation gates, so no state-changing action runs without an explicit confirmation from the user. Adobe recommends testing integrations in a sandbox environment before using write tools in production, and carefully reviewing all MCP-initiated actions before confirming them.
+++

+++Which permissions are required in [!DNL Adobe Target]?

The **Observer** role or higher grants access to all read-only tools. The **Editor** role or higher is required for write tools (create, update). The **Approver** role is required for state-change tools (activate, deactivate). In case of doubt about the current access level, contact the [!DNL Adobe Target] administrator.
+++

+++Can the MCP server work across several Target organizations or properties?

The MCP server limits operations to the organization associated with the authenticated Adobe IMS credentials. With access to several properties within that organization, the `list_target_properties` tool lists them, and the following requests can be filtered by property.
+++

## Related resources {#mcp-related}

* [Get started](target-mcp-get-started.md)
* [Use cases and walkthroughs](target-mcp-use-cases.md)
* [MCP server tools reference](target-mcp-tools-reference.md)
* [Model Context Protocol documentation](https://modelcontextprotocol.io/introduction){target="_blank"}
* [[!DNL Adobe Target] Admin API reference](https://developers.adobe.com/target/administer/admin-api/){target="_blank"}
* [Cursor documentation](https://docs.cursor.com/){target="_blank"}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-mcp-target-mcp.md}}
