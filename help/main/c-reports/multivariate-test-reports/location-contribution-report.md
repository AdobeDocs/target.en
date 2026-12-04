---
keywords: mvt;multivariate test;location contribution report
description: Learn how to use the Location Contribution report for Adobe [!DNL Target] [!UICONTROL Experience Targeting] activities that show the performance of each element and each offer.
title: How Do I Use the [!UICONTROL Location Contribution] Report for [!UICONTROL Multivariate Test] activities?
feature: Reports
role: User
level: Intermediate
exl-id: 2fb7d2b3-d981-44fd-9bb2-021903605a09
TQID: 'https://experienceleague.adobe.com/oS9GtjO8wG2bcAWQWj3IWtwAgtfGHnHMYwPd-8u0zjc'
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
---
# [!UICONTROL Location Contribution] report (MVT) {#location-contribution-report}

>[!BEGINSHADEBOX]

**On this page:** Learn how to read the **[!UICONTROL Location Contribution]** report of a multivariate test, including its element table and its offer table.

>[!ENDSHADEBOX]

The **[!UICONTROL Location Contribution]** report shows the performance of each element and each offer of a multivariate test (MVT) activity. The top of the report shows the metric, the start and end dates, and the audience used in the report. You can change any of these factors.

To display the report, click the **[!UICONTROL Location Contribution]** ( ![Location Contribution icon](/help/main/assets/icons/LocationContribution.svg) ) icon on the **[!UICONTROL Reports]** tab of the activity. For the other views and reports, see [Display a report](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B).

## Considerations

Keep in mind the following information as you work with the **[!UICONTROL Location Contribution]** report:

* The audience and metric pickers are available only if [!DNL Analytics] is used as the reporting source (A4T).
* The data for the report is fetched from the [!DNL Target] backend, even if the activity is configured to use **[!UICONTROL Analytics as the reporting source]** (A4T).
* The data for the report is fetched for the "Production" environment, even if a different default environment is defined at the [!DNL Target] account level.

## Report tables

The **[!UICONTROL Location Contribution]** report includes two tables.

### Element table

The first table shows the relative influence of each element. It shows which of the elements where you have added offers results in the most conversions.

![Location Contribution report with the influence chart and the table of elements](/help/main/c-reports/assets/locationcontributiontop.png)

### Offer table

The second table provides an offer-level report. It shows the conversion rate, the lift, and the confidence of each offer in each element. This table helps you determine which offers are the most successful. The second column shows the values of the selected metric (conversion rate, RPV, AOV, orders, or engagement metrics) for the offer and one standardization.

![Location Contribution report with the table of offers](/help/main/c-reports/assets/locationcontributionbottom.png)

## Training video: Create an MVT Test

This video demonstrates how to create a multivariate test using the [!DNL Target] three-step guided workflow. The **[!UICONTROL Location Contribution]** report is described beginning at 8:45.

>[!VIDEO](https://video.tv.adobe.com/v/17395)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-multivariate-test-reports-location-contribution-report.md}}
