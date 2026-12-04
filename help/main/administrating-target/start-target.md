---
keywords: Administration;approver role;approver
description: Perform the first tasks Adobe Target administrators should take after receiving the emailed invitation to Adobe Experience Cloud.
title: Administrator first steps
feature: Administration & Configuration
role: Admin
level: Beginner
exl-id: b60236da-20ae-4bab-b261-6a33d2f70e23
TQID: 'https://experienceleague.adobe.com/GfadY-knTwzXCB-n1AZ9u3PtoAyJokn1OXu3elRhgXk'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Administrator first steps {#start-target}

>[!BEGINSHADEBOX]

**On this page:** Learn the first tasks that a [!DNL Target] administrator completes after receiving the invitation to the [!DNL Adobe Experience Cloud].

>[!ENDSHADEBOX]

The first tasks are to get invited, accept the invitation and link the [!DNL Target] account, and assign the **[!UICONTROL Approver]** role. After these tasks, set up the users for [!DNL Target Standard] or [!DNL Target Premium] as described in [Manage users](/help/main/administrating-target/c-user-management/c-user-management/user-management.md).

When ready to configure account defaults, see [Get started with administering Target](/help/main/administrating-target/administrating-target.md). For help finding **[!UICONTROL Administration]** in the UI, see [Understand the [!DNL Target] UI](/help/main/c-intro/understand-the-target-ui.md).

## Get invited to [!DNL Target] {#get-invited}

A system administrator in the [!DNL Adobe Admin Console] must add the administrator as a user in [!DNL Target] by inviting them to join. The system administrator should also add them to one or more role-specific product profiles (groups of users). Both tasks are done in the [Adobe Admin Console](https://adminconsole.adobe.com).

For step-by-step guidance, see [Learn how to manage users and product profiles](https://helpx.adobe.com/enterprise/using/users.html) in the Adobe Enterprise documentation.

After the system administrator completes these steps, an invitation email is sent.

## Accept the invitation {#accept-invitation}

After the invitation to join the [!DNL Adobe Experience Cloud] arrives, accept it, sign in, and accept the **[!UICONTROL End User License Agreement]** (EULA).

Use the following steps to accept the invitation and link [!DNL Target] to the [!DNL Experience Cloud] account:

1. Accept the invitation to the [!DNL Adobe Experience Cloud].
1. When prompted, create an Adobe ID if one does not exist yet, or sign in with the existing Adobe ID.
1. Accept the **[!UICONTROL Terms of Use]**.
1. Review the summary of the steps completed so far, and then click **[!UICONTROL Continue to Experience Cloud]**.
1. Sign in to the [!DNL Adobe Experience Cloud] and click **[!UICONTROL Link Account]**.

   >[!NOTE]
   >
   >If the account is not linked, [!DNL Target] cannot be accessed.

   All **[!UICONTROL Experience Cloud]** products appear on the linking page. Click **[!UICONTROL Link Target]**, and then enter the [!DNL Target] username and password.
1. Click **[!UICONTROL Continue to Experience Cloud]**.

   At this point, there might not yet be product profiles with entitlements to link. The system administrator can assign those in the [!DNL Adobe Admin Console].
1. Optionally, watch the video that introduces the [!DNL Adobe Experience Cloud].
1. To refresh the privileges and open the product, sign out of the [!DNL Adobe Experience Cloud], and then sign back in.

The next task is to [assign the Approver role](#assign-approver).

## Assign the Approver role {#assign-approver}

After accepting the invitation and signing in, confirm that [!DNL Target] appears in the [!DNL Experience Cloud] account, and then assign the **[!UICONTROL Approver]** role for [!DNL Target].

The guidance depends on the license of the organization:

* For a [Target Standard](/help/main/c-intro/intro.md#section_ACD5EFF17AAB4E979CBEFA0145CCD905) license, see [Learn how to specify roles and permissions](/help/main/administrating-target/c-user-management/c-user-management/user-management.md#roles-permissions).
* For a [Target Premium](/help/main/c-intro/intro.md#premium) license, see [Step 6: Specify roles and permissions](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#specify-roles).



{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-start-target.md}}
