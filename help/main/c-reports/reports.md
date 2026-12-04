---
keywords: reports;block ip address;block visitor from ip address;download reports;csv;reporting
description: Optimize your activities by mastering [!DNL Adobe Target]'s reporting features to enhance decision-making and boost ROI.
title: How Do I View Reports?
feature: Reports
role: User, Admin
level: Beginner
exl-id: c5710eb3-0c72-47f8-870d-df50453ecf08
TQID: 'https://experienceleague.adobe.com/aRp-t-Z-Hfu5O01RqfxnKyHHL2suM2ahkteDQJShGQI'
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
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
---
# Get started with reports {#get-started-reports}

>[!BEGINSHADEBOX]

**On this page:** Learn how to display a report, switch between its views, and find the information specific to each activity type.

>[!ENDSHADEBOX]

Reports provide information about the progress and results of your [!DNL Adobe Target] activities, which helps you make decisions based on data. Report data can help you decide when to end an activity, show you which experience or offer is the winner, and provide the insights you need to determine the next actions.

## Display a report {#section_C4591A32F6D04C95A1AD5A377C27C28B}

Displaying the report of an activity lets you follow its progress and compare the results of its experiences or offers. You can then configure the report, download its data, or switch between its views.

1. Access the **[!UICONTROL Activities]** menu then click the desired activity from the list to display its **[!UICONTROL Overview]** page.

1. Click the **[!UICONTROL Reports]** menu in the left rail.

   ![A/B report](/help/main/c-reports/assets/personalize_report.png)

   Each report includes a legend to help you understand the report. The legend displays the following information:

   * The activity status, including the date range when the activity ran.
   * The [projected winning experience](/help/main/c-activities/automated-traffic-allocation/determine-winner.md) (if available).

   >[!NOTE]
   >
   >Experience results appear after at least one entrant has seen the experience.

