---
keywords: add user;manage user;user permissions
description: Learn how to use the [!DNL Adobe Admin Console] to manage users and their permissions and rights in [!DNL Adobe Target Standard].
title: Manage users
feature: Administration & Configuration
role: Admin
level: Beginner, Intermediate
exl-id: 535c28c7-179d-4edc-b140-880b9dfe1d59
TQID: https://experienceleague.adobe.com/DdNQ81TpmyIRuPkmy4OIOq43CXwaMtm-uH2HtPjdx10
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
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
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Manage users {#manage-users}

>[!BEGINSHADEBOX]

**On this page:** Learn how to tell which user management instructions apply to the organization, and how to add users, create user groups, and assign roles and permissions for [!DNL Target Standard] in the [!DNL Adobe Admin Console].

>[!ENDSHADEBOX]

Users are added and their permissions managed in the [!DNL Adobe Admin Console]. The instructions depend on the license of the organization: [!DNL Target Standard] manages users, while [!DNL Target Premium] manages enterprise **[!UICONTROL Properties]** and **[!UICONTROL Permissions]**.

{{permissions-update}}

>[!NOTE]
>
>**[!UICONTROL Properties]** and **[!UICONTROL Permissions]** functionality is available as part of the [!DNL Target Premium] solution. They are not available in [!DNL Target Standard] without a [!DNL Target Premium] license. For more information about the advanced [!DNL Target] Premium features, see [Target Premium](/help/main/c-intro/intro.md#premium).

## Which instructions apply {#license}

To tell whether the organization has a Standard or Premium license, click the **[!UICONTROL Administration]** link at the top of the [!DNL Target] UI:

|License|Tabs in the [!DNL Target] UI|Instructions|
|---|---|---|
|[!DNL Target Standard]|The **[!UICONTROL Users]** tab appears (**[!UICONTROL Administration]** > **[!UICONTROL Users]**). The **[!UICONTROL Properties]** tab does not appear (**[!UICONTROL Administration]** > **[!UICONTROL Properties]**).|Follow the instructions in the following sections of this page to add users and assign permissions in the [!DNL Adobe Admin Console].|
|[!DNL Target Premium]|The **[!UICONTROL Properties]** tab appears (**[!UICONTROL Administration]** > **[!UICONTROL Properties]**). The **[!UICONTROL Users]** tab does not appear (**[!UICONTROL Administration]** > **[!UICONTROL Users]**).|Follow the instructions in [Enterprise user permissions](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) and [Configure enterprise permissions](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md) to add users and assign permissions in the [!DNL Adobe Admin Console].|

The following illustration shows the **[!UICONTROL Administration]** page for a [!DNL Target Premium] account:

![Administration tab](/help/main/administrating-target/assets/premium.png)

## Users in [!DNL Target Standard] {#standard-users}

The users and permissions of a [!DNL Target Standard] account are managed in the [!DNL Adobe Admin Console]. The [!DNL Target] UI lists the current users, but users are added and managed in the Admin Console.

For detailed information about managing users and permissions, see [Manage products and profiles](https://helpx.adobe.com/enterprise/using/manage-products-and-profiles.html).

When getting started with [!DNL Adobe Target], IDs (ending in Adobe.com) are pre-populated in the [!DNL Adobe Experience Cloud] account. These IDs are for members of [!DNL Adobe] teams so that they can assist with the new account and with the use of [!DNL Adobe Target]. To get assistance, contact the Adobe teams in the usual way.

By default, all [!DNL Target] users start with **[!UICONTROL Observer]** permissions.

Admin users are identified in the **[!UICONTROL Users]** list. To change an access level, contact one of the system admin users.

## View user information in [!DNL Target] {#view-users}

The [!DNL Target] UI lists the current users, including their roles per workspace and email addresses. To view the **[!UICONTROL Users]** page, click **[!UICONTROL Administration]** > **[!UICONTROL Users]**.

>[!NOTE]
>
>To manage existing users or to add new users, use the **[!UICONTROL Adobe Admin Console]**, as explained in the following sections.

## Access the [!DNL Adobe Admin Console] {#access}

The tasks that manage users are performed in the [!DNL Adobe Admin Console]. To access the console:

1. Use one of the following methods:
   * From within [!DNL Target], click **[!UICONTROL Administration]** > **[!UICONTROL Users]** > **[!UICONTROL Users Management]**.
   * Go to [https://adminconsole.adobe.com/enterprise/](https://adminconsole.adobe.com/enterprise/), and then sign in with the Adobe ID if not already logged in.
1. If access to the [!DNL Admin Console for Enterprise] exists for more than one organization, click the user avatar in the right corner of the top navigation bar, and then select the desired organization.

## Add users {#add-users}

All user management must be performed in the [!DNL Adobe Admin Console for Enterprise]. All existing users in [!DNL Target] will be migrated from [!DNL Target] to the [!DNL Admin Console for Enterprise].

1. [In the Admin Console](#access), click **[!UICONTROL Users]** > **[!UICONTROL Users]** to create new users or to edit existing users.
1. Follow the instructions in [Manage Users and Groups in the Experience Cloud](https://helpx.adobe.com/enterprise/help/users.html).

## Create user groups {#user-groups}

User groups, such as Developers, Analysts, Marketers, Executives, and so forth, can be created, and privileges can then be assigned across multiple [!DNL Adobe] products and workspaces. Assigning a new team member all the appropriate privileges across different [!DNL Adobe] products can be as easy as adding the team member to a specific user group.

1. [In the Admin Console](#access), click **[!UICONTROL Users]** > **[!UICONTROL User Groups]** to create new user groups or to edit existing groups.
1. Follow the instructions in [Manage Users and Groups in the Experience Cloud](https://helpx.adobe.com/enterprise/help/users.html).

## Specify roles and permissions {#roles-permissions}

Only system admins can set user roles in [!DNL Target]. For example, a **[!UICONTROL Standard]** approver user cannot change an observer to an approver without also having [!DNL Experience Cloud] Admin rights.

System admin users must add users to the system. Users are not automatically added. They are invited by email from the [!DNL Experience Cloud] and must confirm their email addresses before their accounts are registered.

>[!NOTE]
>
>To view activities in [!DNL Target], users must be directly assigned to a workspace with at least the **[!UICONTROL Observer]** role. Assignment through user groups alone is insufficient. It is generally recommended to grant users access to the default workspace.

1. [In the Admin Console](#access), click **[!UICONTROL Products]**, and then select the name of the desired product.
1. Click the desired workspace (for example, Default Workspace).

   The **[!UICONTROL Users]** tab displays all of the users in that workspace.

1. Select the desired permissions role (**[!UICONTROL Approver]**, **[!UICONTROL Editor]**, **[!UICONTROL Observer]**, or **[!UICONTROL Publisher]**) by using the drop-down list for each user in the **[!UICONTROL Product Role]** column.

   |Role|Description|
   |---|---|
   |**[!UICONTROL Approver]**|Can create, edit, and activate or stop activities.|
   |**[!UICONTROL Editor]**|Can create and edit activities before they are live, but cannot approve the launch of an activity.|
   |**[!UICONTROL Observer]**|Can view activities, but cannot create or edit them.|
   |**[!UICONTROL Publisher]**|Similar to the **[!UICONTROL Observer]** role (can view activities, but cannot create or edit them). However, the **[!UICONTROL Publisher]** role has the additional permission to activate activities.|

For more information, see [Manage Product Permissions and Roles in the Admin Console](https://helpx.adobe.com/enterprise/help/manage-permissions-and-roles.html).

## Troubleshoot user management {#troubleshoot-user-management}

This section describes a problem that can occur when managing users in [!DNL Target], and why it happens.

* **An invited user does not display in the Users list.**

  A user who has been invited to [!DNL Target] does not display in the **[!UICONTROL Users]** list (**[!UICONTROL Administration]** > **[!UICONTROL Users]**) until the user logs in with their [!DNL Adobe Experience Cloud] account and then logs in to [!DNL Target Standard] or [!DNL Target Premium].

## Training video {#training-video}

+++ How to configure Adobe Target workspaces

The following topics are covered:

* Access the Adobe Admin Console from the Adobe Target interface (three ways)
* Configure a workspace in the Adobe Admin Console:
  * Add users to workspaces
  * Add properties to workspaces
* Understand default workspaces

The [!DNL Target] **[!UICONTROL Administration]** menu UI (formerly **[!UICONTROL Setup]**) has been redesigned to provide improved performance, reduce the maintenance time required when releasing new features, and improve the user experience across the product. The information in the following video is generally correct, but options might be in slightly different locations. Updated videos will be posted soon.

>[!VIDEO](https://video.tv.adobe.com/v/19463/)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-c-user-management-user-management.md}}
