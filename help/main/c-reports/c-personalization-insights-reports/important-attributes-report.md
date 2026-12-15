---
keywords: Targeting;AP reports;automated personalization reports;auto-target;auto target;auto target report;auto-target report;personalization;insights;faq;frequently asked questions;important attributes
description: Learn how to use the [!UICONTROL Important Attributes] report that shows the top attributes that influenced the personalization model and their relative importance.
title: What Is the Important Attributes Report?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="See what's included in Target Premium."
feature: Reports
role: User
level: Intermediate
exl-id: c1069ca7-e221-4865-a82e-6cff5b4c0055
TQID: 'https://experienceleague.adobe.com/4G8mYap2O5RW5wr9YvXEaHm2k-oNQVVCHyKv4ltaNHo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
---
# [!UICONTROL Important Attributes] report {#important-attributes-report}

>[!BEGINSHADEBOX]

**On this page:** Learn how to access and interpret the **[!UICONTROL Important Attributes]** report, which shows the attributes that influenced the personalization model of an AP or AT activity the most.

>[!ENDSHADEBOX]

The **[!UICONTROL Important Attributes]** report is one of the two **[!UICONTROL Personalization Insights]** reports available to users of **[!UICONTROL Automated Personalization]** (AP) and **[!UICONTROL Auto-Target]** (AT) activities. In different activities, different attributes are more or less important to how the model decides to personalize, and this report shows the top attributes that influenced the model and their relative importance.

For the requirements that an activity must meet to display the report, see [Considerations](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#considerations).

## Access the report {#section_8E8F997AAAF44A1B9EE06EB6FB652801}

To access the report, follow the steps in [Access the reports](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#access-the-reports) and click the **[!UICONTROL Important Attributes]** ( ![Important Attributes icon](/help/main/assets/icons/ViewList.svg) ) icon. The report is not available until at least 15 days after you have activated the activity.

![Important Attributes icon](../assets/attributes_report.png)

The available date ranges are 15 days, 30 days, and 60 days. When you download the report in CSV format, the download includes the full list of the top 100 attributes, while the report in the UI includes only the top 10. If an attribute that you are looking for is not in the report, that does not mean that the attribute did not influence the activity. It only means that the attribute did not make the list of the top 100 attributes.

## Interpret the report

The following table explains how to interpret the report and describes its elements:

| Element | Details |
|--- |--- |
|Bar graph|The multi-colored bar graph at the top of the screen allows you to visualize the relative importance scores. Each color maps to the dot beside the respective attribute in the table. You can also hover over a specific color in the bar graph to see the attribute that it represents. The importance scores across the top 100 attributes add up to 100%. For more information about how to add attributes that the [!DNL Target] personalization models can use, see [Uploading Data for the Target Personalization Algorithms](/help/main/c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md).|
|Model Attribute Ranking chart|The **Model Attribute Ranking** chart includes the top 10 attributes that were most important to how the [!DNL Target] personalization model decided what content to show each visitor. The importance score shows how important a specific attribute was to the personalization models in this activity, relative to the top 100 attributes.|

## Frequently asked questions {#section_740910A52FA646B4AC9452F98C2F5719}

The following questions apply to the **[!UICONTROL Important Attributes]** report. For the questions that apply to both **[!UICONTROL Personalization Insights]** reports, see [Frequently asked questions](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#frequently-asked-questions).

+++ What is the attribute importance score in the Important Attributes report?

The importance score in the **Attribute Importance Ranking** part of the report shows which variables the algorithm considered most important when it determined how to split all the visitors into the segments that it identified. A percentage score is assigned to each of the top 100 attributes used by the model.

+++

+++ Can I remove an attribute that I do not want the model to use for training?

Yes. The **[!UICONTROL Models API]**, also called the Blocklist API, lets users view and manage the list of attributes (also called features) used in machine learning models for **[!UICONTROL Automated Personalization]** (AP) and **[!UICONTROL Auto-Target]** (AT) activities. To exclude one or more attributes from being used by the models, use the Models API to add those attributes to the blocklist.

For detailed information, see [Models API overview](https://experienceleague.adobe.com/docs/target-dev/developer/api/models-api/models-api.html){target=_blank}. To use the API to block attributes, see [Models API](https://experienceleague.adobe.com/docs/target-dev/developer/api/models-api/models-api-overview.html){target=_blank}.

+++

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-important-attributes-report.md}}
