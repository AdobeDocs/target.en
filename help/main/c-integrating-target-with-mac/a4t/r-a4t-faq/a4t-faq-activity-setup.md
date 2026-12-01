---
keywords: faq;frequently asked questions;analytics for target;a4T;activity setup
description: Find answers to questions about activity setup when using Analytics for [!DNL Target] (A4T). A4T lets you use Analytics reporting for [!DNL Target] activities.
title: Where Can I Find FAQs About Activity Settings with A4T?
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
# Activity settings - A4T FAQ

This topic contains answers to questions that are frequently asked about activity setup and using [!DNL Analytics] as the reporting source for [!DNL Target] (A4T).

## Which activity types are support [!DNL Analytics] as the reporting source (A4T)? {#section_5E4F58CD25A5424E869E6FE0803968EF}

+++Answer
For a full list, see "Supported Activity Types" in [Adobe Analytics as the Reporting Source for Adobe Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md#concept_7540C8C04259434AB6EE33B09F47A1DE).

+++

## Can I use the same activity name for two activities from separate workspaces when using A4T reporting?

+++Answer

Do not use the same activity name for two activities from separate [workspaces](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) that are using A4T reporting.

Although this is supported when using [!DNL Target] as the reporting source, using the same activity name for two activities is not supported when using [!UICONTROL Analytics for Target] as the reporting source.

+++

## While configuring my Goal Metrics, why cannot I access Advanced Settings?

+++Answer
For activities using [!DNL Analytics] as the reporting source (A4T), the goal metric uses the "[!UICONTROL Increment Count & Keep User in Activity]" and "[!UICONTROL On Every Impression]" settings. These settings are *not* configurable. 

For more information, see "While configuring my goal metrics, why cannot I access the Advanced Settings options?" in [Metric definitions - A4T FAQ](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-metric-definition.md).

+++

## I just created an activity. Why do not I see any data coming in? {#section_9F8092BE4225442896F926540292F221}


+++Answer
When an activity is created, [!DNL Target] sends a classification file to [!DNL Analytics]. Although [!DNL Analytics] is capturing and processing the data, it does not show that in the reports until the classification file has been updated. This process can take 24 to 72 hours to complete. If after 72 hours you do not see your data, [contact Client Care](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C). Alternately, if you know you launch an activity, you can create the activity a few days beforehand and the classifications are sent when the activity is saved. That way, data appears in the reports upon launch. Please note that it takes 45-90 minutes for data to be processed in [!DNL Analytics].

+++

## Why cannot I select Analytics as my reporting source when I create an activity? {#section_9F4F69C3085F4C2480AF439127EB27CD}

+++Answer
You can change your [!UICONTROL Reporting Settings] options in [!UICONTROL Administration].

1. In [!DNL Target], click **[!UICONTROL Administration]**. 
1. In the **[!UICONTROL Experience Cloud solution used for reporting]** drop-down list, click **[!UICONTROL Select per Activity]**.

![select-per-activity image](assets/select-per-activity.png)

The **[!UICONTROL Reporting Source]** drop-down list is enabled in the **[!UICONTROL Goal & Settings]** screen for creating and editing activities.

To always use [!DNL Analytics] as the reporting source, select **[!UICONTROL Adobe Analytics]** from the drop-down list in [!UICONTROL Administration].

+++

## Can a visitor switch between targeted and controlled experiences in different visits in an Auto-Target activity that uses A4T?

+++Answer
The following is true assuming the visitorId does not change for a visitor between visits.

If the traffic-allocation percentage is adjusted mid-activity, it is possible that a visitor could move between targeted and control experiences. 

If the percentages are not adjusted mid-activity, a visitor who initially sees the control is always sent to control. A visitor that is sent to targeted experiences is always sent to targeted experiences. 

* After being in the targeted "bucket" of traffic, the visitor can be sent to a different experience from visit to visit if the machine-learning models determine that a different experience is relevant for the new visit.
* After being assigned to the control "bucket" of traffic, a visitor will always see the same experience because experience assignment is based on a deterministic pseudo-random hash of the visitor's visitorId.

+++

## Can I use a binomial [!DNL Analytics] metric with a segment applied as the optimizing goal in an [!UICONTROL Auto-Allocate] activity? {#binomial}

+++Answer
You cannot use an [!DNL Analytics] metric with a segment applied as the optimizing goal in an [!UICONTROL Auto-Allocate] activity. As a workaround you can define a Custom Event that achieves the same objective and use that as the optimizing goal metric.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-activity-setup.md}}
