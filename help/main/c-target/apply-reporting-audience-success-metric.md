---
keywords: Targeting;audience;reporting;success metric
description: Learn how to choose a success metric in [!DNL Adobe Target] that qualifies the user for the reporting audience.
title: Can I Apply a Reporting Audience To A Success Metric?
feature: Success Metrics
role: User
level: Intermediate
exl-id: 6b2f6669-6178-4da4-850d-8b1ce796a50d
TQID: 'https://experienceleague.adobe.com/n3iyCzlY5oDOrCEqvo6nO51PvknlySPCMasQZ0JfIEM'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: eb2bfbe8-b0f3-4cc3-ae8d-af79179585eb
    internal-label: Success metrics
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
---
# Apply a reporting audience to a success metric {#apply-reporting-audience}

>[!BEGINSHADEBOX]

**On this page:** Learn how to apply a reporting audience to a success metric, so that reporting shows data for that audience from the chosen point of the activity onward.

>[!ENDSHADEBOX]

For all activities, the **[!UICONTROL Applied At]** drop-down list applies an audience to a success metric, so that reporting numbers can be viewed after the metric has been reached and for subsequent actions. For example, an activity targets all visitors who enter from the home page and reach the conversion page. To drill down on the visitors who added more than $50 to the cart before converting, apply the audience to the success metric that is reached at that point.

![success_metric image](assets/success_metric.png)

## Choose where the audience applies {#applied-at}

The **[!UICONTROL Applied At]** drop-down list potentially provides three categories. Each category corresponds to an mbox that the visitor must have reached.

| Category | The visitor must have reached |
| --- | --- |
| Any visitors to the activity | An mbox on the entry page of the activity |
| Only visitors who reach a certain step in the activity | An mbox that defines a point in the middle of the activity |
| Only visitors who reach conversion | The conversion mbox at the end of the activity |

>[!NOTE]
>
>[Success metrics](/help/main/c-activities/r-success-metrics/success-metrics.md#overview) are available only if they are configured for the activity. If no success metrics are defined, the drop-down list shows only two options: **[!UICONTROL Campaign Entry]** and **[!UICONTROL Conversion]**.

## How the audience filters the data {#how-it-filters}

The metrics are considered in their order in the activity definition, with the **[!UICONTROL Primary Goal]** being last. Only the success metrics starting from the one to which the audience is applied show reporting data segmented by the audience. The success metrics that precede it are not segmented by the audience and show all visitor data.

For example, consider an activity that has Success Metric1, Success Metric2, Success Metric3 and the Primary Goal. Reporting Audience1 is set on "Entry" and reporting Audience2 is set on Success Metric2. The audiences filter the reporting data as follows:

||Visitors|Success Metric1|Success Metric2|Success Metric3|Primary Goal|
|---|---|---|---|---|---|
|Audience1|Applied|Applied|Applied|Applied|Applied|
|Audience2|Not applied|Not applied|Applied|Applied|Applied|

## View segmentation in reporting {#view-segmentation}

To view the segmentation in reporting, select the desired audience from the **[!UICONTROL Audience]** drop-down list in the report of the activity.

![reporting_audience_dropdown image](assets/reporting_audience_dropdown.png)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-apply-reporting-audience-success-metric.md}}
