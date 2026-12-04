---
keywords: environment;troubleshooting;best practices;ubox;redirects;redirect;whitelist;blacklist;blocklist;allowlist
description: Learn how to use environments in Adobe [!DNL Target] to organize the sites and pre-production environments for easy management and separated reporting.
title: Environments
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: 820a116a-15f9-4ba0-94f3-8e35aa0f90da
TQID: 'https://experienceleague.adobe.com/ve3zhtylLWwRv890FaptsA9shmINkioM6-Yrq-nmmm0'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Environments {#environments}

>[!BEGINSHADEBOX]

**On this page:** Learn how to add, rename, and delete environments, set the default environment for reporting, and filter Recommendations collections and exclusions by environment.

>[!ENDSHADEBOX]

Organize the sites and pre-production environments for easy management and separated reporting.

Hosts are bundled into environments for ease of management. For example, dozens of hosts can be grouped in two or three environments. The preset environments are **[!UICONTROL Production]**, **[!UICONTROL Staging]**, and **[!UICONTROL Development]**. New environments can be added, and the existing environments can be renamed.

One environment, the default environment, is pre-named **[!UICONTROL Production]**. This default environment cannot be deleted, even if it is renamed. [!DNL Target] assumes that this is where the final, approved activities and tests are served.

When a [!DNL Target] request is received from a new website or domain, the domain always appears in the **[!UICONTROL Production]** environment. The settings of the **[!UICONTROL Production]** environment cannot be changed, so unknown or new sites are guaranteed to see only content that is active and ready. Host management also ensures the quality of new activities and content in the test, staging, and development environments before the activities are activated.

{{permissions-update}}

To manage environments, click **[!UICONTROL Administration]** > **[!UICONTROL Environments]**.

## Manage environments {#manage-environments}

>[!NOTE]
>
>The **[!UICONTROL Production]** environment cannot be deleted, but it can be renamed.

New environments group hosts beyond the preset **[!UICONTROL Production]**, **[!UICONTROL Staging]**, and **[!UICONTROL Development]** environments, for easier management and separated reporting. Environments can also be renamed or deleted when they are no longer needed.

To add an environment:

1. From the **[!UICONTROL Environments]** list, click **[!UICONTROL Add Environment]**.

    ![](assets/env_create_1.png)

1. Specify a descriptive name for the environment.

1. Specify the desired active mode for the environment: **[!UICONTROL Active Activities]** or **[!UICONTROL Active and Inactive Activities]**.

   When **[!UICONTROL Active and Inactive Activities]** is specified, the hosts from this environment also display inactive activities.

    ![](assets/env_create_2.png)

1. Click **[!UICONTROL Save]**.

1. To manage your created **[!UICONTROL Environment]**, click the **[!UICONTROL Edit]** icon.

    ![](assets/env_create_3.png)

1. To delete an environment when it is no longer needed, click the **[!UICONTROL Delete]** icon.

1. Click **[!UICONTROL Delete]** to confirm the deletion.

## Set the default environment for reporting {#default-environment}

One environment can be selected as the default for all activity reports. When **[!UICONTROL Production]** is the default, all unknown hosts are automatically added there, and the report data from those hosts is included in the default report view. Creating a "clean" environment instead ensures that only the core sites and domains are included.

To set the default environment for reporting, from the **[!UICONTROL Environments]** list, click the Star icon.

![](assets/env_create_4.png)

>[!NOTE]
>
>[!DNL Recommendations] users must rebuild their behavior database and product database if hosts switch host groups.
>
>When a [default environment is specified in an [!DNL Adobe Experience Platform] datastream](https://experienceleague.adobe.com/docs/experience-platform/datastreams/configure.html?lang=en#target){target=_blank}, this setting overrides the setting in [!DNL Target].

## [!BADGE Premium]{type=Positive url="/help/main/c-intro/intro.md#premium newtab=true" tooltip="See what's included in Target Premium."} Recommendations: filter collections and exclusions by environment (host group) {#recs-environment}

{{premium-note}}

The contents of Recommendations collections and exclusions can be previewed for a selected environment (host group). An environment can be used to separate the available items in the catalog for different uses, for example the **[!UICONTROL Development]** and **[!UICONTROL Production]** environments, different brands, or different geographies.

By default, the preview results in Catalog Search, Collections, and Exclusions are based on the default host group. A different host group can be selected to preview results by using the **[!UICONTROL Environment]** filter. After changing the selected environment, click **[!UICONTROL Search]** to update the returned results.

By default, newly added items are available in all host groups unless an environment ID is specified when creating or updating the item.

>[!NOTE]
>
>Delivered recommendations depend on the host group or environment ID specified in the request.

When products are not visible, make sure that the correct host group is used. For example, when a recommendation is set up to use a staging environment and the host group is set to Staging, the collections might need to be re-created in the staging environment for the products to show. To see which products are available in each environment, use Catalog Search with each environment.

The **[!UICONTROL Environment]** filter is available from the following places in the [!DNL Target] UI:

* Catalog Search (**[!UICONTROL Recommendations]** > **[!UICONTROL Catalog Search]**)
* Create Collection dialog box (**[!UICONTROL Recommendations]** > **[!UICONTROL Collections]** > **[!UICONTROL Create New]**)
* Update Collection dialog box (**[!UICONTROL Recommendations]** > **[!UICONTROL Collections]** > **[!UICONTROL Edit]**)
* Create Exclusion dialog box (**[!UICONTROL Recommendations]** > **[!UICONTROL Exclusions]** > **[!UICONTROL Create New]**)
* Update Exclusion dialog box (**[!UICONTROL Recommendations]** > **[!UICONTROL Exclusions]** > **[!UICONTROL Edit]**)

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-environments.md}}
