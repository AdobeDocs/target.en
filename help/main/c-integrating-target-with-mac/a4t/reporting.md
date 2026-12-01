---
keywords: analytics for target;a4t;analytics as the reporting source;analytics
description: Learn how to use Analytics for [!DNL Target] (A4T). A4T provides access to Analytics reports for [!DNL Target] activities that use Analytics metrics and audience segments.
title: A4T reporting
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: cab5dc5f-166a-468e-8382-ae734684afdd
TQID: 'https://experienceleague.adobe.com/oYF9-9IHLmdxfWV-k3FLYd26rkXgOE9CddNTldF9TSY'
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
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
---
# A4T reporting {#a4t-reporting}

>[!BEGINSHADEBOX]

**On this page:** Learn how [!DNL Analytics for Target] (A4T) reports work in [!DNL Analytics] and [!DNL Target], and how to calculate confidence offline for A4T activities.

>[!ENDSHADEBOX]

Using [!DNL Adobe Analytics] as the reporting source for [!DNL Adobe Target] (A4T) provides access to [!DNL Analytics] reports for [!DNL Target] activities. The reports of an activity can be viewed in both [!DNL Analytics] and [!DNL Target]. For reporting best practices with [!DNL Analytics] for [!DNL Target], see [this Adobe Express page](https://express.adobe.com/page/Lo3Spm4oBOvwF/).

## Overview {#section_035A62D65608423285D8A5A54731E2C5}

Both [!DNL Analytics] and [!DNL Target] reports measure entrants (the people who enter the tests), rather than visitors to the site.

Every time a visitor sees activity content on the page, [!DNL Target] makes a direct server-to-server call to [!DNL Analytics], including which activity and experience the visitor saw. [!DNL Target] also calls [!DNL Analytics] whenever the conversion is made. [!DNL Analytics] adds the conversion as a specific new [!DNL Analytics] event named "Activity Conversion", which is tracked along with the other data that [!DNL Analytics] collects.

When the **[!UICONTROL Select]** operation is used and the report is sorted on *Entrants*, only the experiences that received entrants during the selected time period are displayed in the reports.

>[!NOTE]
>
>Reports powered by [!DNL Target] have a latency of four minutes. For activities powered by A4T, in both the [!DNL Target] and [!DNL Analytics] reports, it can take up to 24 hours after the activity is initially saved before the report data can be broken down by experiences. The data collected during the first 24 hours is still accurate and is assigned to the right experience.

## Reports in Analytics {#analytics}

After the A4T integration is enabled, [!DNL Analytics] provides several dimensions and metrics for the A4T reports.

### Dimensions

| Dimension | Description |
|---|---|
| **[!UICONTROL Analytics for Target]** | The parent ID that is passed in through the integration. The format of this dimension is `Activity ID:Experience ID:3rd ID`. The other dimensions are classifications of this dimension. |
| **[!UICONTROL Target Activities]** | A classification of the **[!UICONTROL Analytics for Target]** dimension. |
| **[!UICONTROL Target Experiences]** | A classification of the **[!UICONTROL Analytics for Target]** dimension. |
| **[!UICONTROL Target Activity]** > **[!UICONTROL Experience]** | A classification of the **[!UICONTROL Analytics for Target]** dimension. |
| **[!UICONTROL 3rd ID]** | Can be ignored. |

### Metrics

| Metric | Description |
|---|---|
| **[!UICONTROL Activity Impressions]** | Matches the **[!UICONTROL Entrants]** number in the [!DNL Target] report. |
| **[!UICONTROL Activity Conversions]** | Matches the **[!UICONTROL Custom Conversions]** number in the [!DNL Target] report. |

In [!DNL Analysis Workspace], use the **[!UICONTROL Analytics for Target]** panel to analyze [!DNL Target] activities and experiences with lift and confidence. For more information, see [Analytics for Target (A4T) Panel](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/panels/a4t-panel.html).

>[!IMPORTANT]
>
>If the **[!UICONTROL Target Activities]** report in [!DNL Analytics] lists "unspecified" instead of listing the activities, an update to the provisioned account is required. Contact Customer Care to resolve this issue.

For detailed information and examples, open the [Analytics & Target: Best Practices for Analysis](https://express.adobe.com/page/Lo3Spm4oBOvwF/) tutorial, provided by Adobe Experience League.

## Reports in [!DNL Target] {#section_C0D1F17F88374B6690BF904D7B83B42E}

When [!DNL Analytics] is used as the reporting source, reports in [!DNL Target] show the data gathered from [!DNL Analytics]. The report differs somewhat from other [!DNL Target] reports:

* The **[!UICONTROL Audiences]** list shows the audiences that are available to the [!DNL Analytics] report suite.
* The **[!UICONTROL Metric]** list shows every metric that is available through [!DNL Analytics], including any custom or calculated metrics that are built in [!DNL Analytics].
* Any number that increases is shown as a positive in the report, even when an increase is undesired. For example, even though a lower bounce rate is the aim, a higher bounce rate is shown as the winner with the highest lift. Be aware of these and similar metrics, and of whether an increase or a decrease is preferable, when making decisions based on the reports.

A metric or an audience can be applied to the report in [!DNL Target] after the activity has started, or even after the test has completed. It is not necessary to know beforehand exactly what to measure. The full [!DNL Analytics] report can be viewed directly from the activity report page.

## Activity creation {#section_311586E3FF5541E7A91D1A3CE5F9ACE3}

During activity creation, a goal must be specified for the activity on the **[!UICONTROL Settings]** page. This goal becomes the default metric for the report and is always listed as the first option in the metrics selector. Segments for reporting cannot be selected as in a regular [!DNL Target] activity, because a test with [!DNL Analytics] uses [!DNL Adobe Analytics] segments instead of [!DNL Target] audiences. For the complete procedure, see [Create an activity that uses Analytics as the reporting source](/help/main/c-integrating-target-with-mac/a4t/campaign-creation.md).

## Offline confidence calculations {#section_B34BD016C8274C97AC9564F426B9607E}

The confidence and confidence intervals for A4T can be calculated offline with the [!DNL Target] [Complete Confidence Calculator](/help/main/assets/complete_confidence_calculator.xlsx) Excel file. The calculation requires a data export from [!DNL Analytics].

### How the confidence is calculated {#offline-concept}

For A4T, a [Welch's t-test](https://en.wikipedia.org/wiki/Welch%27s_t-test){target=_blank} calculation is used for continuous variables (rather than binary metrics). In [!DNL Analytics], a visitor is always tracked, and every action taken is counted. Therefore, if a visitor purchases multiple times or reaches a success metric multiple times, the additional hits are counted. This makes the metric a continuous variable.

To perform the Welch's t-test calculation, the "sum of squares" is required to calculate the variance, which is used in the denominator of the t-statistic. [Statistical calculations in A/Bn tests](/help/main/c-reports/statistical-methodology/statistical-calculations.md) explains the details of the mathematical formulas used. The sum of squares can be retrieved from [!DNL Analytics]. To get the sum of squares data, a visitor-level export is needed for the metric that is being optimized, for a sample time period.

For example, when optimizing to page views per visitor, export a sample of the total number of page views on a per visitor basis for a specified time frame, perhaps a couple of days (a few thousand data points is all that is needed). Then square each value and sum the totals (the order of operations is critical here). This "sum of squares" value is then used in the Complete Confidence Calculator. Use the "revenue" section of that spreadsheet for these values.

### Export visitor-level data {#export-visitor-data}

The following steps use the [!DNL Analytics] data export feature to request the visitor-level data.

1. Log in to [!DNL Adobe Analytics].

1. Click **[!UICONTROL Tools]** > **[!UICONTROL Data Warehouse]**.

1. On the **[!UICONTROL Data Warehouse Request]** tab, fill in the fields. For more information about each field, see "Data Warehouse Descriptions" in [Data Warehouse](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/data-warehouse.html).

   +++ Data Warehouse request fields

   | Field | Instructions |
   |---|---|
   | **[!UICONTROL Request Name]** | Specify a name for the request. |
   | **[!UICONTROL Reporting Date]** | Specify a time period and granularity. |
   | **[!UICONTROL Available Segments]** | Apply a segment, as needed. |
   | **[!UICONTROL Breakdowns]** | Select the desired dimensions. Standard is out-of-the-box (OOTB), while Custom includes eVars and props. |
   | **[!UICONTROL Metrics]** | Select the desired metrics. Standard is OOTB, while Custom includes custom events. |
   | **[!UICONTROL Report Preview]** | Review the settings before scheduling the report. |
   | **[!UICONTROL Schedule Delivery]** | Enter an email address to deliver the file to, name the file, then select **[!UICONTROL Send Immediately]**. |

   **[!UICONTROL Reporting Date]**: As a best practice, choose no more than an hour or one day of data for the first request. Data Warehouse files take longer to process the longer the time period that is requested, so it is always a best practice to request a small time period of data first to make sure that the file returns the expected result. Then, go to the Request Manager, duplicate the request, and ask for more data the second time. Also, if the granularity is toggled to anything other than "None", the file size increases drastically.

   ![Data Warehouse](/help/main/c-reports/assets/datawarehouse.png)

   **[!UICONTROL Breakdowns]**: It is recommended to use "Visitor ID" if visitor ID level information is needed, rather than "Experience Cloud Visitor ID".

   * Visitor ID is the final ID used by [!DNL Analytics]. It is either AID (if the customer is legacy) or MID (if the customer is new or cleared the cookies since the MC visitor ID service was launched).
   * Experience Cloud Visitor ID is set only for customers who are new or who cleared the cookies since the MC visitor ID service was launched.

   **[!UICONTROL Report Preview]**:

   ![Data Warehouse 2](/help/main/c-reports/assets/datawarehouse2.png)

   **[!UICONTROL Schedule Delivery]**: The file can be delivered via FTP under **[!UICONTROL Advanced Delivery Options]**.

   ![Schedule Delivery](/help/main/c-reports/assets/datawarehouse3.png)

   +++

1. Click **[!UICONTROL Request this Report]**.

   File delivery can take up to 72 hours, depending on the amount of data requested. The progress of the request can be checked at any time by clicking **[!UICONTROL Tools]** > **[!UICONTROL Data Warehouse]** > **[!UICONTROL Request Manager]**. To re-request data that was requested in the past, duplicate the old request from the **[!UICONTROL Request Manager]**.

For more information about [!DNL Data Warehouse], see the following links in the [!DNL Analytics] Help documentation:

* [Create a Data Warehouse request](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/t-dw-create-request.html)
* [Data Warehouse best practices](https://experienceleague.adobe.com/docs/analytics/export/data-warehouse/data-warehouse-bp.html)

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-reporting.md}}
