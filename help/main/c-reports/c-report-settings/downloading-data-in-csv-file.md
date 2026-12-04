---
keywords: reports;download reports;csv;success metrics;order details
description: Learn how to download data from Adobe [!DNL Target] activities in a CVS format for quick import into Excel, Access, or other data analysis programs.
title: How Do I Download Report Data In A CSV File?
feature: Reports
role: User
level: Intermediate
exl-id: b4387184-8730-4367-8bc3-52d8fbe2583e
TQID: 'https://experienceleague.adobe.com/-1FEosKnw-h8hRoK-VTO9VZsi5vIghnMnZp-fUUXo2U'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
---
# Download data in a CSV file {#download-csv}

>[!BEGINSHADEBOX]

**On this page:** Learn how to download report data in CSV format, what each exported report contains, and which limitations apply.

>[!ENDSHADEBOX]

Downloading report data in .csv format lets you import it quickly into [!DNL Excel], [!DNL Access], or other data analysis programs.

## Best practices

* Pass the `orderTotal` parameter to record an order.
* Values passed through the `ProductPurchasedId` mbox parameter are listed in the **[!UICONTROL Order Details]** report.
* Include an `orderID` and an `orderTotal`, so that duplicate orders are ignored automatically.

## Caveats {#section_49B9590904A645B18E694B4EFFFC1DEF}

The following caveats apply to the **[!UICONTROL Download]** option:

| Caveat | Details |
|--- |--- |
|Reports available for download|You can download both reports for **[!UICONTROL A/B Test]**, **[!UICONTROL Automated Personalization]**, **[!UICONTROL Experience Targeting]**, and **[!UICONTROL Multivariate]** activities. You cannot download the **[!UICONTROL Success Metrics]** report for **[!UICONTROL Recommendations]** activities.|
|Experiences with no data|Experiences with no associated data are not recorded in the downloaded report.|
|Audiences|Audiences applied in the [!DNL Target] reporting UI do not carry over to the downloaded report.|
|Multiple metrics|Reports generated for download as .csv files are inconsistent if the activity uses more than one metric. The downloadable report is generated based on the report settings only and considers the same value for any other metrics used. The source of truth is always the report displayed in the [!DNL Target] UI.|

## Download a report

Two reports are available for download. Select the one that matches the analysis that you want to perform.

1. Click **[!UICONTROL Activities]**, then click the desired activity from the list. To filter a long list of activities, see [Display a report](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B).
1. Click the **[!UICONTROL Reports]** tab.
1. Click the **[!UICONTROL Download]** ( ![Download icon](/help/main/assets/icons/Download.svg) ) icon, then select the report type to download for analysis in [!DNL Excel] and other tools:

   * [**[!UICONTROL Export Report to CSV]**](#section_38BD9743EB254453B5F4A0A6F2720CD3)
   * [**[!UICONTROL Export Order Details to CSV]**](#section_96B3F578F91F4CA3AFE38BACA2A0F11E)

    ![Download menu](assets/download.png)

## [!UICONTROL Export Report to CSV] {#section_38BD9743EB254453B5F4A0A6F2720CD3}

The **[!UICONTROL Success Metrics]** report provides information about your success metrics, as well as the following metrics that are not available in the [!DNL Target] UI:

* Mean time to conversion in hours, which shows how long it takes the average visitor to reach the conversion point.
* Sum of revenues, squared, for offline statistical confidence calculations.

The data is saved until the end of the activity.

>[!NOTE]
>
>The CSV report includes only raw data. It does not include calculated metrics such as revenue per visitor, lift, or the confidence used for A/B tests. To calculate these metrics, download the [!DNL Target] [Complete Confidence Calculator](/help/main/assets/complete_confidence_calculator.xlsx) Excel file and enter the values of the activity, or review [Statistical calculations in A/Bn tests](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

## [!UICONTROL Export Order Details to CSV] {#section_96B3F578F91F4CA3AFE38BACA2A0F11E}

The **[!UICONTROL Order Details]** report provides information about your orders. It works only if you have orders. The following table describes the information that it contains:

| Information | Details |
|--- |--- |
|Order date and time|The date and time at which the order was placed.|
|Order amount|Available if you inserted a Place Order mbox.|
|Order flag|Indicates duplicate or extreme orders. For the rules that determine when an order is flagged as extreme, see [Exclude extreme values](/help/main/c-reports/c-report-settings/excluding-extreme-orders.md#exclude-extreme-values).|
|Product ID|The total length of the product IDs, concatenated with commas, must not exceed 255 characters. Otherwise, the IDs do not display properly in the report. For example, if your order has products with the IDs "aa, bb", the total length is "aa,bb" = 5.|
|Experience|In the **[!UICONTROL Order Details]** report for **[!UICONTROL A/B Test]**, **[!UICONTROL Experience Targeting]** (XT), and **[!UICONTROL Multivariate Test]** (MVT) activities, the **[!UICONTROL Experience]** column contains the experience `localId`. This is the value output from the `$campaign.recipe.id` in offer tokens.<br>**[!UICONTROL Automated Personalization]** (AP) activities do not have an **[!UICONTROL Experience]** column. The **[!UICONTROL Algorithm Name]** column was replaced with the "Control" versus "Targeted" terminology, as shown elsewhere in [!DNL Target].<br>**[!UICONTROL Recommendations]** activities were not affected.|

>[!NOTE]
>
>* Order report data includes four weeks of data for the default environment (host group) and two weeks for all non-default environments.
>* Revenue metrics that are set to **[!UICONTROL Increment count and keep the user in the activity]** log order details only for the first order made by the same visitor. All subsequent orders increase the conversion count, but they do not add revenue to RPV, AOV, or Sales, and they are not included in the **[!UICONTROL Order Details]** report.


{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-downloading-data-in-csv-file.md}}
