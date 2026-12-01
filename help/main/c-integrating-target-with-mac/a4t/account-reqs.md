---
keywords: Analytics as reporting source;a4t;A4T;requirements
description: Learn how to configure the user account requirements necessary to create an Adobe Analytics-based activity in Adobe [!DNL Target] using Analytics for [!DNL Target] (A4T).
title: User permission requirements
feature: Analytics for Target (A4T)
role: Admin
level: Intermediate
solution: Target,Analytics
exl-id: f56fc525-92da-4814-86c1-18b3a2765f37
TQID: 'https://experienceleague.adobe.com/SGNIoARqe3yN4WvKF4JPIp0t0JCMiSgj--zrjt-ZXJQ'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# User permission requirements {#a4t-permissions}

>[!BEGINSHADEBOX]

**On this page:** Learn the user account requirements for creating an [!DNL Adobe Analytics]-based activity in [!DNL Adobe Target] (A4T).

>[!ENDSHADEBOX]

Creating an [!DNL Analytics]-based activity in [!DNL Target] requires both an [!DNL Analytics] user account and a [!DNL Target] user account. Both accounts must be configured before a report suite can be selected when an [!DNL Analytics] activity is defined. The following table summarizes the requirements, and the sections after it describe how to meet them.

| Product | Requirement |
|---|---|
| [!DNL Adobe Experience Cloud] | The [!DNL Analytics] and [!DNL Target] user accounts are linked to the Adobe ID, and the user is a member of one or more [!DNL Experience Cloud] groups that have access to [!DNL Analytics] and [!DNL Target]. |
| [!DNL Adobe Analytics] | The user has access to the report suite, and access is granted to the [!DNL Web Services Access] group. |
| [!DNL Adobe Target] | No additional privileges are required. |

## Adobe Experience Cloud {#section_3931A2FAD38F4A4FA92CC77B92AF3F0D}

The following tasks link the user accounts and set up their group membership. Complete them in the [!DNL Adobe Experience Cloud] [Admin Console](https://adminconsole.adobe.com).

### Link solution accounts to the Adobe ID

The [!DNL Analytics] and [!DNL Target] user accounts must be linked to the Adobe ID.

For more information, see [Organizations and account linking](https://experienceleague.adobe.com/docs/core-services/interface/administration/organizations.html?lang=en).

### Configure Experience Cloud group membership

The user must be a member of one or more [!DNL Experience Cloud] groups that have access to [!DNL Analytics] and [!DNL Target].

For more information, see [Manage Experience Cloud users and products](https://experienceleague.adobe.com/docs/core-services/interface/manage-users-and-products/admin-getting-started.html).

## Adobe Analytics {#section_8F404FDE9A634534AB0AA4CB3075582B}

To use A4T on a given report suite, the user must have access to that report suite, and access must be granted to the [!DNL Web Services Access] group. The following steps check the report suite access and configure the group access.

1. In the **[!UICONTROL Admin Console]**, click an **[!DNL Analytics]** product profile, then click the **[!UICONTROL Permissions]** tab. The tab lists the report suites that the profile has access to.

1. Make sure that the report suite to be used in [!DNL Target] is one of the report suites listed in the product profile of the user.

   The following illustration shows a product profile that has access to all report suites:

   ![Admin Console Permission tab](/help/main/c-integrating-target-with-mac/a4t/assets/permissions-tab.png)

1. Configure access to the **[!UICONTROL Web Services Access]** group. This access is required to use [!DNL Analytics] as the reporting source for [!DNL Target].

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-account-reqs.md}}
