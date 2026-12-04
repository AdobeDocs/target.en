---
keywords: allowlist;remote offer;administration;URL patterns;validation;activities;offers;wildcard;regex
description: Learn how to view, search, add, and delete allowlisted URLs for remote offers in the Adobe Target Administration section, including validation behavior and account-wide scope.
title: Allowlisted URLs
feature: Administration & Configuration
topic: Implementation
role: Admin
level: Intermediate
solution: Target
product: Target
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
---
# Allowlisted URLs {#allowlisted-urls}

>[!BEGINSHADEBOX]

**On this page:** Learn how to view, search, add, and delete the allowlisted URL patterns for remote offers.

>[!ENDSHADEBOX]

Allowlisted URLs define the trusted URL patterns where an organization can create and run [!DNL Adobe Target] experiences, including when remote or redirect offers are used. The list works alongside [host management](/help/main/administrating-target/hosts.md) and [environments](/help/main/administrating-target/environments.md), but applies specifically to the allowed remote offer URL patterns and related validations.

To manage allowlisted URLs, click **[!UICONTROL Administration]** > **[!UICONTROL Allowlisted URLs]**.

![Allowlisted URLs page showing URL list, search field, and Add URL control](../administrating-target/assets/allowlist-1.png)

## Manage allowlisted URLs {#add-url}

The main table lists each allowlisted pattern in a single column. Supported entries can include exact URLs, wildcard paths, or other pattern formats that the organization accepts for remote experiences.

To add a URL:

1. Click **[!UICONTROL Add URL]**.

   ![](../administrating-target/assets/allowlist-2.png)

1. In the dialog, enter the URL or pattern that the organization must allow.

   ![](../administrating-target/assets/allowlist-3.png)

1. Save the changes.

   After the pattern is allowlisted, users can create or run activities and offers that rely on that URL, subject to the other [!DNL Target] rules.

To search the list, use the **[!UICONTROL Search URLs]** field to filter the table.

To delete a URL, find the row for the pattern that is no longer needed and click the ![Delete](../administrating-target/assets/do-not-localize/Smock_Delete_18_N.svg) icon.

![](../administrating-target/assets/allowlist-4.png)
