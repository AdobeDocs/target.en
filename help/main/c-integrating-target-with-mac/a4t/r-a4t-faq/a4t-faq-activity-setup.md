---
keywords: faq;frequently asked questions;analytics for target;a4T;activity setup
description: Find answers to questions about activity setup when using Analytics for [!DNL Target] (A4T). A4T enables Analytics reporting for [!DNL Target] activities.
title: Activity settings - A4T FAQ
feature: Analytics for Target (A4T)
role: User, Admin
level: Intermediate
exl-id: 8a8cdbb9-89f6-4e4a-a53e-8f33adab4d61
TQID: 'https://experienceleague.adobe.com/y4pSMxqYoXPMyrkG7ZW9XuJP-R2iVaH2OqhcXn02Vs8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Activity settings - A4T FAQ {#a4t-faq-activity-setup}

>[!BEGINSHADEBOX]

**On this page:** Learn the answers to frequently asked questions about activity setup, the reporting source and the goal metrics when [!DNL Analytics] is used as the reporting source for [!DNL Target] (A4T).

>[!ENDSHADEBOX]

This page answers frequently asked questions about activity setup and about using [!DNL Adobe Analytics] as the reporting source for [!DNL Adobe Target] (A4T).

## Activity types, names and goals

+++ Activity types that support Analytics as the reporting source (A4T)

For a full list, see "Supported Activity Types" in [Adobe Analytics as the Reporting Source for Adobe Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md#get-started-a4t).

+++

+++ Same activity name for two activities from separate workspaces

Do not use the same activity name for two activities from separate [workspaces](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) that are using A4T reporting.

Although this is supported when [!DNL Target] is the reporting source, using the same activity name for two activities is not supported when **[!UICONTROL Analytics for Target]** is the reporting source.

+++

+++ Advanced Settings not accessible for goal metrics

For activities that use [!DNL Analytics] as the reporting source (A4T), the goal metric uses the **[!UICONTROL Increment Count & Keep User in Activity]** and **[!UICONTROL On Every Impression]** settings. These settings are *not* configurable.

For more information, see "Advanced Settings not accessible for goal metrics" in [Metric definitions - A4T FAQ](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-metric-definition.md).

+++

## Reporting source and data

+++ Analytics cannot be selected as the reporting source when an activity is created

The **[!UICONTROL Reporting Settings]** options can be changed in **[!UICONTROL Administration]**.

1. In [!DNL Target], click **[!UICONTROL Administration]**.

1. In the **[!UICONTROL Experience Cloud solution used for reporting]** drop-down list, click **[!UICONTROL Select per Activity]**.

   ![select-per-activity image](assets/select-per-activity.png)

The **[!UICONTROL Reporting Source]** drop-down list is then enabled in the **[!UICONTROL Goal & Settings]** screen for creating and editing activities.

To always use [!DNL Analytics] as the reporting source, select **[!UICONTROL Adobe Analytics]** from the drop-down list in **[!UICONTROL Administration]**.

+++

+++ No data coming in for an activity that was just created

When an activity is created, [!DNL Target] sends a classification file to [!DNL Analytics]. Although [!DNL Analytics] is capturing and processing the data, it does not show that in the reports until the classification file has been updated. This process can take 24 to 72 hours to complete. If the data still does not appear after 72 hours, [contact Client Care](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

When the launch date of an activity is known, the activity can be created a few days beforehand, and the classifications are sent when the activity is saved. That way, data appears in the reports upon launch. Note that it takes 45 to 90 minutes for data to be processed in [!DNL Analytics].

+++

## Auto-Target and Auto-Allocate

+++ Visitors switching between targeted and control experiences in an Auto-Target activity that uses A4T

The following is true assuming that the visitorId does not change for a visitor between visits.

If the traffic-allocation percentage is adjusted mid-activity, it is possible that a visitor moves between targeted and control experiences.

If the percentages are not adjusted mid-activity, a visitor who initially sees the control is always sent to the control. A visitor who is sent to targeted experiences is always sent to targeted experiences.

* After being in the targeted "bucket" of traffic, the visitor can be sent to a different experience from visit to visit if the machine-learning models determine that a different experience is relevant for the new visit.
* After being assigned to the control "bucket" of traffic, a visitor always sees the same experience, because experience assignment is based on a deterministic pseudo-random hash of the visitorId of the visitor.

+++

+++ Binomial Analytics metric with a segment as the optimizing goal in an Auto-Allocate activity

An [!DNL Analytics] metric with a segment applied cannot be used as the optimizing goal in an **[!UICONTROL Auto-Allocate]** activity. As a workaround, define a Custom Event that achieves the same objective and use it as the optimizing goal metric.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-activity-setup.md}}
