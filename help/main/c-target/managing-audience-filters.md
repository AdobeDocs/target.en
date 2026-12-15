---
keywords: Targeting;audience filter;audiences;filter
description: Learn how to use audience filters in [!DNL Adobe Target] to view data from visitors who share characteristics.
title: Audience filters for reporting
feature: Audiences
role: User
level: Intermediate
exl-id: af8dae97-4b10-4edb-a0e6-0d8daf2f0d22
TQID: https://experienceleague.adobe.com/7h16ay64Y1IVu2CbkEJny-rnGms80q8X7G6gOM1P900
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: b6f5758b-84f7-4943-8b05-1297a046943c
    internal-label: Experience target
  - id: e73b329c-f712-4a22-abe7-bfbf3be6d0f9
    internal-label: Multivariate test
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
---
# Audience filters for reporting {#audience-filters}

>[!BEGINSHADEBOX]

**On this page:** Learn how to use audience filters to compare the performance of experiences for specific groups of visitors, and which guidelines to follow when setting them up.

>[!ENDSHADEBOX]

Audience filters (or audiences) in [!DNL Adobe Target] are groups of visitors who share a specific characteristic or set of characteristics. They specify the audiences used for reporting, so that the performance of an audience can be compared to the overall traffic. For example, they show whether the winners were different for the various traffic sources, when compared to general traffic. Audience filters help discover audiences that should potentially be targeted with different content, because in many cases one winner does not fit all traffic.

For example, visitors who arrive at a page from a certain search engine might be one audience. Other audiences might be based on gender, age, location, registration status, purchase history, or just about any other detail that can be collected about visitors. Audience filters divide visitor traffic and compare experience performance for each traffic segment.

## Guidelines {#guidelines}

When planning to use audience filters for an activity, consider the following guidelines:

* **Visitors can be in multiple audiences.** If there are two audiences set up (for example, "new visitors" and "visitors from Google"), and a person meets both criteria, this visitor is counted and tracked in both audiences. As a result, the sum of the visitors in the audiences does not match the number of visitors in an activity.
* **Set up audiences before launching the activity.** Audience data cannot be retrieved retroactively. When audience filters are not configured before the activity starts, and are then used after the activity has run for a while, the data for the time that has already passed is not collected.
* **Begin with two to four audiences.** Focus on basic information, such as the traffic source.
* **Rename audiences as needed.** An audience can be renamed without affecting the data, to make the audience name more meaningful for the results being collected, even if the activity is active.
* **Enter precise values.** Audience filter values are case-sensitive. For example, for an audience that filters on cities, use an "OR" condition to include possible spelling and capitalization variations, such as "Vienna," "vienna," "wien," and "Wien."
* **Audiences created from the [!UICONTROL Audiences] list are reusable.** Audiences created as part of an activity cannot be reused.

## Set up and report on audiences {#set-up-audiences}

The following table lists the tasks to set up and report on audiences, with the pages that describe them:

| Task | Topic |
|--- |--- |
|Create the appropriate activity or test.|[Activities and Tests](/help/main/c-intro/target-key-concepts.md)|
|Create audiences, if necessary.|[Create an Audience](/help/main/c-target/c-audiences/create-audience.md)|
|Combine multiple audiences, if necessary.|[Combine Multiple Audiences](/help/main/c-target/combining-multiple-audiences.md)|
|Apply audiences on the Goals & Settings page of the activity.|A/B Test, Experience Targeting, and Multivariate Test: [Goals and Settings](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#ab-goals-and-settings)<br>Automated Personalization: [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md)<br>Recommendations: [Recommendations activity settings](/help/main/c-recommendations/t-create-recs-activity/recs-activity-settings.md)<br>Activity Settings: [Activity Settings](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_DCBDC354261F420EBD4B43EA34947BAC)|
|View reports with information about the audience filters.|[Report settings](/help/main/c-reports/c-report-settings/report-settings.md)|

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-managing-audience-filters.md}}
