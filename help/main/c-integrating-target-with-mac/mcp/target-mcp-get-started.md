---
solution: Target
product: target
title: Get started with the Adobe Target MCP server
description: Learn how to connect the Adobe Target MCP server to an AI assistant, including prerequisites, client configuration, and troubleshooting.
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
# Get started with the [!DNL Adobe Target] MCP server {#target-mcp-get-started}

>[!BEGINSHADEBOX]

**On this page:** Learn how to connect the [!DNL Adobe Target] MCP server to an AI assistant, verify the connection, and solve common connection issues.

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>The [!DNL Adobe Target] MCP server is available to all customers in **Public Beta**. It is currently supported in **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor**, and **ChatGPT**.

Connecting the [!DNL Adobe Target] MCP server to an AI assistant makes the [!DNL Target] tools available in that assistant, so that activities, audiences, and offers can be inspected and managed through prompts.

>[!IMPORTANT]
>
>The Model Context Protocol (MCP) is an emerging open-source standard and may present security or reliability risks. Adobe MCP server integrations and related documentation are provided "as is," without warranties of any kind.
>
>Connecting MCP clients or servers to Adobe products is a customer-elected configuration, and customers are responsible for evaluating the security and suitability of any MCP integration. Adobe is not responsible for issues arising from misconfiguration, misuse of the MCP, vulnerabilities in third-party implementations, or unintended actions performed through MCP-enabled workflows.
>
>To reduce risk, Adobe encourages testing integrations in a sandbox environment prior to productive use and carefully reviewing and validating all MCP-initiated actions and responses before confirming or relying on them.

## Prerequisites {#mcp-prerequisites}

The following conditions must be met before the [!DNL Adobe Target] MCP server is connected to an MCP client:

* An active [!DNL Adobe Target] license (Adobe Experience Cloud subscription) with an Adobe Experience Platform organization.
* A supported MCP-compatible application (currently Claude Web, Claude Desktop, Claude Code, Cursor, or ChatGPT).
* [!DNL Adobe Target] permissions configured in Adobe Admin Console. The required role depends on the operations to perform:
  * **Observer** role or higher: access to all read-only tools (inspect, report, audit)
  * **Editor** role or higher: access to the read tools and the write tools (create, update)
  * **Approver** role: access to all tools, including activation and deactivation

## Connect the [!DNL Adobe Target] MCP server {#mcp-connect}

Each MCP client registers the server with the same URL, and the first use of a tool completes the authentication.

>[!NOTE]
>
>The [!DNL Adobe Target] MCP server uses OAuth 2.0 for authentication. On the first use of a [!DNL Target] MCP tool, the browser redirects to Adobe Experience Cloud to log in, select the organization, and grant the requested permissions. No static credentials are required.

**To connect from Claude Desktop or Claude Web:**

1. Open the settings of the MCP client and add an MCP server.
1. Enter the server URL: `https://targetmcp.adobe.io/mcp`
1. When prompted, complete the Adobe IMS OAuth login with the Adobe Experience Cloud credentials.
1. After the authentication, all tools are available. To verify the connection, try the prompt "List all active Target activities".

**To connect from Claude Code:**

Add the following to the MCP configuration of Claude Code:

```json
{
  "mcpServers": {
    "adobe-target": {
      "url": "https://targetmcp.adobe.io/mcp"
    }
  }
}
```

On the first use, complete the OAuth browser flow when prompted.

**To connect from Cursor:**

1. Open **Cursor** and navigate to **Settings** > **MCP** > **Add New Global MCP Server**.
1. Add the following configuration:

   ```json
   {
     "mcpServers": {
       "target": {
         "type": "streamable-http",
         "url": "https://targetmcp.adobe.io/mcp"
       }
     }
   }
   ```

1. Save the configuration. The [!DNL Target] MCP server then appears among the available MCP servers.

## Troubleshooting {#mcp-troubleshooting}

+++OAuth flow fails or redirects incorrectly

1. Log out of Adobe Experience Cloud completely.
1. Clear the browser cookies for the adobe.com domains.
1. Retry the authentication flow.
1. Select the correct organization when prompted.
+++

+++Activities or data from the wrong organization appear

1. Log out of Adobe Experience Cloud completely.
1. Disconnect and reconnect the MCP server in the client settings.
1. Select the correct organization carefully during the re-authentication.
+++

+++A tool returns an error message

1. Verify that the user has the [!DNL Adobe Target] role required for the operation (see [Prerequisites](#mcp-prerequisites)). Read-only tools require Observer or higher, write tools require Editor or higher, and activation and deactivation require Approver.
1. Check that the referenced resources (activities, offers, audiences) exist in the organization.
1. Confirm that the activity IDs and other identifiers are correct.
+++

+++Cannot connect to the MCP server

1. Verify the internet connection.
1. Check that the MCP server URL is entered correctly in the client configuration.
1. Remove the server and add it again in the MCP client settings.
+++

## Security and permissions {#mcp-security}

The [!DNL Adobe Target] MCP server can only access the data that the Adobe user account has permission to view or modify. All operations respect the [!DNL Target] role assignments and workspace permissions of that user.

The server requests the following OAuth scopes:

* `AdobeID`: basic Adobe identity
* `openid`: OpenID Connect authentication
* `additional_info.projectedProductContext`: tenant discovery
* `read_organizations`: organization-level operations
* `additional_info.roles`: role-based access control

OAuth tokens are validated against Adobe IMS on each request and are not stored persistently by the MCP server. All communication uses HTTPS.

## Related resources {#mcp-get-started-related}

* [Overview](target-mcp.md)
* [Use cases and walkthroughs](target-mcp-use-cases.md)
* [MCP server tools reference](target-mcp-tools-reference.md)
* [Model Context Protocol documentation](https://modelcontextprotocol.io/introduction){target="_blank"}
* [[!DNL Adobe Target] Admin API reference](https://developers.adobe.com/target/administer/admin-api/){target="_blank"}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-mcp-target-mcp-get-started.md}}
