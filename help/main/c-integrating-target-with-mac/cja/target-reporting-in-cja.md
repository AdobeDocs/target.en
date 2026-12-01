---
keywords: customer journey analytics;customer journey analytics for target;customer journey analytics reporting source;customer journey analytics as the reporting source for target;target reporting in cja; target reporting in Customer Journey Analytics
description: Use [!DNL Target] reporting in [!DNL Adobe Customer Journey Analytics] to create activities based on [!DNL Customer Journey Analytics] conversion metrics and audience segments and use [!DNL Customer Journey Analytics] reports to examine results.
title: Target reporting in Adobe Customer Journey Analytics
feature: Integrations
role: User, Admin
level: Intermediate, Experienced
exl-id: 67b20bf6-ffbe-4220-9455-cb3886bb9227
TQID: https://experienceleague.adobe.com/bEwtqdwOsXyDbBUdxZKMl3I3LLTgxdxURvXjrfco-WI
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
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
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# [!DNL Target] reporting in [!DNL Adobe Customer Journey Analytics] {#target-reporting-in-cja}

>[!BEGINSHADEBOX]

**On this page:** Learn how to use [!DNL Customer Journey Analytics] as the reporting source for [!DNL Target] activities, including the requirements, the supported activity types, the connection and data view setup, and the activity reports.

>[!ENDSHADEBOX]

