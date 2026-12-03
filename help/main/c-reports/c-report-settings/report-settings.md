---
keywords: Target;reports;report settings;preset;target preset;metric;audience;date range;settings;download;table view;graph view;average lift;lift;lift bound;confidence interval;confidence;location contribution;running average;counting methodology
description: Learn how to configure report settings in Adobe Target, including metrics, audiences, date ranges, and more.
title: How Do I Configure Report Settings?
feature: Reports
role: User
level: Beginner, Intermediate
exl-id: 337579d1-c678-43b6-9e80-b5abe159c2d3
TQID: 'https://experienceleague.adobe.com/Nz7EFST7BeVE2FqfFkbWnp-hRJug7HPlOodak73H-Uo'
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
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
---
# Get started with report settings {#report-settings}

>[!BEGINSHADEBOX]

**On this page:** Learn how to save report presets, choose the metric, audience and date range of a report, and use the settings, the table view and the graph view options.

>[!ENDSHADEBOX]

Report settings determine the elements that appear in a report in [!DNL Adobe Target], such as the metric, the audience, the date range, the counting methodology and the view. Report settings can be saved as presets for later use.

To display a report:

1. Click **[!UICONTROL Activities]**, then click the desired activity from the list.

1. Click the **[!UICONTROL Reports]** tab.

   ![Report UI](/help/main/c-reports/c-report-settings/assets/report-ui-refresh.png)

## Target Preset {#section_51F67341465045BEB4F1A2FB638A8EB1}

After you configure the report of an individual activity as desired (metrics, date ranges, audiences, advanced settings, and so forth), you can save up to ten different presets of it. All [!DNL Target] users can display, edit, and delete the presets, regardless of who created them.

You can also save the configuration as your default (favorite) preset. This is the view that displays whenever you view the report of that activity.

### Create and manage presets

1. Configure the report of the activity as desired.

   The available settings are described in the following sections.

1. Next to **[!UICONTROL Target Preset]**, click the **[!UICONTROL More Options]** ( ![More Options icon](/help/main/assets/icons/MoreSmallListVert.svg) ) icon > **[!UICONTROL Save as New]**.

   The **[!UICONTROL Create Preset]** dialog box displays.

   ![New Preset dialog box](/help/main/c-reports/c-report-settings/assets/report_preset_dialog-new.png)

1. Add a **[!UICONTROL Preset name]** and review the information in the **[!UICONTROL Filters]** section to ensure that the report is configured as desired.

1. (Conditional) To make this preset your default report view, slide the **[!UICONTROL Set as default preset]** toggle to the On position.

1. Click **[!UICONTROL Create]**.

