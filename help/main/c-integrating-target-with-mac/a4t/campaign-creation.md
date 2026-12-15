---
keywords: a4t;A4T;Analytics as the reporting source for Target
description: Learn how to configure an activity in Adobe [!DNL Target] that uses Adobe Analytics as the reporting source (A4T).
title: Create an activity that uses Analytics as the reporting source
feature: Analytics for Target (A4T)
role: User
level: Intermediate
exl-id: 6a09764a-8bf1-4f69-b871-fb23136f933e
TQID: 'https://experienceleague.adobe.com/7fdf22c0HzpPYQbKgGjHEy23oJQsjQTJpfqy93mG1kI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
---
# Create an activity that uses Analytics as the reporting source {#create-a4t-activity}

>[!BEGINSHADEBOX]

**On this page:** Learn how to create an activity in [!DNL Adobe Target] that uses [!DNL Adobe Analytics] as the reporting source (A4T).

>[!ENDSHADEBOX]

An activity in [!DNL Adobe Target] can use [!DNL Adobe Analytics] as the reporting source (A4T). Creating such an activity is similar to setting up a regular [!DNL Target] activity, with a few important differences. For example, a segment for reporting cannot be selected while the activity is created, because all the segments available in [!DNL Analytics] can be applied when a report is viewed.

## Before you begin {#before-you-begin}

Before setting up an activity that uses [!DNL Analytics] as the reporting source, establish the goal of the activity, such as improving revenue per visitor (RPV) or increasing clicks on the shopping cart. Choose a final success metric for the activity. More metrics can be selected at any time in [!DNL Analytics], but a particular metric that the test is expected to affect must still be specified.

## Considerations {#a4t-activity-considerations}

The following points describe how an A4T activity differs from a regular activity.

### Activity names

* An activity name cannot include the "%" character if [!DNL Analytics] is used as the reporting source.
* The same activity name must not be used for two activities from separate [workspaces](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) that are using A4T reporting.

### Activity goal {#activity-goal}

Each activity requires a success metric as its goal. The goal is the conversion activity that signals a successful activity. As a best practice, never run a test without a goal to improve in some specific way. Setting a goal does not prevent the use of another metric when the test results are evaluated. The goal is, however, a reminder of the one thing to improve with the activity.

A custom [!DNL Target]-based metric can be sent to [!DNL Analytics] instead of relying only on [!DNL Analytics] data. For example, clicking a page, which [!DNL Analytics] does not usually track, can be monitored. This custom metric is sent to [!DNL Analytics] automatically from the [!DNL Target] server, and it appears as the "[!DNL Target] Conversion" metric in the metrics selector in [!DNL Analytics]. The [!DNL Target] Conversion metric is empty when [!DNL Analytics] metrics are used.

### Visitors after the goal

The visitor remains in the activity after reaching the goal. The visitor continues to see the activity content but is not counted as a new activity entry.

### Audiences for reporting

When an activity is set up after [!DNL Analytics] is set as the reporting source, there is no option to set up audiences for reporting. [!DNL Analytics] segments are available in the [!DNL Target] Activities report.

## Create the activity {#create-activity}

The following steps create an activity whose reporting is based on [!DNL Analytics] data. For the A4T naming rules, see [Considerations](#a4t-activity-considerations).

1. Click **[!UICONTROL Create Activity]**.

1. Select the activity type and begin setting up the activity.

   To create an **[!UICONTROL Auto-Allocate]** or **[!UICONTROL Auto-Target]** activity, see [A4T support for Auto-Allocate and Auto-Target activities](/help/main/c-integrating-target-with-mac/a4t/a4t-at-aa.md).

1. In the **[!UICONTROL Settings]** step of the activity creation flow, choose **[!UICONTROL Adobe Analytics]** and specify the company.
    ![](assets/campaign_creation_1.png)

1. Select a report suite.

   Any report suite that is available in [!DNL Analytics] can be chosen. The report suite defines where the collected data is available. Virtual report suites are not included in the report suite list.

   +++ Troubleshoot report suite selection

   **No report suites are available, although the account is properly set up.** Check the [!DNL Analytics] company. If the [!DNL Adobe Experience Cloud] account is tied to more than one [!DNL Analytics] company, log out of [!DNL Target], and log in to [!DNL Analytics] under the right company. Then return to [!DNL Target], and the report suites load.

   **The expected report suite is not listed.** Only report suites that are provisioned to connect to [!DNL Target] are available for selection. First log out and log back in to the [!DNL Adobe Experience Cloud], then try again. If one or more report suites are still missing from the list, [contact Customer Care](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

   +++

1. Specify the tracking server. See [Use an Analytics tracking server](/help/main/c-integrating-target-with-mac/a4t/analytics-tracking-server.md#analytics-tracking-server).

1. Define the experience.

1. Specify the activity goal. Any [!DNL Analytics] metric that is available in the [!DNL Analytics] metric selector can be chosen. For more information, see [Activity goal](#activity-goal).

1. Click **[!UICONTROL Save]**.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-campaign-creation.md}}
