---
keywords: faq;frequently asked questions;analytics for target;a4T;metric;metric definitions
description: Find answers to questions about metric definitions and using Analytics for [!DNL Target] (A4T). A4T enables Analytics reporting for [!DNL Target] activities.
title: Metric definitions - A4T FAQ
feature: Analytics for Target (A4T)
role: User
level: Intermediate
exl-id: 97442622-ba6d-46f8-bfac-72638875d889
TQID: 'https://experienceleague.adobe.com/CLUm25T-5PCOzdXVL94kCgvqM-OL3dZzWXkG1qmN8IE'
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
---
# Metric definitions - A4T FAQ {#a4t-faq-metric-definition}

>[!BEGINSHADEBOX]

**On this page:** Learn the answers to frequently asked questions about metric definitions when [!DNL Analytics] is used as the reporting source for [!DNL Target] (A4T).

>[!ENDSHADEBOX]

This page answers frequently asked questions about metric definitions when [!DNL Adobe Analytics] is used as the reporting source for [!DNL Adobe Target] (A4T).

+++ Expiration of the activity membership

The default expiration for the activity is 90 days after the last interaction of a visitor with the activity. The actions of a visitor are counted in the activity until then, even if the visitor does not see the activity again. This setting can be adjusted by Client Care if needed. This setting is global for all activities, however, so it should not be adjusted for one case.

+++

+++ Advanced Settings not accessible for goal metrics

The **[!UICONTROL Advanced Settings]** options are not available for activities that use [!DNL Analytics] as the reporting source (A4T).

For activities that use A4T, the goal metric always uses the **[!UICONTROL Increment Count & Keep User in Activity]** and **[!UICONTROL On Every Impression]** settings. These settings are *not* configurable.

For non-A4T activities, the [Advanced Settings options](/help/main/c-activities/r-success-metrics/success-metrics.md#section_7CE95A2FA8F5438E936C365A6D43BC5B) manage how success is measured. Options include adding dependencies, choosing whether to keep the user in the activity or remove the user, and whether to count the metric once per entrant or on every impression. The **[!UICONTROL Advanced Settings]** options are accessed in a non-A4T activity by clicking the vertical ellipses > **[!UICONTROL Advanced Settings]**, as shown below:

![Advanced Settings](/help/main/c-activities/r-success-metrics/assets/advanced-settings.png)

+++

+++ Calculated metrics and the SiteCatalyst:Event mbox

Calculated metrics create custom metrics that are derived from segments or mathematical calculations. In the past, the `SiteCatalyst:Event` mbox was used where `evar27=shoes` and the event is `purchase`. Now, a segment is created where `evar27=shoes`, and then a calculated metric is created where the event is `purchase`, with the segment applied. These metrics can be created at any time, even after the activity is underway. They can then be used on any report in [!DNL Analytics].

+++

+++ Attribution of conversions to multiple campaigns

Yes, A4T attributes conversions to multiple campaigns when the "Full Allocation" setting is used.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-metric-definition.md}}
