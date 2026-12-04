---
keywords: A/B;activity metrics;metrics;set metrics;goal metric;activity settings;success metric;conversion;revenue;engagement
description: Discover how to set metrics in an A/B, Experience Targeting, or Multivariate Test activity to determine visit success, including [!UICONTROL Conversion], [!UICONTROL Revenue], and [!UICONTROL Engagement].
title: How Do I Set Goal Metrics in an A/B Activity?
feature: A/B Tests
role: User
level: Intermediate
exl-id: 9e9e8787-c0cd-4aab-bd2d-0e9591e0a07d
TQID: 'https://experienceleague.adobe.com/WE27AidwrwYLn-ZlnpxKNfOG2jT07iPYztdrovRl0Qk'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ab2570eb-4844-49aa-8334-e91a345525e5
    internal-label: A/B Tests
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
---
# Set metrics {#ab-set-metrics}

>[!BEGINSHADEBOX]

**On this page:** Learn how to set the goal metric and additional metrics of an A/B, Experience Targeting (XT), or Multivariate Test (MVT) activity, and which characters are not allowed in metric names.

>[!ENDSHADEBOX]

Use metrics in an [!DNL Adobe Target] A/B, **[!UICONTROL Experience Targeting]** (XT), or **[!UICONTROL Multivariate Test]** (MVT) activity to determine when a visit is successful. For detailed information about success metrics, see [Success Metrics](/help/main/c-activities/r-success-metrics/success-metrics.md#overview).

>[!NOTE]
>
>This page applies when [!DNL Adobe Target] is the reporting source. For the other reporting sources, see [[!DNL Adobe Analytics] as the reporting source for [!DNL Target]](/help/main/c-integrating-target-with-mac/a4t/a4t.md) and [[!DNL Target] reporting in [!DNL Adobe Customer Journey Analytics]](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md).

## Set a metric {#set-a-metric}

1. In the **[!UICONTROL Reporting Settings]** section of the **[!UICONTROL Goals & Settings]** page, select a [success metric](/help/main/c-activities/r-success-metrics/success-metrics.md#overview).

    The **[!UICONTROL Select Metrics]** option lists the success metrics that you can choose for your activity. The success metrics are divided into the following categories:

      * **[!UICONTROL Conversion]**
      * **[!UICONTROL Revenue]**
      * **[!UICONTROL Engagement]**

    You can use any of the pre-built success metrics, or create a custom success metric. You can also mark a success metric as a primary metric. Reports and Experience Cloud cards default to show the primary metric, if one is set.

    ![](../../assets/metric-1.png)

1. Specify the settings for your metrics. The available settings depend on the success metric that you are using.

1. If enabled, the **[!UICONTROL Estimated Value of the Conversion]** field provides a value for your goal:

   * The value enables [!DNL Target] to calculate an estimated lift in revenue.
   * The field is optional; however, incremental revenue for any non-revenue metric cannot be calculated without it.
   * The field is not available for the **[!UICONTROL Page Score]** metrics.
   * The data type is currency.
   * The field is progressively shown after the user indicates the action taken to satisfy the goal.

   See [Estimating Lift in Revenue](/help/main/administrating-target/r-target-account-preferences/estimating-lift-in-revenue.md) for more information. The correct configuration of success metrics is critical for making sure you get the data that you expect.

    ![](../../assets/metric-2.png)

1. (Optional) To track more than the goal metric, click **[!UICONTROL Add a new metric]**, then select and configure each additional metric as described in the previous steps.

1. When you are finished setting your metrics, click **[!UICONTROL Continue]** in an XT activity, or **[!UICONTROL Save and Close]** in an MVT activity.

## Characters not allowed in metric names {#metric-name-rules}

![](../../assets/metric-3.png)

When you name or rename a metric, the following characters are not allowed:


| Character | Description |
|--- |--- |
|`/`|Forward slash|
|`?`|Question mark|
|`#`|Number sign|
|`:`|Colon|
|`=`|Equals to|
|`+`|Plus|
|`-`|Minus|
|`@`|At sign|

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-t-test-ab-t-test-create-ab-ab-set-metrics.md}}
