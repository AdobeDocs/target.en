---
keywords: Targeting;AP reports;automated personalization reports;auto-target;auto target;auto target report;auto-target report;personalization;insights;automated segments;faq;frequently asked questions
description: Learn how different segments defined by Adobe [!DNL Target] personalization models respond to offers/experiences in the activity by viewing the Automated Segments report.
title: What Is the Automated Segments Report?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="See what's included in Target Premium."
feature: Reports
role: User
level: Intermediate
exl-id: d21517b7-770b-4618-9899-7ac4948c2a8b
TQID: 'https://experienceleague.adobe.com/ZC68Nd--YErTUrEfPs3GOVUsG03-QiTjos81TPRr2Yg'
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
---

# [!UICONTROL Automated Segments] report {#automated-segments-report}

>[!BEGINSHADEBOX]

**On this page:** Learn how to access and interpret the **[!UICONTROL Automated Segments]** report, which shows how different visitors respond to the offers and experiences of an AP or AT activity.

>[!ENDSHADEBOX]

The **[!UICONTROL Automated Segments]** report is one of the two **[!UICONTROL Personalization Insights]** reports available to users of **[!UICONTROL Automated Personalization]** (AP) and **[!UICONTROL Auto-Target]** (AT) activities. Different visitors respond differently to the offers and experiences in your AP or AT activity, and this report shows how different automated segments defined by the [!DNL Target] personalization models responded to them.

For the requirements that an activity must meet to display the report, see [Considerations](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#considerations).

## Access the report {#section_8E8F997AAAF44A1B9EE06EB6FB652801}

To access the report, follow the steps in [Access the reports](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#access-the-reports) and click the **[!UICONTROL Automated Segments]** ( ![Automated Segments report](/help/main/assets/icons/AutomatedSegment.svg) ) icon. The report is not available until at least 15 days after you have activated the activity.

The available date ranges are 15 days, 30 days, and 60 days. When you download the report in CSV format, the download includes additional automated segments beyond the top segments included in the UI, along with how those segments performed against your offers or experiences.

## Interpret the report

The following table explains how to interpret the report and describes its elements:

| Element | Details |
|--- |--- |
|Left-hand side panel|The left-hand side panel lists up to 100 of the largest automated segments identified by the [!DNL Target] personalization models for this activity. An automated segment is like an audience, but it is defined by the [!DNL Target] personalization models instead of by the marketer. Each automated segment is made up of specific values (or value ranges) of specific attributes.<br>Automated segments can overlap. Automated segments can be defined by one, two, three, or four attributes. See the examples below for more details.<br>To learn more about the [!DNL Target] personalization models, see [Random Forest Algorithm](/help/main/c-activities/t-automated-personalization/algo-random-forest.md). To learn more about the attributes the models use to create the automated segments, see [Data Collection for Target's Personalization Algorithms](/help/main/c-activities/t-automated-personalization/ap-data.md).|
|Center graph|The center graphs display how your activity's content performed for the highlighted automated segment. As you click different segments on the left-hand panel, the center graphs update.|
|Pie charts|The pie charts at the top of the center panel show the size of the automated segment, as well as the total number of personalized visits in the activity. Personalized visits include only traffic for which the [!DNL Target] personalization model selected the offer or experience. They exclude control traffic, traffic served by the overall winner model, and random traffic used to continue training the models. The size of the segment is based only on personalized visits.<br>![Pie chart](/help/main/c-reports/assets/pie.png)|
|Dual-axis bar chart|The dual-axis bar chart includes visit and conversion information by the offer or experience for that specific automated segment.|
|Pink bar|The pink bar represents the conversion rate, and uses the bottom axis of the graph. You can hover over the bar for more information.|
|Blue bar|The blue bar represents the number of visits, and uses the top axis of the graph. You can hover over the bar for more information.|
|Grey dotted line|The grey dotted line represents the conversion rate for all personalized visits in the activity, across all offers or experiences and automated segments.|

### Automated segment example 1

This automated segment is defined based on only one attribute. Visitors included in this automated segment saw this AP activity on a weekday outside of typical working hours or on a weekend.

![Automated Segments report example 1](/help/main/c-reports/assets/automated_segment_example_1.png)

### Automated segment example 2

This automated segment is defined based on two attributes. Visitors included in this automated segment who saw this AP activity had fewer than three page views in their current visit and were geographically based within the Latitude 42.57 and 47.29 (approximately between New Hampshire/Oregon and Washington/Maine for a US-based company).

![Automated Segments report example 2](/help/main/c-reports/assets/automated_segment_example_2.png)

## Frequently asked questions

The following questions apply to the **[!UICONTROL Automated Segments]** report. For the questions that apply to both **[!UICONTROL Personalization Insights]** reports, see [Frequently asked questions](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md#frequently-asked-questions).

+++ What is an automated segment?

An automated segment is like an audience, but it is defined by the [!DNL Target] personalization models instead of by the marketer.

An automated segment is made up of specific values (or value ranges) of specific attributes. See the examples in [Interpret the report](#interpret-the-report). Automated segments are not mutually exclusive: there is overlap between them.

To learn more about the Random Forest personalization algorithm, which is the basis for the [!DNL Target] personalization models, see [Random Forest Algorithm](/help/main/c-activities/t-automated-personalization/algo-random-forest.md).

+++

+++ What decides the order of the automated segments?

A score is computed for each segment, based on its size and how differently it performed to the content in your activity. The combination of these inputs determines the order of the automated segments, so that larger segments with larger differences in how they responded to the different content appear closer to the top of the segment list.

The order of the attributes within a segment card is not based on any logic. The order of the cards is based only on the ranking described above.

+++

+++ Why do all cards in a multi-card AP experience show the same conversion rate when using "Any Card Clicked"?

In **[!UICONTROL Automated Personalization]**, optimization and reporting are evaluated at the experience level, not at the individual card or component level. The **[!UICONTROL Any Card Clicked]** success metric records one conversion when a visitor clicks at least one card in the experience.

Since the click is attributed to the experience as a whole, all cards in that experience can display the same conversion counts and conversion rates in reports, including **[!UICONTROL Automated Segments]**. This behavior is expected and reflects how **[!UICONTROL Automated Personalization]** optimizes combinations of content rather than individual cards.

+++

+++ Why are only some of my offers or experiences showing up in the Automated Segments report?

AP and AT activities build one model per offer (in the case of AP) and one model per experience (in the case of AT). These activities start serving personalized traffic and create your **[!UICONTROL Personalization Insights]** with as little as two models built. If you do not see all of your offers or experiences in **[!UICONTROL Personalization Insights]**, it is likely that models are not built for those specific offers or experiences. To check, view the **[!UICONTROL Summary]** report of your activity. A clock icon beside an offer or experience indicates that its model is not built yet.

+++

+++ Why does the total visitor traffic in the Automated Segments report not match my AP or AT Summary report?

The **[!UICONTROL Personalization Insights]** reports include only visitors who saw a piece of content selected by the [!DNL Target] personalization models. They do not consider control traffic or traffic that is served by the overall winner model. This traffic type is called personalized traffic.

The summary performance report in AP and AT includes control versus targeted traffic. Targeted traffic includes personalized traffic, as well as traffic that was served using the overall winner model and some randomly served traffic used to continue to learn.

+++

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-automated-segments-report.md}}
