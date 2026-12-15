---
keywords: Target;reports;report settings;extreme orders;extreme values
description: Learn how to exclude extreme values from affecting reports in Adobe [!DNL Target] so a few unusual orders do not affect your activity results.
title: How Do I Exclude Extreme Values in Reports?
feature: Reports
role: User
level: Intermediate
exl-id: fd2d0c18-62c0-41e0-800c-b2ae123f0e74
TQID: 'https://experienceleague.adobe.com/yQtG4u-sLVJ66PezWW9ZgmY8ZuK177m-hLdQq-zlmfI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
---
# Exclude extreme values {#exclude-extreme-values}

>[!BEGINSHADEBOX]

**On this page:** Learn how extreme order values are flagged in [!DNL Adobe Target] reports and how to exclude them from your report data.

>[!ENDSHADEBOX]

Excluding extreme values prevents a few unusual orders from affecting the results of an activity in [!DNL Adobe Target] reports. An example of an unusual order is a coach who buys uniforms for an entire team, as opposed to individual shoppers who buy individual uniforms.

>[!NOTE]
>
>The **[!UICONTROL Exclude Extreme Values]** flag is available only for activities with the **[!UICONTROL Revenue]** and **[!UICONTROL Engagement]** metric types.

## How extreme values are flagged

[!DNL Target] flags extreme values automatically, according to the following rules. You can switch between displaying and excluding the flagged values in your reports.

* The extreme values of an activity are excluded once the activity has run for one hour or has received 15 orders, whichever comes first.
* A value is extreme when it is more than 3 standard deviations above or below the average order value. The calculation uses the last month of data, up to the time at which it is made.
* The order value of a flagged order is replaced with the average order value of the experience for the last month, excluding the extremes. The order is also marked as extreme in the **[!UICONTROL Order Details]** report and in the CSV download for daily results.

## When to use the filter

The filter is particularly useful with RPV. RPV combines conversion rate and average order value, which often exposes the volatility of both metrics. If you use RPV and the orders do not appear to be normally distributed, applying the extreme order filter can produce more normal results.

## Exclude extreme values from your reports

Turn on the **[!UICONTROL Exclude Extreme Values]** toggle in the report settings of the activity.

1. Open an activity with the **[!UICONTROL Revenue]** or **[!UICONTROL Engagement]** metric type and click the **[!UICONTROL Reports]** tab.
1. Click the **[!UICONTROL Report Settings]** ( ![Report Settings icon](/help/main/assets/icons/Setting.svg) ) icon to open the **[!UICONTROL Settings]** dialog box.

   ![Settings dialog box with the Exclude Extreme Values toggle](/help/main/c-reports/c-report-settings/assets/exclude_extreme_values.png)

1. Set the **[!UICONTROL Exclude Extreme Values]** toggle to On or Off, as desired.
1. Click **[!UICONTROL Save]**.

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-excluding-extreme-orders.md}}
