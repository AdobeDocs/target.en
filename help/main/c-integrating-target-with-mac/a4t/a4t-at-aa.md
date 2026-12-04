---
keywords: a4t;A4T;Analytics as the reporting source for Target;analytics for target
description: Learn how to create [!UICONTROL Auto-Allocate] and [!UICONTROL Auto-Target] activities in [!DNL Target] that use [!DNL Analytics] as the reporting source (A4T).
title: A4T support for [!UICONTROL Auto-Allocate] and [!UICONTROL Auto-Target] activities
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: 3302f26d-c445-4779-8435-be142d5cea8c
TQID: 'https://experienceleague.adobe.com/VVbjMp7jYDyslZ8ubn8ntPufLK8nKGI9k3ZGh1DLWWs'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
---
# A4T support for [!UICONTROL Auto-Allocate] and [!UICONTROL Auto-Target] activities {#a4t-auto-allocate-auto-target}

>[!BEGINSHADEBOX]

**On this page:** Learn how to set up **[!UICONTROL Auto-Allocate]** and **[!UICONTROL Auto-Target]** activities that use [!DNL Analytics] as the reporting source (A4T), which goal metrics are supported, and which limitations apply.

>[!ENDSHADEBOX]

The [!DNL Adobe Target]-to-[!DNL Adobe Analytics] integration, known as [Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T), supports **[!UICONTROL Auto-Allocate]** and **[!UICONTROL Auto-Target]** activities. The A4T integration makes the following possible:

* The [Auto-Allocate](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) multi-armed bandit capability drives traffic to winning experiences.
* The [Auto-Target](/help/main/c-activities/auto-target/auto-target-to-optimize.md) ensemble machine-learning algorithm chooses the best experience for each visitor. **[!UICONTROL Auto-Target]** chooses the best experience based on the profile, behavior and context of each user, while using an [!DNL Adobe Analytics] goal metric and the reporting and analysis capabilities of [!DNL Adobe Analytics].

## Before you begin {#before-you-begin}

A4T must be [implemented for use with A/B Test and Experience Targeting activities](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md). When `analyticsLogging = client_side` is used, the `sessionId` value must also be passed to [!DNL Analytics]. For more information, see [Analytics for Target (A4T) reporting](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/integration/a4t-reporting.html){target=_blank}.

## Set up the activity {#set-up-activity}

The following steps create an **[!UICONTROL Auto-Allocate]** or **[!UICONTROL Auto-Target]** activity that uses [!DNL Analytics] as the reporting source.

1. While [creating an **[!UICONTROL A/B Test]** activity](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md), click the **[!UICONTROL Traffic Allocation]** control on the **[!UICONTROL Targeting]** page, then choose **[!UICONTROL Auto-Allocate to best experience]** or **[!UICONTROL Auto-Target for personalized experiences]** in the right pane.

   ![Traffic Allocation Method settings](/help/main/c-activities/assets/auto-target.png)

   For more information about the methods, see the [[!UICONTROL Auto-Allocate] overview](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) and the [Auto-Target overview](/help/main/c-activities/auto-target/auto-target-to-optimize.md). For step-by-step instructions, see [Create an Auto-Allocate activity](/help/main/c-activities/automated-traffic-allocation/create-auto-allocate-activity.md) and [Create an Auto-Target activity](/help/main/c-activities/auto-target/create-auto-target.md).

1. On the **[!UICONTROL Goals & Settings]** page, select **[!UICONTROL Adobe Analytics]** for the **[!UICONTROL Reporting Source]**, then select the company and the report suite that correspond to the optimization goal.

   ![Reporting Source section on Goals & Settings page](/help/main/c-integrating-target-with-mac/a4t/assets/a4t-select.png)

1. Specify the tracking server and sandbox.

