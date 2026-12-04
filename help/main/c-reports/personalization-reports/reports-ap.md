---
keywords: Targeting;AP reports;automated personalization reports;activity level report;offer level report;offer detail report;faq
description: Learn how to interpret the Automated Personalization Summary report in Adobe Target. You can switch to the Automated Segments and Important Attributes reports from this report.
title: How Do I Use the Automated Personalization Summary Reports?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="See what's included in Target Premium."
feature: Reports
role: User
level: Intermediate
exl-id: 2708eba4-72d5-4e6b-b01b-d27de03463b2
TQID: 'https://experienceleague.adobe.com/Gj9Jo0NHnSxGE4BpvFbd0SudYjbkP4yrV3GFHWHNPjw'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
---
# Automated Personalization Summary reports {#ap-summary-reports}

>[!BEGINSHADEBOX]

**On this page:** Learn how to display and interpret the **[!UICONTROL Activity Level]** and **[!UICONTROL Offer Level]** summary reports of an **[!UICONTROL Automated Personalization]** activity.

>[!ENDSHADEBOX]

Specialized summary reports are available to users of **[!UICONTROL Automated Personalization]** activities in [!DNL Adobe Target]. They compare the performance of the personalization algorithm with randomly served content, at the level of the activity and at the level of each offer.

>[!NOTE]
>
>**[!UICONTROL Automated Personalization]** is available as part of the [!DNL Target Premium] solution. It is not included with [!DNL Target Standard] without a [Target Premium license](/help/main/c-intro/intro.md#premium).

## Display the reports

The reports are available from the **[!UICONTROL Reports]** tab of the activity.

1. Access the **[!UICONTROL Activities]** menu and select the desired **[!UICONTROL Automated Personalization]** activity from the list.

1. Access the **[!UICONTROL Reports]** menu.

1. (Optional) Click the **[!UICONTROL Download]** ( ![Download icon](/help/main/assets/icons/Download.svg) ) icon to download the summary view (for example, the comparison of Control and Targeted traffic), broken down by all available success metrics.

**[!UICONTROL Automated Personalization]** provides the following reports:

| Report | Details |
|--- |--- |
|**[!UICONTROL Activity Level]**|See [Activity Level report](#section_6F72FC5C790B4492B3DCECBFFA971337).|
|**[!UICONTROL Offer Level]**|See [Offer Level report](#section_CAA6409879E349C6906E2BE8156D87A1).|
|**[!UICONTROL Automated Segments]**|See [Personalization Insights reports](#personalization-insights-reports).|
|**[!UICONTROL Important Attributes]**|See [Personalization Insights reports](#personalization-insights-reports).|

The icons that open the reports are highlighted in the following illustration:

![Report toolbar of an Automated Personalization activity with the view icons highlighted](/help/main/c-reports/assets/summary-report-ap.png)

## Activity Level report {#section_6F72FC5C790B4492B3DCECBFFA971337}

The **[!UICONTROL Activity Level]** report compares the aggregate performance of an **[!UICONTROL Automated Personalization]** algorithm with that of randomly served content (control).

The standard rules of results interpretation for A/B testing still apply, including lift, confidence, trending, duration, and so on. For more information about interpreting results, see [Statistical calculations in A/Bn tests](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

## Offer Level report {#section_CAA6409879E349C6906E2BE8156D87A1}

The **[!UICONTROL Offer Level]** report for the Random Forest experience compares the performance of each algorithm-applied offer with the same randomly served offer (Control). For this reason, do not compare offers against each other in this view.

Click the experience algorithm (Random Forest or control) to view the **[!UICONTROL Offer Level]** report. The following icons indicate the state of the algorithm model:

| Icon | Meaning |
|--- |--- |
|Clock|The algorithm model is still building.|
|Check mark|The base algorithm has been established.|

Offers can be shown within [reporting groups](/help/main/c-activities/t-automated-personalization/offer-reporting-groups-in-automated-personalization.md), and these reporting groups can be collapsed and expanded. Click **[!UICONTROL Control]** or **[!UICONTROL Targeted]** in the table to view the information rolled up by reporting group, rather than by offer.

## Personalization Insights reports {#personalization-insights-reports}

The **[!UICONTROL Automated Segments]** and **[!UICONTROL Important Attributes]** icons open the two **[!UICONTROL Personalization Insights]** reports. The **[!UICONTROL Automated Segments]** report shows how automated segments defined by the [!DNL Target] personalization models responded to the offers and experiences in the activity. The **[!UICONTROL Important Attributes]** report shows the top attributes that influenced the model and their relative importance. For more information, see the [Automated Segments report](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md) and the [Important Attributes report](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md).

## Differences between the Activity Level and Offer Level data

The data of the two reports differs, because each report counts a different element.

### Activity Level report

The visits recorded in the **[!UICONTROL Activity Level]** report are the number of visits to the control experience (or experiences) versus the "targeted" traffic. Targeted traffic includes a mix of exploration traffic and personalized traffic.

### Offer Level report

The impressions recorded in the **[!UICONTROL Offer Level]** report are the number of impressions of each offer. In an activity with more than one location, the total number of visits recorded in the **[!UICONTROL Offer Level]** report across all reporting groups is therefore equal to the number of visits recorded for Control or Targeted traffic in the **[!UICONTROL Activity Level]** report, multiplied by the total number of locations in the activity.

Impressions of default content that occur in locations where default content was an available option are recorded in the "Default Content" offer group. Impressions of offers that were not assigned to a reporting group are recorded in the "Ungrouped" offer group.

>[!NOTE]
>
>The number of impressions recorded in the **[!UICONTROL Offer Level]** report might not be an exact integer multiple of the number of visits recorded in the **[!UICONTROL Activity Level]** report. This is due to minor discrepancies that occur in the capture of reporting data traffic over the internet (the typical discrepancy rate is below 5%). The number of impressions is also not an exact multiple when the number of locations available in the activity changed after the activity was activated.

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-personalization-reports-reports-ap.md}}