The integration between [Adobe Customer Journey Analytics](https://experienceleague.adobe.com/en/docs/customer-journey-analytics){target=_blank} and [!DNL Target] provides powerful analysis and timesaving tools for an optimization program.

The primary benefits of using [!DNL Customer Journey Analytics] as the reporting source for [!DNL Target] are:

* Marketers can dynamically apply [!DNL Customer Journey Analytics] success metrics to [!DNL Target] activity reports at any time. It is not required to specify everything before running the activity.
* Marketers can take advantage of [!DNL Customer Journey Analytics] features, such as the [Experimentation Panel](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-workspace/panels/experimentation){target=_blank}, to further analyze their website personalization.
* Marketers can have a single source of reporting for [!DNL Adobe Journey Optimizer] and [!DNL Target]. Both personalization products can be connected to [!DNL Customer Journey Analytics] for a more holistic view of web personalization.

>[!IMPORTANT]
>
>This integration is not the same as [[!UICONTROL Adobe Analytics for Target]](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T). The implementation and supported activity types are different, and the integration does not include a prebuilt report like A4T. Activity reports must be built in [!DNL Customer Journey Analytics]. Read this page thoroughly before using this integration for [!DNL Target] activities.

## Before you begin {#before-you-begin}

The following requirements must be met before [!DNL Customer Journey Analytics] is used as the reporting source for [!DNL Target] activities.

| Requirement | Details |
|---|---|
| Access | Both the user and the company must have access to [!DNL Customer Journey Analytics] and to [!DNL Target]. To obtain access to either solution, contact the administrator of the organization or the account representative. |
| [!DNL Target] role | The **[!UICONTROL Approver]** or **[!UICONTROL Editor]** role in [!DNL Target] is required to create [!DNL Target] activities with [!DNL Customer Journey Analytics] reporting. For a [Target Standard](/help/main/c-intro/intro.md#section_ACD5EFF17AAB4E979CBEFA0145CCD905) account, see [Specify roles and permissions](/help/main/administrating-target/c-user-management/c-user-management/user-management.md#roles-permissions). For a [Target Premium](/help/main/c-intro/intro.md#premium) account, see [Roles and permissions](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#roles-permissions). |
| [!DNL Adobe Experience Platform] role | The user must be part of a role in [!DNL Adobe Experience Platform] to set up a [!DNL Target] activity with [!DNL Customer Journey Analytics] as the reporting source. For more information, see [Add a Role in [!DNL Adobe Experience Platform]](https://experienceleague.adobe.com/en/docs/platform-learn/getting-started-for-data-architects-and-data-engineers/configure-permissions#add-a-role-in-adobe-experience-platform-requires-a-system-administrator-or-product-admin){target=_blank} |
| Implementation | The preferred implementation method is having [[!DNL Adobe Experience Platform]](https://experienceleague.adobe.com/en/docs/experience-platform){target=_blank} and [!DNL Target] implemented through the [[!DNL Adobe Experience Platform Web SDK]](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/aep/aep-web-sdk-overview){target=_blank}. |

If the [!DNL Adobe Experience Platform Web SDK] is not currently implemented, an [[!DNL Adobe Analytics] source connection](https://experienceleague.adobe.com/en/docs/experience-platform/sources/ui-tutorials/create/adobe-applications/analytics) can be created to bring the data into [!DNL Adobe Experience Platform]. With this method, an [!DNL Analytics] report suite must be selected alongside the [!DNL Adobe Experience Platform] sandbox that is used with [!DNL Customer Journey Analytics].

![Sandbox option in the Reporting Settings dialog box](/help/main/c-integrating-target-with-mac/cja/assets/aep-sandbox.png)

>[!NOTE]
>
>When an [!DNL Adobe Analytics] source connection is used, reports are available in both [!DNL Adobe Analytics] and [!DNL Customer Journey Analytics]. However, because the algorithms differ between the two solutions, the results are not likely to match.

## Supported activity types {#supported-activities}

The following activity types are supported when the [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/aep/aep-web-sdk-overview){target=_blank} or the [at.js](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/at-js-implementation/overview){target=_blank} JavaScript library is used:

| Activity types | Supported? | Data View supported? |
|--- |--- |--- |
|[A/B activity with manual traffic split](/help/main/c-activities/t-test-ab/test-ab.md)|Yes|Yes|
|[A/B activity with Auto-Allocate](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md)|Yes|Yes|
|[A/B activity with Auto-Target](/help/main/c-activities/auto-target/auto-target-to-optimize.md)|No|No|
|[Experience Targeting (XT)](/help/main/c-activities/t-experience-target/experience-target.md)|Yes|No|
|[Multivariate test (MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md)|Yes|No|
|[Automated Personalization (AP) activity](/help/main/c-activities/t-automated-personalization/automated-personalization.md)|No|No|
|[Recommendations activity](/help/main/c-recommendations/recommendations.md)|Yes|No|

**[!UICONTROL Auto-Target]** and **[!UICONTROL Automated Personalization]** activities do not yet support [!DNL Customer Journey Analytics] as the reporting source.

## Considerations {#considerations}

Consider the following information before using the [!DNL Customer Journey Analytics] and [!DNL Target] integration:

* Depending on the settings, reporting can be changed per activity or at an organization level. See [Reporting Cloud Solution](/help/main/administrating-target/reporting.md#solution).
* Use one reporting source or the other. Data for a single activity cannot be collected to multiple reporting sources.
* When [!DNL Customer Journey Analytics] is set as the reporting source, a prompt asks for the sandbox for reporting. For A/B activities with manual traffic split or **[!UICONTROL Auto-Allocate]**, a data view and a [!DNL Customer Journey Analytics] metric can also be selected in [!DNL Target]. These selection options are not available for **[!UICONTROL Experience Targeting]**, **[!UICONTROL Multivariate Test]** or **[!UICONTROL Recommendations]** activities. During configuration, only the sandboxes and data views to which the user has access are shown.
* Any existing [!DNL Target] activities continue to use [!DNL Target] data collection and are not affected by enabling this integration.
* For any questions about timing, see [Latency considerations](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-overview/cja-faq#latency){target=_blank}.

## Create an activity that uses [!DNL Customer Journey Analytics] as the reporting source {#create-an-activity-that-uses-customer-journey-analytics-as-the-reporting-source}

Creating a [!DNL Target] activity that uses [!DNL Customer Journey Analytics] as the reporting source is similar to setting up a regular [!DNL Target] activity. This workflow applies to all supported activity types in the preceding table, including **[!UICONTROL Auto-Allocate]** A/B tests.

[!DNL Target] can also be set to use reporting in [!DNL Customer Journey Analytics] for all activities created in the account (**[!UICONTROL Administration]** > **[!UICONTROL Reporting]** > **[!UICONTROL Reporting Experience Cloud Solution]**). For more information, see [Configure reporting in [!DNL Target]](/help/main/administrating-target/reporting.md#solution).

1. From the **[!UICONTROL Activities]** list, click **[!UICONTROL Create Activity]**, then select the activity type (according to the [supported activity types](#supported-activities)) and begin setting up the activity.

1. On the **[!UICONTROL Goals & Settings]** page of the three-part activity creation workflow, select **[!DNL Customer Journey Analytics]** as the reporting source.

   ![Customer Journey Analytics as the reporting source option](/help/main/c-integrating-target-with-mac/cja/assets/cja-as-reporting-source.png)

   >[!NOTE]
   >
   >The reporting source cannot be changed after a [!DNL Target] activity goes live.

1. Select the [!DNL Adobe Experience Platform] sandbox that matches the data used for [!DNL Customer Journey Analytics] reporting. The drop-down list shows only the sandboxes to which the user has access. If one or more of the accessible sandboxes are missing from the list, verify the access to the sandbox. Contact [Customer Care](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C) if the issue continues.

   ![Select sandbox option](/help/main/c-integrating-target-with-mac/cja/assets/sandbox.png)

1. For A/B activities with manual traffic split or **[!UICONTROL Auto-Allocate]**, select a **[!UICONTROL Data view]**. A data view functions like an [!DNL Analytics] report suite for [!DNL Customer Journey Analytics] reporting. Only the data views in the selected sandbox to which the user has access are shown.

   The data view is required for **[!UICONTROL Auto-Allocate]** activities. It is optional for A/B activities with manual traffic split.

   For more information, see [Data views](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-dataviews/data-views).

1. Specify the goal metric. Choose one of the following options:

   * **[!UICONTROL Conversion]**: Choose the action that the audience must take to indicate that the goal has been reached. [Learn more about success metrics](/help/main/c-activities/r-success-metrics/success-metrics.md).

   * **[!UICONTROL Use a Customer Journey Analytics metric]**: Available only for A/B activities with manual traffic split or **[!UICONTROL Auto-Allocate]**. Choose a [!DNL Customer Journey Analytics] metric or calculated metric from the selected data view. This metric serves as the optimization criterion. The model runs on [!DNL Customer Journey Analytics] data and refreshes performance data at the same cadence that is used for [!DNL Customer Journey Analytics] reporting.

     The metric is required for **[!UICONTROL Auto-Allocate]** activities. It is optional for A/B activities with manual traffic split. When a metric is chosen, a data view must also be selected.

      ![Use a Customer Journey Analytics metric option under Goal Metric](/help/main/c-integrating-target-with-mac/cja/assets/goal-metric.png)

1. Click **[!UICONTROL Save & Close]**.

## Set up a [!DNL Customer Journey Analytics] connection {#set-up-connection}

After the [!DNL Target] activity is created, [!DNL Customer Journey Analytics] must be configured to pull data for reporting. The setup follows the standard [!DNL Customer Journey Analytics] connection workflow. An existing connection can be used, in which case skip to [Set up data views](#set-up-data-views).

1. In [!DNL Customer Journey Analytics], go to **[!UICONTROL Data Management]** > **[!UICONTROL Connections]**, then click **[!UICONTROL Create a new connection]**.

   ![Create new connection link in [!DNL Customer Journey Analytics]](/help/main/c-integrating-target-with-mac/cja/assets/create-connection.png)

1. Configure the [connection and data settings](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-connections/overview){target=_blank} with the correct information, including the same [!DNL Adobe Experience Platform] sandbox that was selected for the activity.

1. Add the event dataset that was used when the datastream was configured.

1. Add the **[!UICONTROL Adobe Target Classification Events]** lookup dataset, then click **[!UICONTROL Next]**.

   ![Add data sets dialog box in Customer Journey Analytics](/help/main/c-integrating-target-with-mac/cja/assets/add-datasets.png)

1. Configure the event dataset.

   For more information, see [Add and configure datasets](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-connections/create-connection#add-dataset){target=_blank}.

1. Configure the lookup dataset with the **[!UICONTROL Key]** field as "key" and the **[!UICONTROL Matching]** key field with the following path:

   ```
   _experience.decisioning.propositions.scopeDetails.correlationID
   ```

   ![Adobe Target Classifications event dialog box in Customer Journey Analytics](/help/main/c-integrating-target-with-mac/cja/assets/classifications-events.png)

1. Click **[!UICONTROL Add datasets]**, then click **[!UICONTROL Save]** on the next screen to finish the connection.

## Set up data views {#set-up-data-views}

A data view in [!DNL Customer Journey Analytics] that points to the connection ensures that the data from the connection can be used properly for analysis and for the **[!UICONTROL Experimentation]** panel.

1. Set up the data view and make sure that it points to the connection that was created.

   For more information, see [Create or edit a data view](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-dataviews/create-dataview){target=_blank}.

1. To properly view [!DNL Target] data in [!DNL Customer Journey Analytics], add the following fields from the lookup dataset as dimensions (including **[!UICONTROL Experience ID]** and **[!UICONTROL Activity ID]**):

   * **[!UICONTROL Experience Name]**
   * **[!UICONTROL Experience ID]**
   * **[!UICONTROL Activity Name]**
   * **[!UICONTROL Activity ID]**

      ![Names and IDs options in Customer Journey Analytics](/help/main/c-integrating-target-with-mac/cja/assets/names-and-ids.png){width="600" zoomable="yes"}

1. To ensure that [!DNL Customer Journey Analytics] attributes metrics to the correct [!DNL Target] experience across the visitor journey, configure persistence for the **[!UICONTROL Activity Name]** and **[!UICONTROL Activity ID]** dimensions.

   Without persistence configured, [!DNL Customer Journey Analytics] links only metrics that occur on the same event as the [!DNL Target] experience. For example, if a visitor sees a [!DNL Target] experience on the homepage, the revenue metric of that visitor from a purchase on a later page is not attributed to the [!DNL Target] activity.

   For more information about persistence, see [Persistence](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-dataviews/component-settings/persistence){target=_blank}.

1. To use [!DNL Target] dimensions in the **[!UICONTROL Experimentation]** panel, set up the following context labels:

   * For **[!UICONTROL Activity Name]**, use "Experimentation Experiment".
   * For **[!UICONTROL Experience Name]**, use "Experimentation Variant".

      ![Context labels in the Experimentation panel](/help/main/c-integrating-target-with-mac/cja/assets/context-labels.png){width="600" zoomable="yes"}

1. Finish setting up any other fields, then click **[!UICONTROL Save and continue]**.

## Create and view activity reports in [!DNL Customer Journey Analytics] {#view-reports}

After the activity is live and the connection and data view setup is complete, reporting data is available in [!DNL Customer Journey Analytics]. From the **[!UICONTROL Reports]** tab of the activity in [!DNL Target], use **[!UICONTROL View in Customer Journey Analytics]** to open [!DNL Customer Journey Analytics] for analysis. Currently, this link redirects to the [!DNL Customer Journey Analytics] home landing page.

![CJA reporting link](/help/main/c-integrating-target-with-mac/cja/assets/report-link.png)

When **[!UICONTROL Use a Customer Journey Analytics metric]** is selected as the goal metric of the activity, the success metrics do not have to be defined in advance. The success metric is selected when the **[!UICONTROL Experimentation]** panel is configured, and lift and confidence are calculated from the selected [!DNL Customer Journey Analytics] metric.

1. In [!DNL Customer Journey Analytics], create an Experimentation panel, then select the activity from the **[!UICONTROL Experiment]** drop-down menu.

   For more information, see [Experimentation panel](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-workspace/panels/experimentation?lang=en#use){target=_blank}.

   ![Experimentation panel in Customer Journey Analytics](/help/main/c-integrating-target-with-mac/cja/assets/experimentation-panel.png)

   >[!IMPORTANT]
   >
   >If the activity does not appear in the **[!UICONTROL Experiment]** drop-down list, verify that the correct data view is selected and that the [!DNL Target] dimensions include the required context labels (see step 4 in [Set up data views](#set-up-data-views)).

1. Click **[!UICONTROL Build]**.

   The **[!UICONTROL Experimentation]** panel returns a rich set of data and visualizations to help in understanding how the experiments are performing. For more information, see [[!UICONTROL Panel output]](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-workspace/panels/experimentation#panel-output){target=_blank}.

   ![Experimentation](/help/main/c-integrating-target-with-mac/cja/assets/experimentation.png)

If the **[!UICONTROL Experimentation]** panel shows 0 for the success metric, **[!UICONTROL Conversion]**, **[!UICONTROL Lift]** and **[!UICONTROL Confidence]** columns, the success metric might not occur in the same event as the [!DNL Target] activity. Review whether [persistence](#set-up-data-views) is enabled for the [!DNL Target] dimensions and whether it is appropriate for the use case. For more information, see [Persistence](https://experienceleague.adobe.com/en/docs/analytics-platform/using/cja-dataviews/component-settings/persistence){target=_blank}.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-cja-target-reporting-in-cja.md}}
