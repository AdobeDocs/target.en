---
keywords: Target;reports;report settings;multiple metrics;metrics;shown metrics;hidden metrics
description: Learn how to select multiple metrics to view in a report using Adobe Target.
title: How Do I View Multiple Metrics in a Report?
feature: Reports
role: User
level: Beginner
exl-id: 8d8aedd8-4583-4131-8ae0-df14e071940a
TQID: 'https://experienceleague.adobe.com/mXLlrS1wwfISfxWxq2c-sMDJP1vqxQjbqM-DsLJK9bY'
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
# View multiple metrics in a report {#view-multiple-metrics}

>[!BEGINSHADEBOX]

**On this page:** Learn how to select multiple metrics to display in a report and how to view them in the table and graph views.

>[!ENDSHADEBOX]

You can select multiple metrics to view in an [!DNL Adobe Target] report. The selected metrics are displayed in both the **[!UICONTROL Table View]** and the **[!UICONTROL Graph View]** of the report.

## Considerations

Be aware of the following information as you work with multiple metrics in reports:

* The ability to view multiple metrics is available for [A/B Test](/help/main/c-activities/t-test-ab/test-ab.md), [Auto-Allocate](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md), [Auto-Target](/help/main/c-activities/auto-target/auto-target-to-optimize.md), and [Experience Targeting](/help/main/c-activities/t-experience-target/experience-target.md) (XT) activities only.
* You cannot add more than 20 metrics to a report for an activity that uses [Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T). For activities that do *not* use A4T, you can add to reports as many metrics as you have in your activity.
* You cannot use the [Download option](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md) to download reports to CSV if you have selected multiple metrics. You must select a single metric to enable the **[!UICONTROL Download]** option.
* You cannot view multiple metrics for activities created before the July 2015 [!DNL Target] release (July 30, 2015).

## Select the metrics {#select-multiple-metrics}

The metrics to display are selected from the **[!UICONTROL Report Metric]** drop-down list of the report.

1. To display a report, click **[!UICONTROL Activities]**, click the desired activity from the list, then click the **[!UICONTROL Reports]** tab.
1. Click the **[!UICONTROL Report Metric]** drop-down list to display the **[!UICONTROL Shown Metrics]** and **[!UICONTROL Hidden Metrics]** lists.

   You can use the **[!UICONTROL Search]** box to quickly find the available metrics to add to the **[!UICONTROL Shown Metrics]** list. You can select multiple metrics in both the **[!UICONTROL Table View]** and the **[!UICONTROL Graph View]** of the report.

   ![Report Metric drop-down list with the Shown Metrics and Hidden Metrics lists](/help/main/c-reports/c-report-settings/assets/multiple_metrics.png)

1. Move the desired metrics from the **[!UICONTROL Hidden Metrics]** list to the **[!UICONTROL Shown Metrics]**.

1. (Optional) Drag and drop the metrics in the **[!UICONTROL Shown Metrics]** list into the desired order. The selected order is reflected in the **[!UICONTROL Table View]** and the **[!UICONTROL Graph View]**. To remove a metric from the **[!UICONTROL Shown Metrics]** list, hover your mouse pointer over the metric, then click the **X** icon.

1. Click **[!UICONTROL Save]** when finished.

## View the metrics {#view-the-metrics}

After you save the selection, the report displays the selected metrics. The way you work with them depends on the view.

### Table View

While viewing the report in the **[!UICONTROL Table View]**, hover your mouse pointer over the column header of any metric to display a blue arrow. Click the arrow to expand the table to display the **[!UICONTROL Lift]** and **[!UICONTROL Confidence]** of that metric. You can expand only one metric (column) at a time. 

### Graph View

While viewing the report in the **[!UICONTROL Graph View]**, you can select the individual metrics to display from the drop-down list.

![Graph View with the metrics drop-down list](/help/main/c-reports/c-report-settings/assets/multiple_metrics_graph.png)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-view-multiple-metrics.md}}