1. To work with an existing preset, do one of the following:

   * **Select a preset:** Select the desired preset from the **[!UICONTROL Target Preset]** drop-down list.
   * **Edit a preset:** Select the preset, then edit the configuration of the report as desired. After you edit the configuration and click **[!UICONTROL Save]**, an asterisk ( &#42; ) displays after the preset name to indicate that the preset has changed. To create a new preset from the changes, click the **[!UICONTROL More Options]** ( ![More Options icon](/help/main/assets/icons/MoreSmallListVert.svg) ) icon > **[!UICONTROL Update]**.
   
      ![New Preset dialog box](/help/main/c-reports/c-report-settings/assets/report_preset.png)

   * **Delete a preset:** Select the preset, click the **[!UICONTROL More Options]** ( ![More Options icon](/help/main/assets/icons/MoreSmallListVert.svg) ) icon > **[!UICONTROL Delete]**, then click **[!UICONTROL Delete]** again to confirm. Deleted presets cannot be recovered.

### Preset error handling

Alerts and messages inside reports indicate when a preset becomes invalid. The alert or message instructs you to choose another audience, metric, host group, or experience to make a valid preset.

A preset can become invalid in the following situations:

* A reporting audience was removed from the activity but is referenced in the preset definition.
* One or more metrics were deleted but are referenced in the preset definition. For example, you might delete one or more metrics from the activity and then add new metrics.
* One or more host groups (environments) do not exist but are referenced in the preset definition.
* One or more experiences were deleted after the preset was created but are referenced in the preset definition.
* The referenced entities still exist but were updated in a way that changes the meaning of the preset definition. For example, suppose you create a preset named "Revenue on Chrome" and later update the activity to measure the **[!UICONTROL Conversion]** metric instead of **[!UICONTROL Revenue]**. This update invalidates the preset definition semantically.

## Report toolbar {#report-toolbar}

The toolbar of the report lets you choose what the report displays and how it is saved, refreshed, or downloaded.

![Report toolbar](/help/main/c-reports/c-report-settings/assets/report-toolbar.png)

| # | Field | Details |
|--- |--- |--- |
|1|**[!UICONTROL Presets]**|Select a saved preset from the drop-down list. See [Create and manage presets](#create-and-manage-presets).|
|2|**[!UICONTROL More Options]** ( ![More Options icon](/help/main/assets/icons/MoreSmallListVert.svg) )|Access the **[!UICONTROL Save as New]** and **[!UICONTROL Delete]** options.|
|3|**[!UICONTROL Report Metric]**|Select a different [success metric](/help/main/c-activities/r-success-metrics/success-metrics.md#overview) or multiple metrics to display in the graph and chart. By default, the primary metric is the one determined in the success metrics setup when you create the activity. If you change the setup and save the activity again, the primary metric for reporting is updated. For more information about selecting multiple metrics, see [View Multiple Metrics in a Report](/help/main/c-reports/c-report-settings/view-multiple-metrics.md#view-multiple-metrics).|
|4|**[!UICONTROL Audience]**|Change the audience displayed in the report. For more information, see [Audiences](/help/main/c-target/target.md#concept_A782F8481A5041EBA75103CB26376522).|
|5|**[!UICONTROL Preset Date Range]**|Choose a preset date range. See [Date range](#date-range).|
|6|**[!UICONTROL Start Date]**|Displays the start date of the current date range of the report.|
|7|**[!UICONTROL End Date]**|Displays the end date of the current date range of the report. Click the **[!UICONTROL Calendar]** ( ![Calendar icon](/help/main/assets/icons/Calendar.svg) ) icon to select new **[!UICONTROL Start]** and **[!UICONTROL End]** dates.|
|8|**[!UICONTROL Report Settings]** ( ![Report Settings icon](/help/main/assets/icons/Setting.svg) )|Configure the counting methodology, the control, the environment, and more. See [Report settings](#section_D99CE462107D45CABE0960F820E1E972).|
|9|**[!UICONTROL Download]** ( ![Download icon](/help/main/assets/icons/Download.svg) )|Download the report data in [!DNL .csv] format for quick import into Excel, Access, or other data analysis programs. For more information, see [Downloading Data in a CSV File](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md).|
|10|**[!UICONTROL Refresh]** ( ![Refresh icon](/help/main/assets/icons/Refresh.svg) )|Refresh the table and graph view of the report without refreshing the entire page, its configuration, or its date range.|

### Date range {#section_A410A768403C4E01891F95CB357E63ED}

You can select the **[!UICONTROL Last 7 Days]**, **[!UICONTROL Last 15 Days]**, or **[!UICONTROL Last 30 Days]** range, or the **[!UICONTROL Start of Activity]** and **[!UICONTROL Start of activity - End of Activity]** ranges. These ranges are rolling ranges: if the start date of the activity is less than the number of days chosen, the calendar displays the range from the start date. The range then rolls forward once the start date becomes older than the number of days chosen as the activity duration increases.

Reports have the following date restrictions:

| Report | Restriction |
|--- |--- |
|All reports|The start date must be within the last two years.|
|Offer group reports|Limited to 99 days from the present day.|
|Hourly reports|Limited to 15 days.|

### Report settings {#section_D99CE462107D45CABE0960F820E1E972}

The available options vary depending on the selected activity type. To configure the report settings:

1. Click the **[!UICONTROL Report Settings]** ( ![Report Settings icon](/help/main/assets/icons/Setting.svg) ) icon (**8** in the illustration).

1. Make the desired changes, as described in the following options:

   +++ Counting Methodology

   Select the desired methodology: **[!UICONTROL Visitors]**, **[!UICONTROL Visits]**, or **[!UICONTROL Activity Impressions]**.

   The counting methodology can also be chosen for the graph of the report, when you view a report in graph mode. To do so, click the **[!UICONTROL My Primary Goal]** drop-down list, then select the counting methodology. The methodology is the same as the one selected in the **[!UICONTROL Report Settings]** dialog box. The counting methodology for graphs is not supported for **[!UICONTROL Automated Personalization]** (AP) activities.

   Consider the following caveats:

   * For [**[!UICONTROL Auto-Target]** activities](/help/main/c-activities/auto-target/auto-target-to-optimize.md), there is no option for selecting **[!UICONTROL Visitors]** as the counting methodology. **[!UICONTROL Auto-Target]** is the only activity type that you cannot plot by visitors.
   * For activities that use [Analytics as the reporting source (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md), you cannot plot visitors, visits, or impressions cumulatively.

   +++

   +++ Control

   Select the control experience to use when calculating and comparing lift.

   +++

   +++ Environment

   Select the environment (host group) to use for the report. For more information, see [Hosts](/help/main/administrating-target/hosts.md#concept_516BB01EBFBD4449AB03940D31AEB66E).

   If your organization uses [Adobe Experience Platform](https://experienceleague.adobe.com/docs/experience-platform/landing/home.html){target=_blank} (AEP) to send metrics data to [!DNL Target], the environment in the AEP datastream must match the environment in your [!DNL Target] report settings.

   +++

   +++ Exclude Extreme Values

   The **[!UICONTROL Exclude Extreme Values]** toggle applies only to activities with **[!UICONTROL Revenue]** and **[!UICONTROL Engagement]** metric types. For more information, see [Excluding Extreme Orders](/help/main/c-reports/c-report-settings/excluding-extreme-orders.md#task_2AE7743FFCDD466DAEEB720BE5F33DAA).

   +++

   +++ Reset Report Data

   Click **[!UICONTROL Reset Report Data]** to remove old reporting data. Current visitors remain in the activity. This option is available only to users with **[!UICONTROL Approver]** permissions.

   >[!IMPORTANT]
   >
   >This is a permanent action and cannot be undone.

   +++

   +++ Dimension

   Select the dimension: Revenue per Visitor (RPV), Order Rate, Average Order Value (AOV), or Total Sales.

   +++

1. Click **[!UICONTROL Save]** when done.

## View options

Depending on the activity type, you can view the report in various formats. Select the desired icon:

| View | Details |
|--- |--- |
|**[!UICONTROL Table View]** ( ![Table View icon](/help/main/assets/icons/Table.svg) )|Displays the report as a table.|
|**[!UICONTROL Graph View]** ( ![Graph View icon](/help/main/assets/icons/GraphTrend.svg) )|Displays the report as a graph.|
|**[!UICONTROL Automated Segments]** ( ![Automated Segments icon](/help/main/assets/icons/AutomatedSegment.svg) )|Displays the [Automated Segments report](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md). Available only for **[!UICONTROL Automated Personalization]** (AP) and **[!UICONTROL Auto-Target]** (AT) activities.|
|**[!UICONTROL Important Attributes]** ( ![Important Attributes icon](/help/main/assets/icons/ViewList.svg) )|Displays the [Important Attributes report](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md). Available only for **[!UICONTROL Automated Personalization]** (AP) and **[!UICONTROL Auto-Target]** (AT) activities.|

## Table view options

### Average Lift, Lift Bounds, and Confidence Interval {#section_0D87615B1D3344B3858BA494EEBC16FB}

Reports include several data points and visualizations that show the lift bounds and the confidence level associated with your activity. These elements help you determine a winner more accurately. For more information, see [Statistical calculations in A/Bn tests](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

Consider the following:

* This feature is available only when you view reports in **[!UICONTROL Table View]**.
* This feature is not available for activities that use [Analytics as the reporting source (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md).

### Location Contribution {#section_5832F126AC114AE1ABFFF4D9B904393B}

Click the [**[!UICONTROL Location Contribution]**](/help/main/c-reports/multivariate-test-reports/location-contribution-report.md) ( ![Location Contribution icon](/help/main/assets/icons/LocationContribution.svg) ) icon to switch the report to show the contribution by location for Multivariate Test (MVT) activities.

## Graph view options

The following options are available only when you view the report in **[!UICONTROL Graph View]**.

### Experiences {#section_3A450DE1FA7E43F0AAB73165EC3D1C34}

Select or deselect experiences on the left side of the chart to display or hide the corresponding experiences in the chart.

### Running Average {#section_59066693158C4433B87D07402C2BC6CD}

The running average reflects the cumulative conversions (from the start of the reporting window to the date represented on the graph) divided by the cumulative visitors.

Select the desired graph view from the drop-down list. The name of this drop-down list varies depending on the selected view, and it is one of the following:

* **[!UICONTROL Running Average]**
* **[!UICONTROL Running Average Lift]**
* **[!UICONTROL Daily]**
* **[!UICONTROL Daily Lift]**

By default, the graph is plotted in **[!UICONTROL Daily]** mode. To change the mode, click the **[!UICONTROL Daily]** drop-down list, then select a cumulative option. The name of this drop-down list varies depending on the selected mode.

There are four modes for **[!UICONTROL Auto-Target]** activities: **[!UICONTROL Daily Control]**, **[!UICONTROL Daily Targeted]**, **[!UICONTROL Cumulative Control]**, and **[!UICONTROL Cumulative Targeted]**.

### Plotting order

The default order in which the graph is plotted depends on the activity type:

| Activity type | Order |
|--- |--- |
|**[!UICONTROL A/B Test]** (including **[!UICONTROL Auto-Allocate]** and **[!UICONTROL Automated Personalization]**)|Order of experience creation, in descending order.|
|**[!UICONTROL Experience Targeting]** (XT)|Order of experiences in the activity.|
|**[!UICONTROL Multivariate Test]** (MVT)|Alphabetical by experience name.|
|**[!UICONTROL Recommendations]**|Order of experience creation, in descending order.|

### Graphs with more than 16 experiences

If an activity has fewer than 16 experiences, each experience is plotted in a different color in the graph.

If an activity has more than 16 experiences, the colored lines for the first 16 experiences display in the graph (some lines overlap, so it appears that there are fewer than 16 lines). The lines for only 16 experiences can be shown at any given time. A colored dot next to each experience name in the **[!UICONTROL Experiences]** pane on the left side indicates that the plot line of the experience displays in the corresponding color.

The remaining experiences are greyed out in the **[!UICONTROL Experiences]** pane, and no corresponding plot lines display in the graph. If you scroll down in the **[!UICONTROL Experiences]** pane, the names of the 17th through 26th experiences are greyed out, as shown in the following illustration:

If you hover over a greyed experience, a new grey plot line corresponding to that experience temporarily displays in the graph.

To display the plot line of a greyed experience in color, deselect an experience that displays in color by clicking its name, then select the desired greyed experience by clicking its name. For example, suppose you want to display the plot line for Experience R and you do not want to see the line for Experience P. Click the name of Experience P to deselect it, then click the name of Experience R to select it, as shown below:

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-report-settings-report-settings.md}}
