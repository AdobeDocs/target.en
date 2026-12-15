---
keywords: multivariate test;mvt;experience performance report
description: Learn how to use the Experience Performance report for Adobe [!DNL Target] Experience Targeting activities that show how each experience in the activity performs.
title: How Do I Use the Experience Performance Report for Multivariate Tests?
feature: Reports
role: User
level: Intermediate
exl-id: 83ca691c-4392-42f5-9251-f374bf28cc4b
TQID: 'https://experienceleague.adobe.com/H9FsCRlv9l2tdooTn2KWjTRP84XR6lthSJZd59KtBbg'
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
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
---
# [!UICONTROL Experience Performance] report (MVT) {#experience-performance-report}

>[!BEGINSHADEBOX]

**On this page:** Learn how to read the **[!UICONTROL Experience Performance]** report of a multivariate test, including its graph, its table, and the experience filters.

>[!ENDSHADEBOX]

The **[!UICONTROL Experience Performance]** report shows how each experience in a multivariate test (MVT) activity performs. It includes information about the number of entrants, the conversion rate, the lift, and the confidence.

To display the report, click the **[!UICONTROL Experience Performance]** ( ![Experience Performance icon](/help/main/assets/icons/Experience.svg) ) icon on the **[!UICONTROL Reports]** tab of the activity. For the other views and reports, see [Display a report](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B).

## Report elements

The following table describes the elements of the report, from top to bottom:

| Element | Details |
|--- |--- |
|Top of the report|Shows the metric, the start and end dates, and the audience used in the report. You can change any of these factors.<br>The audience and metric pickers are available only if [!DNL Analytics] is used as the reporting source.|
|Line graph|Provides a visual comparison of each experience at specific time intervals. This graph helps you see how well each experience performs, and how the time of day affects performance.|
|Table|Shows how many entrants saw each experience, as well as other information relevant to your success metric.|
|Experiences|Select one or more experiences to compare them. Click an experience and select **[!UICONTROL Preview]** to open the experience in a browser tab.|

## Best five, worst five, or all experiences

You can display the best five, the worst five, or all experiences in the graph. The best and worst five are determined by lift, and include a sixth experience that shows the control for comparison.

View the best and worst five to determine the success of your experiences. Viewing all experiences makes it difficult to extract the desired information, and not all experiences can display in the graph. Use View All if you want to look at a specific experience that is not in the best or worst five.

>[!NOTE]
>
>Multivariate test reports do not show any excluded experiences when either the Best Five or the Worst Five filter is selected.

## Training video: Create an MVT Test ![Tutorial badge](/help/main/assets/tutorial.png)

This video demonstrates how to create a multivariate test using the [!DNL Target] three-step guided workflow. The **[!UICONTROL Experience Performance]** report is described beginning at 8:20.

>[!VIDEO](https://video.tv.adobe.com/v/17395)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-multivariate-test-reports-experience-performance-report.md}}