1. Choose a **[!UICONTROL Primary Goal]** metric. For the metric types, see [Supported goal metrics](#supported).

   * To use [!DNL Adobe Target] to specify the optimization goal, choose **[!UICONTROL Conversion]**.
   * To use an [!DNL Analytics] metric as the optimization goal, choose **[!UICONTROL Use an Analytics metric]**, then select a metric from [!DNL Analytics]. An out-of-the-box [!DNL Analytics] conversion metric or an [!DNL Analytics] custom event can be used.

1. Save and activate the activity.

   **[!UICONTROL Auto-Allocate]** uses the selected metric to optimize the activity, driving visitors to the experience that maximizes the goal metric. **[!UICONTROL Auto-Target]** uses the selected metric to optimize the activity, driving visitors to a personalized best experience.

1. Use the **[!UICONTROL Reports]** tab to view the reporting of the activity by the chosen [!DNL Adobe Analytics] metrics. Click **[!UICONTROL View in Analytics]** to analyze the data further and segment the reporting data.

## Supported goal metrics {#supported}

**[!UICONTROL A4T]** for **[!UICONTROL Auto-Allocate]** and **[!UICONTROL Auto-Target]** allows any of the following metric types as the primary goal metric for optimization:

* [!DNL Adobe Target] conversion metrics
* [!DNL Adobe Analytics] conversion metrics
* [!DNL Adobe Analytics] custom events

>[!NOTE]
>
>After **[!UICONTROL Use an Analytics Metric]** is selected, select **[!UICONTROL Maximize Unique Visitor Conversion Rate]** to view the available [!DNL Adobe Analytics] conversion metrics, and **[!UICONTROL Maximize Metric Value per Visitor]** to explore [!DNL Adobe Analytics] custom events.

[!DNL Target] allows metrics based on binomial events or on continuous events when **[!UICONTROL A4T]** is used for **[!UICONTROL Auto-Allocate]** and **[!UICONTROL Auto-Target]** activities.

| Metric type | Description | Examples |
|---|---|---|
| Metrics based on binomial events | A binomial event either does or does not happen. These events are also referred to as Bernoulli, binary or discrete events. | A click, a conversion, an order |
| Metrics based on continuous events | These metrics are also referred to as non-binomial or non-Bernoulli metrics. | Revenue, number of products ordered, session duration, number of page views in session |

### Unsupported metrics {#unsupported-metrics}

>[!IMPORTANT]
>
>As of the [!DNL Adobe Target Standard/Premium] 22.15.1 release (March 8 and 9, 2023), [!DNL Target] continues to support existing activities with the metrics that are now unsupported (listed in the following tables). After September 9, 2023, these metrics are no longer supported in existing activities, and all activities that use unsupported metrics are discontinued, to force the migration of existing activities to the new behavior.

+++ Impact to [!UICONTROL Auto-Allocate] activities

|Metric name|No longer supported in:|
| --- | --- |
|**[!UICONTROL averagepagedepth]**|Conversion Rate, Maximize Metric Value|
|**[!UICONTROL averagetimespentonsite]**|Conversion Rate, Maximize Metric Value|
|**[!UICONTROL bouncerate]**|Conversion Rate, Maximize Metric Value|
|**[!UICONTROL bounces]**|Conversion Rate, Maximize Metric Value|
|**[!UICONTROL entries]**|Conversion Rate, Maximize Metric Value|
|**[!UICONTROL exits]**|Conversion Rate, Maximize Metric Value|
|**[!UICONTROL pageviews]**|Maximize Metric Value|
|**[!UICONTROL reloads]**|Maximize Metric Value|
|**[!UICONTROL visitors]**|Conversion Rate, Maximize Metric Value|
|**[!UICONTROL visits]**|Maximize Metric Value|

+++

+++ Impact to [!UICONTROL Auto-Target] activities

|Metric name|No longer supported in:|
| --- | --- |
|**[!UICONTROL cartremovals]**|Maximize Metric Value|
|**[!UICONTROL pageviews]**|Maximize Metric Value|
|**[!UICONTROL visitors]**|Conversion Rate, Maximize Metric Value|
|**[!UICONTROL visits]**|Maximize Metric Value|

+++

## Limitations and notes {#limitations}

Some limitations and notes apply to both **[!UICONTROL Auto-Allocate]** and **[!UICONTROL Auto-Target]** activities. Other limitations and notes apply to one activity type or the other.

### Auto-Allocate and Auto-Target {#both}

* When [!DNL Adobe Analytics] is the reporting source for **[!UICONTROL Auto-Allocate]** or **[!UICONTROL Auto-Target]**, reports should always be viewed in [!DNL Analytics].
* The reporting source cannot be changed from [!DNL Analytics] to [!DNL Target], or the reverse, after an activity has been activated.
* Calculated metrics are not supported as primary goal metrics, but the intended result can often be achieved by selecting a custom event as the primary goal metric instead. For example, to optimize for a metric such as "form completions per visitor", select a custom event that corresponds to "form completions" as the primary goal metric. [!DNL Target] automatically normalizes conversion metrics on a per-visit basis to account for uneven traffic distribution, so a calculated metric is not needed to perform normalization.

### Auto-Allocate {#aa}

+++ Training frequency

**[!UICONTROL Auto-Allocate]** models continue to train every hour, as usual.

+++

+++ Attribution models

[!DNL Target] uses the [!DNL Adobe Analytics] default attribution model for **[!UICONTROL Auto-Allocate]** activities that use A4T.

+++

+++ Confidence

The confidence formula that **[!UICONTROL Auto-Allocate]** activities use is different from the formula shown by default in the [!DNL Adobe Analytics] **[!UICONTROL A4T]** panel. [As described here](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md), **[!UICONTROL Auto-Allocate]** uses more conservative confidence intervals than regular **[!UICONTROL A/B Test]** activities. These conservative confidence levels compensate for repeated evaluations (peeks) at the data. As a result, the default report in [!DNL Adobe Analytics] shows narrower confidence intervals than the intervals that the **[!UICONTROL Auto-Allocate]** algorithm uses. The experience that the algorithms favor can still be determined from the experience that receives more unique visitors.

+++

+++ Winner status

Currently, the ["No Winner Yet" and "Winner" badges](/help/main/c-activities/automated-traffic-allocation/determine-winner.md) are not available in the **[!UICONTROL A4T]** panel in [!DNL Analysis Workspace]. These badges are also not available when the same report is viewed in [!DNL Target]. A winner "star" badge shown in a [!DNL Target] report for an **[!UICONTROL Auto-Allocate]** activity that uses A4T should be ignored. This badge reflects regular confidence calculations, not the calculations that **[!UICONTROL Auto-Allocate]** uses.

+++

### Auto-Target {#at}

+++ Training frequency and data delay

**[!UICONTROL Auto-Target]** models continue to train every 24 hours, as usual. However, conversion event data that comes from [!DNL Analytics] is delayed by an extra six to 24 hours. As a result, the distribution of traffic by [!DNL Target] trails the latest events recorded in [!DNL Analytics]. This delay has the largest effect in the first 48 hours after an activity is initially activated. After five days have elapsed, the performance of the activity more closely mirrors the [!DNL Analytics] conversion behavior.

Consider using **[!UICONTROL Auto-Allocate]** instead of **[!UICONTROL Auto-Target]** for short-duration activities in which most traffic occurs within the first five days of the activity.

+++

+++ Session length

When [!DNL Analytics] is the data source for an **[!UICONTROL Auto-Target]** activity, sessions end after six hours have elapsed. Conversions that occur after six hours are not counted.

For more information, see [Attribution models and lookback windows](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/attribution/models.html).

+++

## Tutorials {#tutorials}

[!DNL Adobe Analytics] **[!UICONTROL Analysis Workspace]** provides extensive analysis capabilities, but a few modifications to the default **[!UICONTROL Analytics for Target]** panel are required to interpret **[!UICONTROL Auto-Allocate]** and **[!UICONTROL Auto-Target]** activities correctly. The modifications are required because of the differences between experimentation activities (manual A/B and **[!UICONTROL Auto-Allocate]**) and personalization activities (**[!UICONTROL Auto-Target]**). Each of the following tutorials walks through the recommended modifications for analyzing the activities in [!DNL Analysis Workspace].

| Activity type | Tutorial |
|---|---|
| **[!UICONTROL Auto-Allocate]** | [How to set up A4T reports in Analysis Workspace for Auto-Allocate activities](https://experienceleague.adobe.com/docs/target-learn/tutorials/integrations/set-up-a4t-reports-in-analysis-workspace-for-auto-allocate-activities.html){target=_blank} |
| **[!UICONTROL Auto-Target]** | [How to set up A4T reports in Analysis Workspace for Auto-Target activities](https://experienceleague.adobe.com/docs/target-learn/tutorials/integrations/set-up-a4t-reports-in-analysis-workspace-for-auto-target-activities.html){target=_blank} |

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-a4t-at-aa.md}}