1. [Configure the report](/help/main/c-reports/c-report-settings/report-settings.md#section_D99CE462107D45CABE0960F820E1E972) by clicking the **[!UICONTROL Report Settings]** ( ![Report Settings icon](/help/main/assets/icons/Setting.svg) ) icon.

1. Click the **[!UICONTROL Download Reports]** ( ![Download Reports icon](/help/main/assets/icons/Download.svg) ) icon to [download the report in CSV format](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md) for analysis in Excel and other tools.

   The following options are available:

   * **[!UICONTROL Export Report to CSV]**
   * **[!UICONTROL Export Order Details to CSV]**

1. Click the **[!UICONTROL Table View]** ( ![Table View icon](/help/main/assets/icons/Table.svg) ) and **[!UICONTROL Graph View]** ( ![Graph View icon](/help/main/assets/icons/GraphTrend.svg) ) icons to switch between reporting formats.

   Depending on the type of report you selected, other views and reports might be available:

   |Report Type|View|
   | --- | --- |
   |[**[!UICONTROL Auto-Target]**](/help/main/c-activities/auto-target/auto-target-to-optimize.md)|Click the **[!UICONTROL Automated Segments]** ( ![Automated Segments report](/help/main/assets/icons/AutomatedSegment.svg) ) or **[!UICONTROL Important Attributes]** ( ![Important Attributes icon](/help/main/assets/icons/ViewList.svg) ) icon to display the [**[!UICONTROL Automated Segments]** report](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md) or the [**[!UICONTROL Important Attributes]** report](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md).|
   |[**[!UICONTROL Automated Personalization]**](/help/main/c-activities/t-automated-personalization/automated-personalization.md) (AP)|In addition to the [**[!UICONTROL Automated Personalization Summary]** reports](/help/main/c-reports/personalization-reports/reports-ap.md), click the **[!UICONTROL Automated Segments]** ( ![Automated Segments report](/help/main/assets/icons/AutomatedSegment.svg) ) or **[!UICONTROL Important Attributes]** ( ![Important Attributes icon](/help/main/assets/icons/ViewList.svg) ) icon to display the [**[!UICONTROL Automated Segments]** report](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md) or the [**[!UICONTROL Important Attributes]** report](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md).|
   |[**[!UICONTROL Multivariate Test]**](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) (MVT)|In addition to the [**[!UICONTROL Experience Performance]** report](/help/main/c-reports/multivariate-test-reports/experience-performance-report.md), click the [**[!UICONTROL Location Contribution]**](/help/main/c-reports/multivariate-test-reports/location-contribution-report.md) ( ![Location Contribution icon](/help/main/assets/icons/LocationContribution.svg) ) icon to switch the report to show the contribution by location.|

   For more information about the two **[!UICONTROL Personalization Insights]** reports, see [Personalization Insights Reports](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md).

## Additional reporting information for specific activity types {#section_DFE037B9E1C345D3B3BDFCB3AC0359CA}

In addition to the general reporting information in this topic and its subtopics, additional information specific to individual activity types is available elsewhere in this guide:

| Activity Type | Details |
|--- |--- |
|[**[!UICONTROL A/B Test]**](/help/main/c-activities/t-test-ab/test-ab.md)|To understand lift and confidence and the statistical approaches used in [!DNL Target], see [Plan an A/B Test](/help/main/c-activities/t-test-ab/sample-size-determination.md).|
|[Interpret **[!UICONTROL Auto-Allocate]** reports](/help/main/c-activities/automated-traffic-allocation/determine-winner.md)|Interpret the results of an **[!UICONTROL Auto-Allocate]** A/B activity by examining important indicators, including lift and confidence, in the [!DNL Target] UI.|
|[**[!UICONTROL Auto-Target]**](/help/main/c-activities/auto-target/auto-target-to-optimize.md) (AT)|Information about the **[!UICONTROL Summary]** report for AT activities. For more information, see [**[!UICONTROL Auto-Target Summary]** Report](/help/main/c-reports/personalization-reports/auto-target-summary-report.md).|
|[**[!UICONTROL Automated Personalization]**](/help/main/c-activities/t-automated-personalization/automated-personalization.md) (AP)|Information about the two **[!UICONTROL Automated Personalization Summary]** reports for AP activities: the **[!UICONTROL Activity Level]** report and the **[!UICONTROL Offer Level]** report. For more information, see [Automated Personalization Summary Reports](/help/main/c-reports/personalization-reports/reports-ap.md).|
|[Personalization Insights reports](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md) (AT and AP)|Information about the two **[!UICONTROL Personalization Insights]** reports for AT and AP activities: the **[!UICONTROL Automated Segments]** report and the **[!UICONTROL Important Attributes]** report.|
|[**[!UICONTROL Multivariate Test]**](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) (MVT)|Information about the two reports for MVT activities: the **[!UICONTROL Experience Performance]** report and the **[!UICONTROL Location Contribution]** report. For more information, see [Experience Performance Report](/help/main/c-reports/multivariate-test-reports/experience-performance-report.md) (MVT) and [Location Contribution Report](/help/main/c-reports/multivariate-test-reports/location-contribution-report.md) (MVT).|
|[[!DNL Adobe Analytics] as the Reporting Source for Adobe Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T)|Information about using [!DNL Adobe Analytics] as the reporting source for [!DNL Target] (A4T). A4T gives you access to [!DNL Analytics] reports for your [!DNL Target] activities. For more information, see [Analytics for Target (A4T) Reporting](/help/main/c-reports/analytics-for-target-a4t-reporting.md).|
|[[!DNL Target] reporting in [!DNL Adobe Customer Journey Analytics]](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md)|Information about the integration between [Adobe Customer Journey Analytics](https://experienceleague.adobe.com/en/docs/customer-journey-analytics){target=_blank} and [!DNL Target] that provides powerful analysis and timesaving tools for your optimization program.|

## Block reporting data from specified IP addresses

You can block visitors from specified IP addresses from being counted in reports. This option is helpful, for example, to block the reporting data of your internal visitors.

[Contact Client Care](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C) to set up IP filters. This filtering does not apply when you use [Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md#get-started-a4t) (A4T) as your reporting source.

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-reports.md}}
