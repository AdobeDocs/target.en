---
keywords: troubleshooting;metric discrepancies;FAQ;reports;new visitor;new visitors;returning visitor;returning visitors;return visit;new visit
description: Explore a list of frequently asked questions and answers about Adobe [!DNL Target] reporting.
title: Where Can I Find Answers to Questions About [!DNL Target] Reporting?
feature: Reports
role: User
level: Intermediate
exl-id: 1a345a67-5050-4bd3-858d-99731d2c1dd3
TQID: 'https://experienceleague.adobe.com/Gy7-jh5QTTwq8xAkwkQKSkZ0rCnEef92NfnjeAQxnDM'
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
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
---
# Reporting FAQ {#reporting-faq}

>[!BEGINSHADEBOX]

**On this page:** Find answers to frequently asked questions about how [!DNL Adobe Target] counts visitors and visits, and about the data that reports display.

>[!ENDSHADEBOX]

This page answers frequently asked questions about reporting in [!DNL Adobe Target]. The first section explains how the New Visitors and Returning Visitors metrics are counted, and the questions that follow cover missing, lower, or uneven report data.

## How New Visitors and Returning Visitors are counted {#methodology}

The first visit of a New Visitor lasts as long as the visitor is active on the site. If the visitor is inactive for 30 minutes or longer, the session is reset. After the reset, the visitor becomes a Returning Visitor on the next visit, or when the visitor becomes active again after 30 minutes of inactivity.

If a visitor moves around the site every 29 minutes for an entire day, the visitor is counted as a New Visitor for that entire day. The session is never reset, because the visitor never goes over the 30-minute threshold.

The following sections explain in more detail how New Visitors and Returning Visitors are counted, with examples that explain why the sum of these two segments does not always add up to the total number of visitors.

### New Visitors

A visitor is included in the New Visitors segment if one of the following conditions is met:

* It is the first time that the visitor visits the site.
* It is the first time that the visitor visits the site since clearing cookies.
* It is the first time that the visitor visits the site since the [Visitor profile lifetime](/help/main/c-target/c-visitor-profile/visitor-profile-lifetime.md) has expired.

### Returning Visitors

A visitor is included in the Returning Visitors segment if the visitor previously visited the site, left for at least 30 minutes, and returned to the site with the same cookies. As long as a visitor returns within the profile lifetime, the visitor is a Returning Visitor.

For example, suppose that your profile lifetime is set to 14 days (the default). A visitor is included in the Returning Visitors segment if the following conditions are met:

* The visitor visits the site for the first time and is recorded as a New Visitor.
* The visitor leaves the site, but returns six days later.

The profile lifetime is set to 14 days, so this visitor is included in the Returning Visitors segment. If the visitor has deleted cookies within that six-day period, the visitor is included in the New Visitors segment.

### Examples of discrepancies between metric counts

**Example 1**: If these two segments are applied to an activity, the New Visitors segment and the Returning Visitors segment do not always add up to the total number of visitors. Consider the following example, based on the conditions described above for New Visitors and Returning Visitors:

* A visitor visits the site for the first time and is counted as a New Visitor.
* The visitor returns to the site after the conditions are met for Returning Visitors and is counted as a Returning Visitor.

This visitor is counted as a single visitor in the overall visitor count of the activity, even though the visitor is counted in both the New Visitors and the Returning Visitors segments.

**Example 2**: Discrepancies between the counts for New Visitors and Returning Visitors also depend on how you configure the [success metrics](/help/main/c-activities/r-success-metrics/success-metrics.md) of the activity. For example:

Several new visitors visit your site and qualify for an activity. These new visitors are counted in the New Visitors segment, and all of them also record a visit in that activity.

Some visitors reach the conversion metric, which was configured as **[!UICONTROL Increment Count & Keep User in Activity]**. If some of these visitors reach the conversion metric multiple times, the conversion metric does not increase. With this setup, however, some visitors might reach the conversion metric and then navigate back to the home page, which qualifies them for the activity again and records a new visit.

## More questions

+++ Experience Targeting (XT) reports contain metrics for control experiences

