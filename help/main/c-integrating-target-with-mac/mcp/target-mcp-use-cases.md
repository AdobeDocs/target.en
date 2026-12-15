---
solution: Target
product: target
title: Use cases and walkthroughs for the Adobe Target MCP server
description: Explore common use cases and step-by-step prompt walkthroughs for the Adobe Target MCP server.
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
# Use cases and walkthroughs for the [!DNL Adobe Target] MCP server {#target-mcp-use-cases}

>[!BEGINSHADEBOX]

**On this page:** Learn which tasks the [!DNL Adobe Target] MCP server performs from natural-language prompts, with example prompts and the tools that the AI assistant uses.

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>The [!DNL Adobe Target] MCP server is available to all customers in **Public Beta**. It is currently supported in **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor**, and **ChatGPT**.

The [!DNL Adobe Target] MCP server handles tasks expressed as natural-language prompts, from quick lookups to multi-step analysis and reporting.

>[!IMPORTANT]
>
>The Model Context Protocol (MCP) is an emerging open-source standard and may present security or reliability risks. Adobe MCP server integrations and related documentation are provided "as is," without warranties of any kind.
>
>Connecting MCP clients or servers to Adobe products is a customer-elected configuration, and customers are responsible for evaluating the security and suitability of any MCP integration. Adobe is not responsible for issues arising from misconfiguration, misuse of the MCP, vulnerabilities in third-party implementations, or unintended actions performed through MCP-enabled workflows.
>
>To reduce risk, Adobe encourages testing integrations in a sandbox environment prior to productive use and carefully reviewing and validating all MCP-initiated actions and responses before confirming or relying on them.

## Use cases {#mcp-use-cases}

The following example prompts cover the main tasks of the [!DNL Adobe Target] MCP server:

| Goal | Example prompt |
|---|---|
| **Experiment status audit** | "What A/B tests are currently active on the homepage? Show me status, traffic allocation, and how long each has been running." |
| **Performance review** | "Show me all active tests that have reached statistical significance — which experiences are winning?" |
| **Revenue analysis** | "Get the orders and revenue report for activity AT4821 and summarize which experience is driving the most revenue per visitor." |
| **A4T reporting** | "Pull the A4T report for my checkout optimization test and summarize the Analytics-side conversion data." |
| **Activity insights** | "Get insights for my 'Summer Sale Banner' test — what does performance look like and are there any anomalies?" |
| **Audience management** | "List all audiences targeting mobile users and show me which activities they are associated with." |
| **QA and preview** | "Generate QA preview URLs for activity 12345 so I can review all variants before activating." |
| **Implementation audit** | "What version of at.js is configured, and what response tokens are currently active?" |
| **Change audit** | "Show me all changes made to activity 98765 in the last 30 days and who made them." |
| **Create an A/B test** | "Create an A/B test called 'Homepage Hero Image Test' with two experiences: 'Control' and 'Variant' targeting the homepage-hero mbox." |
| **Create an offer** | "Create an HTML offer called 'Summer Sale Banner' with a '20% off all summer items' promotional banner." |
| **Build an audience** | "Create an audience called 'Mobile Visitors from California' targeting mobile users in CA." |
| **Create an XT activity** | "Create an Experience Targeting activity called 'Geo Personalization' that shows different hero banners to visitors from different regions." |
| **Schedule an activity** | "Update the schedule for activity 12345 to start on June 1st and end on June 30th." |
| **Activate or pause** | "Activate activity 12345" or "Pause the Homepage Hero Test." |
| **Update traffic split** | "Change the traffic split for activity 12345 to 70% Control and 30% Variant A." |
| **Add a variant** | "Add a new variant called 'Holiday Theme' to A/B activity 12345 using offer 67890." |

<!-- | **Recommendations review** | "List all Recommendations criteria configured in this account and summarize the algorithm types in use." | -->

## Use case walkthroughs {#mcp-use-case-walkthroughs}

Each walkthrough gives a prompt for a common task and the tool that the AI assistant uses to complete it.

+++Create an A/B test

**Prompt:**
"Create an A/B test called 'Homepage Hero Image Test' with two experiences: 'Control' showing the current hero and 'Variant' showing a new summer-themed hero image. Target the homepage mbox."

The AI assistant uses the `create_ab_activity` tool to create the activity with the described configuration. The tool returns the ID of the new activity and a confirmation of the created experiences.

+++

+++Check the performance of an activity

**Prompt:**
"Show me the performance metrics for my 'Checkout Flow Optimization' activity over the last 30 days."

The AI assistant uses `get_ab_performance_report` or `get_xt_performance_report`, depending on the activity type, to retrieve the conversion rates, visitor counts, and other metrics for the specified time window.

+++

+++Manage offers

**Prompt:**
"Create an HTML offer called 'Summer Sale Banner' with a promotional banner that says '20% off all summer items'."

The AI assistant uses the `create_target_offer` tool to create the offer with the specified HTML content, and returns a confirmation with the ID of the new offer.

+++

+++Build an audience

**Prompt:**
"Create an audience called 'Mobile Visitors from California' that targets users on mobile devices located in California."

The AI assistant uses the `create_target_audience` tool with targeting rules derived from the description.

+++

+++Generate QA preview links

**Prompt:**
"Generate preview URLs for activity 12345 so I can test each experience."

The AI assistant uses the `preview_activity` tool to generate clickable URLs that bypass audience targeting, so each experience can be viewed directly in the browser.

+++

+++Create an Experience Targeting activity

**Prompt:**
"Create an Experience Targeting activity called 'Geo Personalization' that shows different hero banners to visitors from different regions."

The AI assistant uses `create_xt_activity` to build the activity, with an audience-based experience mapping that follows the described regions.

+++

+++Schedule an activity

**Prompt:**
"Update the schedule for activity 12345 to start on May 1st and end on May 31st."

The AI assistant uses the `update_activity_schedule` tool to apply the new start and end dates to the activity.

+++

## Related resources {#mcp-use-cases-related}

* [Overview](target-mcp.md)
* [Get started](target-mcp-get-started.md)
* [MCP server tools reference](target-mcp-tools-reference.md)
* [Model Context Protocol documentation](https://modelcontextprotocol.io/introduction){target="_blank"}
* [[!DNL Adobe Target] Admin API reference](https://developers.adobe.com/target/administer/admin-api/){target="_blank"}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-mcp-target-mcp-use-cases.md}}
