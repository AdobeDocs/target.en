---
keywords: add user;project;user group;properties;workspace;manage property;property;at_property;roles;permissions
description: Learn how to add users to Adobe Target; create workspaces, user groups, and properties; update the implementation; and specify roles and permissions.
title: Configure enterprise permissions
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="See what's included in Target Premium."
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: 6494fc86-d2d3-4382-9d2e-63be435ba935
TQID: https://experienceleague.adobe.com/hMnPeT5NMMeNPLRdTtgcikwXWxcEjuMtycy1RNBi0Q4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
subfeature_v2:
  - id: c011fe9c-b94b-4a88-93d8-f2acece55112
    internal-label: Administration
  - id: cd7b6938-5837-4ee0-9790-5840997133d9
    internal-label: User management
  - id: cf6b8469-14d0-4c0e-90ee-fb54066a035e
    internal-label: Roles and permissions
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
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Configure enterprise permissions {#configure-enterprise-permissions}

>[!BEGINSHADEBOX]

**On this page:** Learn how to add users, create workspaces, user groups, and properties, update the implementation with the `at_property` parameter, and specify roles and permissions for [!DNL Target Premium].

>[!ENDSHADEBOX]

Creating properties and assigning user roles and permissions involves tasks in the [!DNL Adobe Admin Console for Enterprise] and in the [!DNL Target] UI. The following table lists these tasks in the order in which they are performed. The sections that follow describe each task.

>[!NOTE]
>
>Properties and Permissions functionality is available as part of the [Target Premium](/help/main/c-intro/intro.md#premium) solution. They are not available in [!DNL Target Standard] without a [!DNL Target Premium] license.

|Task|Performed in|
|---|---|
|[Step 1: Add users (optional)](#add-users)|[!DNL Adobe Admin Console for Enterprise]|
|[Step 2: Create a workspace (product profile)](#create-workspace)|[!DNL Adobe Admin Console for Enterprise]|
|[Step 3: Create user groups (optional)](#create-user-groups)|[!DNL Adobe Admin Console for Enterprise]|
|[Step 4: Create properties](#create-properties)|[!DNL Target] UI|
|[Step 5: Update the implementation to include the `at_property` parameter](#update-implementation)|[!DNL Target] UI, at.js functions, or tags in [!DNL Adobe Experience Platform]|
|[Step 6: Specify roles and permissions](#specify-roles)|[!DNL Adobe Admin Console for Enterprise]|

## Access the Admin Console {#access-console}

The tasks performed in the [!DNL Adobe Admin Console for Enterprise] require access to the console:

1. Use one of the following methods:
   * In [!DNL Adobe Target], click **[!UICONTROL Administration]** > **[!UICONTROL Properties]** > **[!UICONTROL Assign Properties to Workspaces]**.
   * Go to [https://adminconsole.adobe.com/enterprise](https://adminconsole.adobe.com/enterprise/), and then sign in with the Adobe ID if not already logged in.
1. If access to the [!DNL Admin Console for Enterprise] exists for more than one organization, click the user avatar in the right corner of the top navigation bar, and then select the desired organization.

## Step 1: Add users (optional) {#add-users}

When the new **[!UICONTROL Properties]** functionality is used, all user management must be performed in the [!DNL Adobe Admin Console for Enterprise]. All existing users in [!DNL Target] will be migrated from [!DNL Target] to the [!DNL Admin Console for Enterprise].

1. [In the Admin Console](#access-console), click the **[!UICONTROL Users]** tab at the top of the page > **[!UICONTROL Add Users]** to create new users or to edit existing users.
1. Follow the instructions in [Manage Users and Groups in the Experience Cloud](https://helpx.adobe.com/enterprise/help/users.html).

## Step 2: Create a workspace (product profile) {#create-workspace}

A workspace (product profile) lets an organization assign a specific set of users to a specific set of properties. In many ways, a workspace is similar to a report suite in [!DNL Analytics].

Organizations can begin taking advantage of the Enterprise permissions functionality by creating new workspaces within the [!DNL Admin Console], assigning [!DNL Target] properties to these workspaces, and moving users from the "Default Workspace" configuration to these newer, limited-access workspaces. Customers can use these workspaces to separate access for different teams by region, by business unit, by site section, or by any other method they choose. Users can be part of multiple workspaces and can even have different roles within each workspace.

1. In the [!DNL Admin Console], click **[!UICONTROL Products]**, and then select the name of the desired product.

   ![workspace](/help/main/administrating-target/c-user-management/c-user-management/assets/workspace-new.png)

1. Create the desired workspace (Product Profile):

   * **Default Access:** All existing activities will be merged into a single project called "Default Access." This will have no impact on customers. All user roles and functionality will remain exactly the same as they are prior to this change.

     All activities created via [!DNL Adobe Experience Manager] (AEM), [!DNL Adobe Mobile Services], and [!DNL Target Classic] will also be part of the "Default Access" workspace. Projects cannot currently be moved from "Default Access" to another project.

   * **New workspaces (Product Profiles):** To begin taking advantage of the new permissions functionality, create new workspaces within the [!DNL Admin Console for Enterprise] and assign [!DNL Target] properties to the workspaces.

1. Follow the instructions in [Create and Manage Product Configurations](https://helpx.adobe.com/enterprise/help/manage-products-and-configurations.html).

>[!NOTE]
>
>See the training videos at the end of this article for more information about configuring workspaces.

### Obtain the workspace ID {#workspace-id}

The workspace ID must be passed to leverage Enterprise Permissions in [Target APIs](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/server-side-overview.html){target=_blank}.

1. In the [Adobe Admin Console](https://adminconsole.adobe.com), click the **[!UICONTROL Products]** tab, and then click the product in the left menu to display the PLC (workspace) list.
1. Click the desired PLC (workspace), and then locate the "profiles" ID in the URL, as shown below.

   ![workspaceID](/help/main/administrating-target/c-user-management/property-channel/assets/workspace-id-newest.png)

## Step 3: Create user groups (optional) {#create-user-groups}

User groups, such as Developers, Analysts, Marketers, Executives, and so on, can be created, and privileges can then be assigned across multiple Adobe products and workspaces. Assigning a new team member all the appropriate privileges across different Adobe products can be as easy as adding the team member to a specific user group.

1. In the Admin Console, click the **[!UICONTROL Users]** tab at the top of the page > **[!UICONTROL User Groups]** to create new user groups or to edit existing groups.
1. Follow the instructions in [Manage Users and Groups of a Product Configuration](https://helpx.adobe.com/enterprise/help/manage-products-and-configurations.html).

## Step 4: Create properties {#create-properties}

Properties are enabled by adding a specific name/value pair as a parameter with any call ([!DNL Target] call, API call, and so on) to [!DNL Target]. Properties belong to specific channels (Web, Mobile, Email, and API/Other).

1. In [!DNL Target], click **[!UICONTROL Administration]** > **[!UICONTROL Properties]** to display the **[!UICONTROL Properties]** list.
1. Click **Create Property**, and then fill in the fields:

   * **Property Name (Required):** Specify a descriptive name for the property.
   * **Description:** Specify an optional description for the property.
   * **Channel:** Select the desired channel for the property: Web, Mobile App, Email, or Other/API (for example a set-top box or PlayStation console).

1. Click **[!UICONTROL Copy]** to copy the code to the clipboard. The code is used in [Step 5: Update the implementation to include the at_property parameter](#update-implementation).
1. Click **[!UICONTROL Save]** when done.

>[!NOTE]
>
>See the training videos at the end of this article for more information about creating properties.

## Step 5: Update the implementation to include the at_property parameter {#update-implementation}

To use the [!DNL Target] user-permissions functionality, the `at_property` parameter must be added to any call that is hitting [!DNL Target] ([!DNL Target] call, API call, and so on).

To obtain the `at_property` parameter code:

1. Use the implementation code that was copied to the clipboard in [Step 4: Create properties](#create-properties). If that code is not available, obtain it again:

   1. In [!DNL Target], click **[!UICONTROL Administration]** > **[!UICONTROL Properties]** to display the **[!UICONTROL Properties]** list.
   1. Hover the mouse pointer over the **[!UICONTROL Last Updated]** column for the desired property to display, and click the **[!UICONTROL Code]** icon ( ![Code icon](/help/main/assets/icons/Code.svg) ).

      ![Property hover code](/help/main/administrating-target/c-user-management/property-channel/assets/code_property_new.png)

   1. Right-click the highlighted implementation code to copy it to the clipboard.

1. Update the [!DNL Target] implementation with the implementation code obtained in the previous step. There are several ways to update the [!DNL Target] implementation. For example, the following methods can be used for web pages:

   * **Via a "Custom Parameter" in tags within [!DNL Adobe Experience Platform]:** For more information, see [Add Mbox Params](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/target/overview.html?lang=en#add-mbox-params).
   * **Via the targetPageParamsAll() function:** Place the following code in the `<head>` tags, above the at.js reference.

     ```javascript
     <script>
      function targetPageParamsAll() {
       return {
        "at_property": "5f8bd98b-1456-a84c-2a96-11s9b8e2b112"
       };
      }
     </script>
     ```

     For more information about how to do this with at.js, see [targetPageParamsAll](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/targetpageparamsall.html?lang=en){target=_blank}.

## Step 6: Specify roles and permissions {#specify-roles}

1. In the Admin Console, click **[!UICONTROL Products]**, and then select the name of the desired product.

   ![Workspace](/help/main/administrating-target/c-user-management/c-user-management/assets/workspace-new.png)

1. Click the name of the desired profile (for example, Default Workspace).

   ![Default Workspace](/help/main/administrating-target/c-user-management/c-user-management/assets/default-workspace-new.png)

1. Click **[!UICONTROL Users]**. The **[!UICONTROL Users]** tab displays all of the users in that workspace.

   ![configuration users](/help/main/administrating-target/c-user-management/c-user-management/assets/configuration_users-new-publisher.png)

1. Select the desired permissions role (Approver, Editor, Observer, or Publisher) by using the drop-down list for each user in the **[!UICONTROL Product Role]** column. For the description of each role, see [Terms and definitions](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#terms).

For more information, see [Manage Product Permissions and Roles in the Admin Console](https://helpx.adobe.com/enterprise/help/manage-permissions-and-roles.html).

## Training videos {#training-videos}

The following videos contain more information about the concepts discussed in this article.

>[!NOTE]
>
>The [!DNL Target] **[!UICONTROL Administration]** menu UI (formerly **[!UICONTROL Setup]**) has been redesigned to provide improved performance, reduce the maintenance time required when releasing new features, and improve the user experience across the product. The information in the following videos is generally correct, but options might be in slightly different locations. Updated videos will be posted soon.

+++ How to configure Adobe Target workspaces (6:55)

This video explains how to create workspaces:

* Access the Adobe Admin Console from the Adobe Target interface (3 ways)
* Configure a workspace in the Adobe Admin Console:
  * Add users to workspaces
  * Add properties to workspaces
* Understand default workspaces

>[!VIDEO](https://video.tv.adobe.com/v/19463/)

+++

+++ How to create properties in Adobe Target (3:05)

This video covers the following topics:

* How to create a property within the [!DNL Adobe Target] interface
* How to generate a property token to include in the property implementation
* The three implementation methods:
  * Web
  * Mobile app
  * Email, set top box, or API calls

>[!VIDEO](https://video.tv.adobe.com/v/18990/)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-property-channel-properties-overview.md}}
