---
keywords: integration;roles;user permissions;admin console
description: Learn how to grant existing Adobe I/O integrations access to all workspaces with the desired role in Adobe Target.
title: Grant Adobe I/O integrations access to workspaces and assign roles
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="See what's included in Target Premium."
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: 62f6399f-c590-470c-ac3b-e0c84db63112
TQID: 'https://experienceleague.adobe.com/8WUCeb4ztjDdWUEtawLYeC-4FDgn1SiGarmS1hqGNgI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Grant Adobe I/O integrations access to workspaces and assign roles {#grant-io-access}

>[!BEGINSHADEBOX]

**On this page:** Learn how to grant existing Adobe I/O integrations access to the workspaces of an organization and assign them a role in [!DNL Target Premium].

>[!ENDSHADEBOX]

**[!UICONTROL Enterprise Permissions]** allows [!DNL Target] customers to use a single organization, but divide it into workspaces for their different teams or workflows. The feature facilitates effective scaling of optimization programs across teams.

>[!NOTE]
>
>Properties and Permissions functionality is available as part of the [Target Premium](/help/main/c-intro/intro.md#premium) solution. They are not available in [!DNL Target Standard] without a [!DNL Target Premium] license.

## Action needed {#action-needed}

Customers who currently use APIs for CRUD operations on resources (activities, audiences, offers, and reporting) across all workspaces need to grant their existing Adobe I/O integration access to all workspaces with the desired role, according to the use case. To do so, select each [!DNL Target] **[!UICONTROL Product Profile]** in the [!DNL Adobe Admin Console] and add the integrations in the **[!UICONTROL Integration]** tab. Before the September release, all integrations operated with **[!UICONTROL Approver]** access, regardless of the choice made from the **[!UICONTROL Product Role]** drop-down list. The desired role can now be chosen.

>[!NOTE]
>
>If this action is not performed, after the [!DNL Target] September 2019 release, the access controls activate and access is limited to the default workspace, if that is how the organization is currently set up. There is no adverse reaction to setting up integrations in advance, so the sooner this change is made, the better. Depending on the number of workspaces in the organization, this process takes only a few clicks to add an existing integration into workspaces with the desired role.

## Grant access and assign roles {#grant-access}

1. Open the **[Adobe Admin Console](https://adminconsole.adobe.com)**.

1. Click the **[!UICONTROL Products]** tab, and then select the name of the desired product.

   ![Choose product in Adobe Admin Console](/help/main/administrating-target/c-user-management/property-channel/assets/io-choose-product.png)

1. Select the desired workspace (Product Profile).

   ![Select the product profile](/help/main/administrating-target/c-user-management/property-channel/assets/io-select-product-profile.png)

1. Click the **[!UICONTROL Integrations]** tab.

1. (Conditional) To add a new integration, click **[!UICONTROL Add Integration]**, select the desired integration, and then click **[!UICONTROL Save]**.

1. From the **[!UICONTROL Product Role]** drop-down list, select the desired role for that workspace. For the description of each role, see [Terms and definitions](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#terms).

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-property-channel-configure-adobe-io-integration.md}}
