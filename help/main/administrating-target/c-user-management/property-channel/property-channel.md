---
keywords: workspaces;manage property;permissions;product configuration;product profile;roles;project;observer;editor;approver;publisher
description: Learn how to create separate workspaces (product profiles) and then assign users different roles and permissions for individual pages, properties, or web sites.
title: Enterprise user permissions
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="See what's included in Target Premium."
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: 838abe87-dba7-4274-97b4-31a7905846dc
TQID: https://experienceleague.adobe.com/-BGfedOu33CmhLMoKT543SebVtnp-H3DiWhmwO9OkCw
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: c011fe9c-b94b-4a88-93d8-f2acece55112
    internal-label: Administration
  - id: cf6b8469-14d0-4c0e-90ee-fb54066a035e
    internal-label: Roles and permissions
  - id: e22d67ea-317b-44f8-abd1-52e07f636ca8
    internal-label: Reporting
  - id: faed1c89-faf7-4df1-910d-a88263e03b15
    internal-label: Target UI
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Enterprise user permissions {#enterprise-permissions}

>[!BEGINSHADEBOX]

**On this page:** Learn how enterprise user permissions work in [!DNL Target Premium]: the terms, the permissions model, example scenarios, caveats, and answers to common questions.

>[!ENDSHADEBOX]

>[!NOTE]
>
>**[!UICONTROL Properties and Permissions]** functionality is available as part of the [!DNL Target] Premium solution. They are not available in [!DNL Target] Standard without a [!DNL Target] Premium license.
>
>The [!DNL Target] implementation can use any version of at.js or [!DNL Adobe Experience Platform Web SDK].

Enterprise user permissions are a means of formally administering enterprise-wide user access to [!DNL Adobe Target]. Add users to [!DNL Target], assign permissions based on their roles, and create workspaces for teams based on different departments, global locations, channels, and other logical groupings. Users can be assigned the roles of **[!UICONTROL Observer]**, **[!UICONTROL Editor]**, **[!UICONTROL Approver]**, or **[!UICONTROL Publisher]**.

{{permissions-update}}

[!DNL Target Premium] customers follow the instructions in this article and in [Configure enterprise permissions](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md). To tell which license applies to the organization, see [Manage users](/help/main/administrating-target/c-user-management/c-user-management/user-management.md).

>[!IMPORTANT]
>
>Read the [Caveats](#caveats) section before proceeding with enterprise permissions.

## Terms and definitions {#terms}

The following terms are used throughout this article and might be new to users wanting to use the Properties and Permissions functionality in [!DNL Target] Premium.

|Term|Definition|
|---|---|
|Property|Properties are similar in nature to properties within [!DNL Adobe Experience Platform] in that they use a unique snippet of code to differentiate them. A web property is a library of rules and one embed code, and it can be any grouping of one or more domains and subdomains.<br><br>Properties are enabled by adding a specific name/value pair as a parameter with any call (Target call, API call, and so on) to [!DNL Target]. Properties belong to specific channels (Web, Mobile, Email, or API/Other).|
|Workspace (Product Profile)|A workspace lets an organization assign a specific set of users to a specific set of properties. In many ways, a workspace is similar to a report suite in [!DNL Adobe Analytics]. Workspaces are known as **[!UICONTROL Product Profiles]** in the [!DNL Adobe Admin Console for Enterprise].<br><br>Users can be part of multiple workspaces and can even have different roles within each workspace. Users can have different views of [!DNL Adobe Target] by moving between workspaces, similar to how [!DNL Analytics] users have different views of [!DNL Analytics] by moving between Report Suites. Workspaces can include completely different audiences, code offers, and activities.<br><br>All audiences and activities created before the migration to the new Enterprise Permissions model are grouped in the "Default Workspace." All activities created via [!DNL Adobe Experience Manager] (AEM), [!DNL Adobe Mobile Services], and [!DNL Adobe Target Classic] are also part of the "Default Workspace."|
|Default workspace|All existing workspaces (product profiles) within the [!DNL Admin Console] are merged into a single workspace called "Default Workspace" during the migration of an organization to the new Enterprise Permissions model. All user roles and access to all [!DNL Target] functionality remain the same as they were before the migration.|
|User groups|User groups, such as Developers, Analysts, Marketers, and Executives, can be created, and privileges can then be assigned across multiple Adobe products and workspaces. Assigning a new team member all the appropriate privileges across different Adobe products can be as easy as adding the team member to a specific user group.|
|Roles and permissions|Roles and permissions determine the access levels that users have to create and manage activities in the [!DNL Target] implementation. The roles are described in the table that follows.|
|Channel|Channel refers to the content type of where [!DNL Target] activities are delivered: webpages, mobile apps, email messages, and so forth. An activity is created in the currently selected workspace, and the first dialog box offers channel selection options to choose the desired channel for the activity: Web, Mobile App, Email, or Other/API.|

>[!IMPORTANT]
>
>Do not delete the Default Workspace.

In [!DNL Target], roles include the following:

|Role|Description|
|---|---|
|**[!UICONTROL Approver]**|Can create, edit, and activate or stop activities.|
|**[!UICONTROL Editor]**|Can create and edit activities before they are live, but cannot approve the launch of an activity.|
|**[!UICONTROL Observer]**|Can view activities, but cannot create or edit them.|
|**[!UICONTROL Publisher]**|Similar to the **[!UICONTROL Observer]** role (can view activities, but cannot create or edit them). However, the **[!UICONTROL Publisher]** role has the additional permission to activate activities.|

## Permissions overview {#permissions-overview}

The following information explains the way permissions were enforced previously in [!DNL Target] and how they are enforced with the **[!UICONTROL Properties]** and **[!UICONTROL Permissions]** functionality.

The [!DNL Target] **[!UICONTROL Permissions]** model has the following permission roles: Observer, Editor, and Approver. The Observer role is not shown in the illustrations in this article.

![permissions_1 image](assets/permissions_1.png)

Each role has different levels of permissions, as described in [Terms and definitions](#terms).

### Previously {#permissions-previous}

The role of each user applied to every page, property, or site in the account that includes [!DNL Target] tags, as shown below:

![permissions_2 image](assets/permissions_2.png)

### Now {#permissions-now}

The new **[!UICONTROL Permissions]** functionality allows creating different projects (called "Product Profiles" in the [!DNL Adobe Admin Console for Enterprise]). Projects allow assigning different permissions to a single user that dictate the access rights of that user for each project. These distinct projects can be compared to the way that report suites work in [!DNL Adobe Analytics]. Each project can have specific users with specific roles that apply to a set of properties. The result is that customers can restrict the view, edit, and approval access of their users based on region, environment (dev/stage/prod), channel, or other custom criteria, as shown below:

![permissions image](assets/permissions.png)

For example, a specific user might have "approval" access on the Americas websites but only "view" access on the European mobile app. That same user might not have any access to even view the activities offered on web and mobile properties in the APAC region.

The new [!DNL Target] **[!UICONTROL Permissions]** model has the same three permission roles (Observer, Editor, and Approver). However, the permission roles of a user can be assigned separately for individual pages, properties, or sites, as shown below:

![permissions_3 image](assets/permissions_3.png)

In this example, Jan has Approver permissions to the US Homepage and the US Site and Observer permissions to the France Site.

Furthermore, Jan cannot see pages, properties, or sites in [!DNL Target] that she does not have permission to see, as shown below:

![permissions_4 image](assets/permissions_4.png)

In this example, Jan cannot see the Product Pages, Russia Site, and the Careers Site.

## Use-case scenarios {#use-cases}

The following use cases might be helpful to understand how properties, projects, roles, and permissions can help achieve marketing goals with [!DNL Target]:

### Multi-national organization

A multi-national organization might have a workspace for its European web pages, properties, or sites and another workspace for its American web pages, properties, or sites. After a reorganization, using the personas in the illustrations above, workspaces and permissions might be set up similar to the following:

* **Jan:** Jan is the Head of Optimization in the Center of Excellence for the United States web pages, properties, and sites of her organization. She most likely has System Admin rights in the [!DNL Adobe Experience Cloud].

  In her role, she has Approver permissions for the US Homepage and the US Site. With Approver permission, she can create, edit, and activate or stop activities.

  Jan also consults with the optimization team in France and, therefore, has Observer permissions for the France Site, which give her read-only access to activities. Jan can view activities, but cannot create or edit them.

  Because Jan has no role that necessitates her seeing the Product Pages, Russia Site, or Careers Site, she cannot see activities for those sites.

* **Ernie:** Ernie is a Marketing Manager for the organization in charge of marketing in the United States.

  Because Ernie is fairly new to the organization and inexperienced with [!DNL Target], he has Editor permissions for the US Homepage, US Site, and Product Pages. With Editor permissions, Ernie can create and edit activities before they are live. He cannot approve the launch of an activity. Someone with Approval permission, such as Jan, must approve the activity before it can be put into production.

  Because Ernie has no role that necessitates him seeing the Russia Site, France Site, or Careers Site, he cannot see activities for those sites.

* **Diana:** Diana is now an Analyst for the organization and has been granted Observer permissions for the US Homepage, US Site, Product Pages, Russia Site, and the France Site, which give her read-only access to activities. Diana can view activities, but cannot create or edit them.

  Because Diana has no role that necessitates her seeing the Careers Site, she cannot see activities for that site.

### Multi-brand organization

A multi-brand organization might have a separate workspace for the web pages, properties, or sites of each brand. After a reorganization, using the personas in the illustrations above, projects and permissions might be set up similar to the following:

* **Jan:** Jan is the Head of Optimization in the Center of Excellence for a health-care organization that operates in the hospital-product and consumer-product spaces. She most likely has System Admin rights in the [!DNL Adobe Experience Cloud].

  In her role, she has Approver permissions for the Hospital Site. With Approver permission, she can create, edit, and activate or stop activities.

  Jan also consults with the optimization team in the consumer-products space and, therefore, has Observer permissions for that site, which give her read-only access to activities. Jan can view activities, but cannot create or edit them.

* **Ernie:** Ernie is a Marketing Manager for the organization in charge of marketing in the consumer-product space.

  Because Ernie is fairly new to the organization and inexperienced with [!DNL Target], he has Editor permission for the Consumer Site. With Editor permissions, Ernie can create and edit activities before they are live. He cannot approve the launch of an activity. Someone with Approval permissions for the Consumer Site, but not Jan in this scenario, must approve the activity before it can be put into production.

  Because Ernie has no role that necessitates him seeing the Hospital Site, he cannot see activities for that site.

* **Diana:** Diana is now an Analyst for the organization and has been granted Observer permissions for the Hospital Site and the Consumer Site, which give her read-only access to activities. Diana can view activities, but cannot create or edit them.

## [!DNL Target] UI touch points for properties and permissions {#touch-points}

The new Permissions functionality can be seen in various places in the [!DNL Target] UI:

* **Workspace (Product Profile) drop-down list:** The Workspace drop-down list displays at the top of the **[!UICONTROL Activities]**, **[!UICONTROL Audiences]**, and **[!UICONTROL Offers]** pages. Select the desired workspace to filter the list to display only the items in that workspace.
* **Activity creation:** An activity is created in the currently selected workspace. The first dialog box offers channel selection options to choose the desired channel for the activity: Web, Mobile App, Email, or Other/API.
* **Audience creation:** An audience is created in the currently selected workspace.
* **Audience list:** Audiences can be moved between workspaces by using the **[!UICONTROL More Actions]** > [!DNL Move] option on the **[!UICONTROL Audiences]** page.
* **Offer creation:** An offer is created in the currently selected workspace.
* **Properties page (Administration > Properties):** Use the **[!UICONTROL Search]** box to search the **[!UICONTROL Property]** list.

## Caveats {#caveats}

Consider the following when using or configuring properties and permissions in [!DNL Target] Premium.

**Workspaces**

* **Important:** Do not delete workspaces with activities. If a workspace with activities is deleted, work with Client Care to recover those activities.
* Users cannot move resources from one workspace (product profile) to another. Copy, however, is supported.
* When using the All My Workspaces view:

  * Activities, audiences, and offers are visible for all the workspaces that the user has the proper roles and permissions to access.
  * Selecting the **[!UICONTROL All My Workspaces]** view adds a column to the Activities, Audiences, and Offers pages. This column lists the workspace of the item and the user permission associated with that item (Observer, Editor, or Approver).
  * When creating an activity, audience, or offer in the All My Workspaces view, the workspace where the item is to be created must be selected. Only workspaces for which the user has the Editor or Approver permission can be selected.
  * When copying an activity, audience, or offer in the All My Workspaces view, the workspace where the item is to be copied must be selected. Only workspaces for which the user has the Editor or Approver permission can be selected.

**Administration settings**

* Any setting on the following **[!UICONTROL Administration]** pages can be controlled by any **[!UICONTROL Approver]** in any workspace: **[!UICONTROL Visual Experience Composer]**, **[!UICONTROL Reporting]**, **[!UICONTROL Scene7 Configuration]**, **[!UICONTROL Implementation]**, **[!UICONTROL Properties]**, **[!UICONTROL Hosts]**, **[!UICONTROL Environments]**, **[!UICONTROL Response Tokens]**, and **[!UICONTROL Users]**.

**Resources in the Enterprise Permissions model**

* Activities, audiences, and code offers created within [!DNL Target Standard] or [!DNL Target Premium] are available for use after the customer is enabled for permissions. Customers must be entitled to [!DNL Target Premium].
* Properties can be added to existing activities in the Default Workspace. However, this approach is subject to change.
* Only new resources (such as activities, code offers, and audiences) created within [!DNL Target Premium] after Enterprise Permissions are enabled can be restricted by permissions.
* External resources are available only to users in the Default Workspace. The role of a user in the Default Workspace applies globally (to all [!DNL Target] requests and all [!DNL Target] resources).

**Resources outside the Enterprise Permissions model**

* Image offers. Assets stored under `https://[tenantName].marketing.adobe.com/content/mac/[tenantName]/target/offers.html#image-library` cannot currently be controlled by the Enterprise Permissions model.
* All Recommendations resources, including Criteria Library, Design Library, Catalog, and Recommendations Setup.
* Existing resources (such as activities, code offers, and audiences) created within [!DNL Target Premium] before enabling Enterprise Permissions can be copied but cannot be moved to other workspaces.
* Activities, audiences, code offers, image offers, or any other resource created with the following solutions or methods cannot be controlled by the Enterprise Permissions model, but are part of the Default Workspace: [!DNL Target Classic], [!DNL Adobe Experience Manager] (AEM), [!DNL Adobe Mobile Services], and resources created via API. Resources created via API include activities, audiences, code offers, and image offers.
* The Enterprise User Permissions functionality is not supported in Adobe Developer API calls.

**Click tracking and redirects**

* The `clickTracking` and redirects work when the destination link or destination page is part of a property that is included in the activity. Also, `clickTracking` might not work when using the `targetPageParams()` function. The `targetPageParamsAll()` function is recommended.
* [!DNL Target] currently requires an `at_property` token to be present on any page where tracking occurs. If the token is (1) not present, (2) not detected at the time of activity setup (within the VEC), or (3) not passed to the `clickTracking` [!DNL Target] call via the `targetPageParamsAll()` function, the metric is not incremented and appears as "0."
* The same applies to activities that use redirects. The destination page must have an `at_property` token and be recognized at the time of setup within the VEC.
* In a future release, [!DNL Target] will work on pages where no `at_property` token is present or pages where a different `at_property` token is present.

**Known issue**

* When viewing audiences from the **[!UICONTROL Audiences]** page, the page loads slower than expected. Interacting with the search bar in any way makes audiences display faster. This issue is known and will be fixed in an upcoming update. It does not affect selecting audiences during the activity-creation workflow.

## Frequently asked questions {#faqs}

+++ What happens if a user has multiple roles and permissions? {#multiple-roles}

If a user has multiple roles and permissions, the role with the higher permission is applied. For example, if a user has the **[!UICONTROL Observer]** and **[!UICONTROL Approver]** roles, the **[!UICONTROL Approver]** role is applied.

+++

+++ Can I move an activity from one workspace to another?

Activities cannot be moved from one workspace to another. However, an activity can be copied to any workspace, but reporting data does not carry over. For more information, see [Copying/Editing an Activity When Using Workspaces](/help/main/c-activities/edit-activity.md#section_45A92E1DD3934523B07E71EF90C4F8B6).

Activities created before the migration continue to run the same way in the Default Workspace unless they are edited and assigned properties. Activities under a specific workspace honor the property assigned to that workspace and, therefore, the behavior might not remain the same as before the migration.

+++

+++ Can I move an audience from one workspace to another? {#move-audience}

Yes, audiences can be moved between workspaces by using the **[!UICONTROL More Actions]** option on the **[!UICONTROL Audiences]** page.

1. Click the **[!UICONTROL More Actions]** button (the three ellipses), and then click **[!UICONTROL Move]**.

   ![More Actions > Move](/help/main/administrating-target/c-user-management/property-channel/assets/move-audience.png)

1. Select the desired workspace from the **[!UICONTROL Workspace]** drop-down list, and then click **[!UICONTROL Move]**.

   ![Select desired audience to move to new workspace](/help/main/administrating-target/c-user-management/property-channel/assets/workspace-move.png)

>[!NOTE]
>
>The user must have the appropriate rights to edit an audience. In addition, the audience must not be used in other activities. If the audience is used in other activities and still needs to be moved to another workspace, remove the audience from the other activities where it is used.

+++

+++ Why do I get an error message indicating that no property is associated with this activity, even though there is a property assigned?

If [!DNL Target] was implemented with tags in [!DNL Adobe Experience Platform] and an error message indicates that there is no property associated with the activity, pass the `at_property` parameter with the `targetPageParams` function.

+++

+++ Are click-track conversions recorded if a redirected page and the activity URL belong to different properties?

Click tracking is not recorded on pages where the page and the activity URL belong to different properties.

Consider the following scenario:

* Page1 belongs to Property1.
* Page2 belongs to Property2.
* In the activity, Page1 redirects to Page2, which contains clicktracks.

When a visitor opens Page1 in a browser, the visitor is redirected to Page2. Because Page2 does not qualify to deliver the activity, its [!DNL Target] call does not contain clicktracks in its response.

If the redirect page and the activity URL belong to the same property, clicktracks work as expected. For more information, see [Click tracking](/help/main/c-activities/r-success-metrics/click-tracking.md).

+++

## Training videos {#training-videos}

The following videos contain more information about the concepts discussed in this article.

+++ Enterprise permissions training video

Learning objectives:

* The three role levels that [!DNL Adobe Target] users can hold
* The concepts of Properties and Workspaces, and how these boundaries and groupings work to allow control over the access levels of users
* Different Property examples for an organization to consider

>[!VIDEO](https://video.tv.adobe.com/v/19042/)

+++

+++ Office hours: Target Premium workspaces

This video is a recording of "Office Hours," an initiative led by the Adobe Customer Care team. It covers the following topics:

* Creating a workspace (product profile)
* Creating properties
* Adding users
* Updating implementation

The [!DNL Target] **[!UICONTROL Administration]** menu UI (formerly **[!UICONTROL Setup]**) has been redesigned to provide improved performance, reduce the maintenance time required when releasing new features, and improve the user experience across the product. The information in the following video is correct, but options might be in slightly different locations.

>[!VIDEO](https://video.tv.adobe.com/v/23643/)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-property-channel-property-channel.md}}