XT activities should always have a control experience. If you use an XT activity in a manner similar to an **[!UICONTROL A/B Test]** activity, which is a fairly common scenario, the control experience data is useful. You can ignore the control experience data if it is not useful in your reports.

+++

+++ The number of visits is lower in Target than in other Adobe Experience Cloud solutions

The metric numbers reported by [!DNL Target], for example visits, are always lower than the numbers reported in other [!DNL Experience Cloud] solutions, for the following reasons:

* [!DNL Target] counts visits only for visitors that qualified for the activity. Other solutions count visits for visitors that display the page, regardless of which activity brought them to the page.
* Different activities might compete for the same location (mutually exclusive). As a result, visitors see different content on a web page, which affects the metric numbers reported by [!DNL Target].

+++

+++ No data is available for the report of an activity

If the content of an activity was successfully delivered to visitors but its report contains no data, you might see the following error message: "There is no data available for the selected report settings."

The data can be missing from the report of an activity for the following reasons:

| Cause | What to check |
|--- |--- |
|The correct environment is not selected in the report settings|Ensure that the correct environment ([host group](/help/main/administrating-target/hosts.md)) is selected in the report settings. Report data might not be available if a development environment is selected. For more information about environments, see [Hosts](/help/main/administrating-target/hosts.md#concept_516BB01EBFBD4449AB03940D31AEB66E).|
|No traffic is allocated to the control experience|Ensure that you use an experience with traffic as the control experience. For more information about how to update an **[!UICONTROL Automated Personalization]** (AP) activity and change the control experience to an experience that receives traffic, see [Select the control experience](/help/main/c-activities/t-automated-personalization/experience-as-control.md).|

To correct either cause in the report settings:

1. Click **[!UICONTROL Activities]**, click the desired activity from the list, then click the **[!UICONTROL Reports]** tab.
1. Click the gear icon to configure the report settings.

   ![A/B Settings dialog box](/help/main/c-reports/c-report-settings/assets/ab_settings_dialog.png)

1. Update the setting that applies:

   * From the **[!UICONTROL Control]** drop-down list, select an experience that receives traffic.
   * From the **[!UICONTROL Environment]** drop-down list, select **[!UICONTROL Production]**.

1. Click **[!UICONTROL Save]**.

+++

+++ The traffic split between experiences is uneven in an A/B or MVT activity

For example, the traffic split is set to 50/50 or 25/25/25/25, but the distribution between experiences in the reporting is vastly different. There are several explainable reasons for uneven visitor counts in [!DNL Target] reporting:

* When a [!DNL Target] activity is first launched, the traffic distribution can be uneven because of the edge node architecture that [!DNL Target] uses to optimize experience delivery. The best practice is to give the activity some time to collect more data, and the distribution normalizes. For more information on the [!DNL Adobe Target] architecture and edge nodes, see [How Adobe Target works](/help/main/c-intro/how-target-works.md).
* [!DNL Target] is a visitor-based system, and the traffic distribution for an A/B or MVT test is assigned at the visitor level. If you are in [!DNL Target] or [!DNL Analytics] and you use the **[!UICONTROL Visits]** metric, the traffic distribution might therefore appear uneven, because certain visitors might have multiple visits. Visitors is the standard normalizing metric when you evaluate the performance of an activity.
* The best practice for A/B and MVT tests is to keep traffic splits even. Changing the traffic distribution between experiences during a test (for example, from 90/10 to 50/50) can lead to uneven visitors across experiences. The experience with lower traffic might never "catch up."

If you follow these best practices and the traffic split does not normalize over time, check the following:

* Are you using the latest at.js library? For more information about the current version and the associated release notes, see [at.js version details](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html){target=_blank}.
* Is it a redirect test? Incorrect timing of the tags that fire on the page can lead to uneven traffic splits, especially when [!DNL Analytics] is the data source of a [!DNL Target] activity. For details to remedy uneven traffic distribution on a redirect activity with Analytics for Target (A4T), see [Redirect offers - A4T FAQ](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md).

+++

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-reporting-frequently-asked-questions.md}}
