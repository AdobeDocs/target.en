---
keywords: reports;auto-target;auto target;AT;report
description: Learn how to interpret the Auto-Target Summary report in Adobe Target. You can switch to the Automated Segments and Important Attributes reports from this report.
title: How Do I Use the Auto-Target Summary Report?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="See what's included in Target Premium."
feature: Reports
role: User
level: Intermediate
exl-id: 098fcc0e-8e17-4898-ab2f-ec74472562ff
TQID: 'https://experienceleague.adobe.com/de9ST0undYRSL-BMmwEhvbU7PsfHgYieNAWY-qsQ-Z8'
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
# [!UICONTROL Auto-Target Summary report] {#auto-target-summary-report}

>[!BEGINSHADEBOX]

**On this page:** Learn how to display and interpret the **[!UICONTROL Auto-Target Summary]** report, which compares the performance of personalized and randomly served experiences.

>[!ENDSHADEBOX]

The **[!UICONTROL Auto-Target Summary]** report shows how the personalization algorithm of an **[!UICONTROL Auto-Target]** activity performs compared with randomly served experiences. It helps you evaluate the results of the activity in [!DNL Adobe Target].

>[!NOTE]
>
>**[!UICONTROL Auto-Target]** is available as part of the [!DNL Target Premium] solution. It is not included with [!DNL Target Standard] without a [Target Premium license](/help/main/c-intro/intro.md#premium).

## Display the report

The report is available from the **[!UICONTROL Reports]** tab of the activity.

1. From the **[!UICONTROL Activities]** page, click the desired **[!UICONTROL Auto-Target]** activity. To filter a long list of activities, see [Display a report](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B).
1. Click the **[!UICONTROL Reports]** tab, then click the icon of the view that you want to display:

   | Icon | Report |
   |--- |--- |
   |**[!UICONTROL Table View]** ( ![Table View icon](/help/main/assets/icons/Table.svg) )|The report as a table. See [Table View](#table-view).|
   |**[!UICONTROL Graph View]** ( ![Graph View icon](/help/main/assets/icons/GraphTrend.svg) )|The report as a graph. See [Graph View](#graph-view).|
   |**[!UICONTROL Automated Segments]** ( ![Automated Segments report](/help/main/assets/icons/AutomatedSegment.svg) )|The [**[!UICONTROL Automated Segments]** report](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md).|
   |**[!UICONTROL Important Attributes]** ( ![Important Attributes icon](/help/main/assets/icons/ViewList.svg) )|The [**[!UICONTROL Important Attributes]** report](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md).|

## Table View {#table-view}

The following sections provide tips and considerations to interpret the **[!UICONTROL Table View]** of an **[!UICONTROL Auto-Target]** report.

### Rows and columns of the table

The rows of the table help you understand the performance of the activity:

* The top two rows show the results of an A/B test between the visitors who were assigned to the control (that is, randomly served experiences) and the visitors who were assigned to the personalization algorithm. This information measures how the personalization algorithm performed compared with the randomly served control.
* The remaining rows show experience-level results. For each experience, they compare the average response of the visitors who were shown that experience as a randomly served control with the average response of the visitors who were shown the experience by the personalization algorithm.

The columns of the table show the number of visits, the conversion rate, the average lift and confidence level, and the confidence. For more information, see [Statistical calculations in A/B tests](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

### Model icons

A green check icon next to an experience indicates that a personalized machine-learning model has been generated for that experience. A clock icon indicates that not enough traffic has been served to build the model.

The model is built per experience, so some experiences can display a green check and others a clock icon. In this case, additional traffic is sent to the experiences with unbuilt models, to speed up the building of models for all experiences. At least two experiences must have built models (green check) for personalization to begin.

### Interpret the lift

* Comparing the conversion rate of experience A with that of experience B is not the right comparison in **[!UICONTROL Auto-Target]**. The question is whether experience A performs better when it is served in an intelligent way than when it is served in a random way (in other words, versus the control). Be cautious when you interpret the lift of individual experiences, because the personalization algorithm attempts to optimize the success metric over the entire activity, not over each individual experience.
* Experiences with the highest lift can be understood as having the highest differentiation within the population. That is, the algorithm has found a segment that prefers that particular experience the most.

## Graph View {#graph-view}

Use the two drop-down lists of the graph to choose the desired metrics, the counting methodology, and more. For more information, see [Get started with report settings](/help/main/c-reports/c-report-settings/report-settings.md).

## Personalization Insights reports

The **[!UICONTROL Automated Segments]** and **[!UICONTROL Important Attributes]** icons open the two **[!UICONTROL Personalization Insights]** reports. The **[!UICONTROL Automated Segments]** report shows how automated segments defined by the [!DNL Target] personalization models responded to the offers and experiences in the activity. The **[!UICONTROL Important Attributes]** report shows the top attributes that influenced the model and their relative importance. For more information, see [Personalization Insights reports](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md).

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-personalization-reports-auto-target-summary-report.md}}
