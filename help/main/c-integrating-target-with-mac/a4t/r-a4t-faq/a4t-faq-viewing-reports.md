---
keywords: faq;frequently asked questions;analytics for target;a4T;report;reports;view reports;reporting;counting methodology;impressions;visitors;visits;default metric;activity conversions;unspecified
description: Find answers to questions that are frequently asked about viewing reports when using Analytics for [!DNL Target] (A4T). A4T enables Analytics reporting for [!DNL Target] activities.
title: View reports - A4T FAQ
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: a02eeb34-3975-424b-a046-e51f10ae1823
TQID: 'https://experienceleague.adobe.com/H1hpX9csogL5grp85Zn1HZleM9GF85W5LU-y-k9MSyc'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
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
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
---
# View reports - A4T FAQ {#a4t-faq-viewing-reports}

>[!BEGINSHADEBOX]

**On this page:** Learn the answers to frequently asked questions about viewing reports when [!DNL Analytics] is used as the reporting source for [!DNL Target] (A4T), including [!DNL Analysis Workspace], counting and attribution, persistence and [!UICONTROL Auto-Target] activities.

>[!ENDSHADEBOX]

This page answers frequently asked questions about viewing reports when [!DNL Adobe Analytics] is used as the reporting source for [!DNL Adobe Target] (A4T).

## Analysis Workspace and segments

+++ Viewing Target activity data in Analysis Workspace

[!DNL Analysis Workspace] can be used to analyze [!DNL Target] activities and experiences. The [Analytics for Target panel](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/panels/a4t-panel.html) shows lift and confidence for as many as three success metrics. Tables and visualizations can be used to analyze the data further.

For detailed information and examples, open the [Analytics & Target: Best Practices for Analysis tutorial](https://express.adobe.com/page/Lo3Spm4oBOvwF/), provided by [!UICONTROL Adobe Experience League].

+++

+++ Applying segments in Analysis Workspace

Segments are most commonly used at the top of a panel, in the segment drop zone. The segment is applied to all tables and visualizations in the panel. This technique is most useful for seeing how the test affects a subset of people (for example, how the test performed for people in the UK).

A segment can also be layered directly within the freeform table. To preserve the lift and confidence calculations within the A4T panel, the segment must be overlaid across the entire table. Column-level segments are not currently supported within the panel.

+++

+++ Attribution IQ model used in Analysis Workspace

When [!DNL Target] activity impressions and conversions are used in [!DNL Analysis Workspace], the "Same Touch" Attribution IQ model is the default model applied to the metrics to ensure accurate counting. This model works well in 99% of cases. However, this standard attribution can be overridden in Attribution IQ.

+++

+++ Unrelated experiences returned when a hit segment is applied for a Target activity

The [!DNL Target] variable sent to [!DNL Analytics] has a default 90-day expiration period. This expiration period can be adjusted by Customer Care if needed. As visitors navigate the site throughout this expiration window, they are part of many [!DNL Target] activities, all of which collect in the dimension.

When a segment is applied for an activity to be present in a hit, all the experiences that are part of that activity are returned, *plus* any other experiences that are persisting on that hit.

+++

+++ Tracking activity impressions in Analysis Workspace

Activity impressions are counted accurately in [!DNL Analysis Workspace] when the Same Touch attribution model is applied.

1. In the [!DNL Target] UI, click **[!UICONTROL View in Analytics]**.

1. Add the **[!UICONTROL Activity Impressions]** column to the [[!DNL Analytics Workspace]](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/home.html){target=_blank} report.

1. On the **[!UICONTROL Activity Impressions]** column, click the **[!UICONTROL Gear]** icon.

1. Click **[!UICONTROL Use non-default attribution model]**.

1. Select **[!UICONTROL Same Touch Model]** > **[!UICONTROL Apply]**.

+++

## Counting and attribution

+++ Normalizing metric (counting methodology): visitors, visits or activity impressions

There are several options for normalizing metrics in A4T reporting. This metric, also referred to as the counting methodology, becomes the denominator of the lift calculation. It also affects how the data is aggregated before the confidence calculation is applied.

* ***Unique visitors*** increment once when a user first qualifies for an activity.
* ***Visits*** increment for each session once a user (Unique Visitor) enters an activity, even if the activity is not viewed in subsequent visits.
* ***Activity impressions*** increment each time activity content is served. (Measured by [!DNL Target].)

When a visitor views a page that contains an activity, a variable is set for that visitor that contains the name of that activity.

Consider the following:

* The preceding metrics trigger when a user qualifies for an activity and content is returned from [!DNL Target]. This does not necessarily mean that the user saw the offer. If an activity experience is below the fold and the user does not scroll down the page, the offer was served by [!DNL Target] but not seen by the user.
* **[!UICONTROL Activity Impressions]** (measured by [!DNL Target]) and **[!UICONTROL Instances]** (measured by [!DNL Analytics]) are equal, unless there are multiple mbox calls on the same page in the same activity. This causes multiple activity impressions to be counted, but only a single instance.

For more information, see [How to set up A4T reports in Analysis Workspace for Auto-Target activities](https://experienceleague.adobe.com/docs/target-learn/tutorials/integrations/set-up-a4t-reports-in-analysis-workspace-for-auto-target-activities.html) in *Adobe Target Tutorials*.

+++

+++ Activity impressions and activity conversions higher in Analysis Workspace than in Reports & Analytics

[!DNL Reports & Analytics] applies a same-touch attribution model to "activity impressions" and "activity conversions," whereas [!DNL Analysis Workspace] displays the raw metrics, which can appear inflated due to persistence of the [!DNL Target] dimension.

To evaluate accurate **[!UICONTROL Activity Impressions]** and **[!UICONTROL Activity Conversions]** metrics in [!DNL Analysis Workspace], ensure that both metrics have the **[!UICONTROL Same Touch]** attribution model applied. Models can be applied by clicking the column settings gear, enabling **[!UICONTROL Non-default attribution models]**, then selecting **[!UICONTROL Same Touch]**. For more information about attribution, see [Attribution IQ overview](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/panels/attribution.html) in the *Analytics Tools Guide*.

+++

+++ Meaning of "activity conversions" when an Analytics metric is selected during activity setup

"Activity conversions" are empty if an [!DNL Analytics] metric was selected as the conversion metric for the activity.

+++

+++ Different Unique Visitors numbers in Analytics and A4T

When an A/B test is run, which uses the [Welch's t-test](https://en.wikipedia.org/wiki/Welch%27s_t-test){target=_blank} (the confidence metric) to choose a winner of the test, one of the assumptions is that there is a fixed time horizon. The test is not statistically valid unless that fixed sample size is observed.

The **[!UICONTROL Unique Visitors]** metric is different in [!DNL Analytics] and [!DNL Target] only when a period that is shorter than the actual test is viewed. If the sample size has not been reached, the test is not as reliable. For more information, see [How Not to Run an A/B Test](https://www.evanmiller.org/how-not-to-run-an-ab-test.html) on [Evan Miller's website](https://www.evanmiller.org/index.html).

The **[!UICONTROL Unique Visitors]** metric displays the number of people who have been exposed to the test and who have visited the site during the specified time period. Those people are part of the test and should be counted. To see only the number of people who were exposed during a single week, create a segment of visitors who had an activity impression and apply it to the report.

The time that the [!DNL Target] variable persists can be shortened down to a session. However, that is problematic for tests where the conversion event is not as likely to happen within the same session.

+++

+++ The same visitor counted in multiple experiences in Analytics

The same visitor can be counted in multiple experiences in [!DNL Analytics] for the following reasons:

* The [!DNL Target] profile expired but the [!DNL Analytics] cookie is still there. In this situation, [!DNL Target] reevaluates the user but [!DNL Analytics] considers the visitor to be the same person.
* If the visitor is using the `mbox3rdPartyId`, when the anonymous visitor is merged with the 3rd-party ID profile, [!DNL Target] could put the visitor into a different experience to match up with the 3rd-party ID. For more information, see [Real-Time Profile Syncing for mbox3rdPartyID](/help/main/c-target/c-visitor-profile/3rd-party-id.md#concept_BF4113593F614987B1D3E359AE1C5732).
* [!DNL Analytics] might track different devices as the same visitor in a different way than [!DNL Target] tracks those devices: the 3rd-party ID setup in [!DNL Target] is different than in [!DNL Analytics].

+++

## Unspecified data and persistence

+++ "Unspecified" in the Analytics reports

In other reports, "unspecified" means that data did not meet a classification rule, but in A4T this should never happen. If "unspecified" is displayed, the classification service has not run yet. It generally takes between 24 and 72 hours for activity data to appear in the reports. Even though the activities do not appear in this report until that time, all visitor data tied to those activities is captured and appears when the classification is complete.

After the classification period, data appears in these reports approximately an hour after it is collected from the website. All metrics, segments and values in the reports come from the report suite that was selected when the activity was set up.

If classification was done for the activity and an "Unspecified" row is still displayed in the report, make sure that the report is not using a non-[!DNL Target] metric to display the data. Unless the report is using a [!DNL Target]-specific metric, that "Unspecified" row contains events for calls that are not associated with [!DNL Target]. That row does not contain any [!DNL Target]-associated information (for example, visitors, visits or impressions).

+++

+++ Target metrics sent to Analytics after the activity has been deactivated

The [!DNL Target] variable sent to [!DNL Analytics] has a default 90-day expiration period. This expiration period can be adjusted by Customer Care if needed. This setting is global for all activities, however, so it should not be adjusted for one case.

[!DNL Target] variables can be sent to [!DNL Analytics] after the expiration period, because the expiration is 90 days, but only if that user never sees another A4T-enabled [!DNL Target] activity. If a user comes back to the site on day 45 and sees another activity, the entire A4T eVar value has its counter reset to 90 days. That means the first campaign from day 1 could now be persisting for up to 45 + 90 = 135 days. If the user keeps coming back, metrics from much older activities can appear in the reporting. As users delete cookies and do not return to the site, the numbers in that activity drop, but they can still be seen.

This means that activities continue to get page views, visits and so forth, for up to 90 days after the activity ends, for visitors who became part of the activity while it was active. However, the **[!UICONTROL Activity Impressions]** metric should not show any impressions after the activity ended.

This is normal and expected behavior. The A4T variable functions like any other eVar: the value is associated with the user until it reaches the expiration time period (90 days). As a result, if an activity is active for only two weeks, the value is still associated with the user for at least the next 90 days.

As a best practice, view reports for that activity only for the time period in which the activity was live. The dates are set correctly by default when the activity is viewed in [!DNL Analytics], so unless the date was manually extended, this should not be an issue from a reporting standpoint.

As an example, assume that the A4T variable expires after 90 days and the test is active from January 1 through January 15.

On January 1, the user comes to the site and sees activity XYZ once and has five page views after that. In the next two weeks, the user never returns to the site. The data looks like this for this user:

| Activity Name | Instances (Impressions) | Page Views | Visits | Unique Visitors |
|--- |--- |--- |--- |--- |
|XYZ|1|5|1|1|

The user returns on February 1, views five more pages, and does not encounter any more [!DNL Target] activities, and the original activity is no longer active. Even though the activity is no longer active, it is still following the user via eVar persistence. The data now looks like this:

| Activity Name | Instances (Impressions) | Page Views | Visits | Unique Visitors |
|--- |--- |--- |--- |--- |
|XYZ|1|10|2|1|

The user comes back on March 1 and sees a new activity, ABC. The user also views five pages. Activity XYZ is still following the user through persistence, and this user then has ABC set, so two line items appear in the reporting:

| Activity Name | Instances (Impressions) | Page Views | Visits | Unique Visitors |
|--- |--- |--- |--- |--- |
|XYZ|1|15|3|1|
|ABC|1|5|1|1|

The user then comes back on April 1, views another five pages, and makes a purchase. The 90-day expiration of that first eVar value is reset on April 1, which is reflected in the reporting. All the [!DNL Target] activities that the user sees receive the credit for the conversion, but the total number of conversions is deduplicated:

| Activity Name | Instances (Impressions) | Page Views | Visits | Unique Visitors | Orders |
|--- |--- |--- |--- |--- |--- |
|XYZ|1|20|4|1|1|
|ABC|1|10|2|1|1|
|Total|2|20|3|1|1|

Both experiences were seen before the conversion, so they both get "credit" for the order. However, only one order took place in the system, and the total reflects that. For [!DNL Target] reporting, a [!DNL Target] activity is not put against another activity to see which is more successful, so it does not matter that all activities the user saw got credit. The results of two items within the single activity are compared. It is not possible for a user to see different experiences in the same activity, so cross-contamination of order credit is not a concern.

For more information, see [Conversion Variables (eVar)](https://experienceleague.adobe.com/docs/analytics/admin/admin-tools/conversion-variables/conversion-var-admin.html) in the *Analytics Admin Guide*.

+++

+++ More impressions after the activity has been deactivated

A source of impressions in the report of an A4T activity after deactivation can be QA-mode traffic. [!DNL Target] normally does not log events for a deactivated activity, but [!DNL Analytics] does not have a way to know that impressions are coming from QA mode. When the [!DNL Target] activity report is retrieved from [!DNL Analytics], it shows these impressions. This is working as designed, because customers need a way to check A4T reports with QA mode even if the activity is not active.

+++

## Activity settings and report suites

+++ Advanced Settings not accessible for goal metrics

For activities that use [!DNL Analytics] as the reporting source (A4T), the goal metric uses the **[!UICONTROL Increment Count & Keep User in Activity]** and **[!UICONTROL On Every Impression]** settings. These settings are *not* configurable.

For more information, see "Advanced Settings not accessible for goal metrics" in [Metric definitions - A4T FAQ](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-metric-definition.md).

+++

+++ Virtual report suites

Although virtual report suites are not included in the **[!UICONTROL Report Suite]** list, any A4T data shared with a report suite that is linked to a virtual report suite in [!DNL Analytics] has access to that data. Note that any audience created from a virtual report suite cannot be shared back to [!DNL Target].

+++

+++ Changing the traffic allocation percentage after the activity has been activated

Changing the traffic allocation percentage in an activity after activation can cause inconsistent reporting in [!DNL Analytics], because the change impacts only new visitors. Returning visitors are not impacted.

As a best practice, stop the existing activity and then create a new activity instead of changing the percentage after activation. Reporting for the new activity starts with new visitors, and data from returning visitors does not cause inconsistent reporting.

+++

## Auto-Target

+++ Counting visits and allocating conversion credit in an Auto-Target activity that uses A4T

When a visitor qualifies for, views content in, or converts in an A4T activity, [!DNL Target] sends event data to [!DNL Analytics]. This event data allows [!DNL Analytics] to attribute conversion events and other clickstream events that happen on the page to the relevant [!DNL Target] activities and experiences.

Keep the following points in mind when viewing [!DNL Analytics] reports:

* In general, as a best practice, the reporting window should begin from the start date of the activity.
* If a conversion happens outside the window of the report, the conversion is not visible in [!DNL Analytics].
* When in the "targeted" portion of traffic for [!UICONTROL Auto-Target] activities, visitors might see different experiences from one session to the next. For example, the profile or context of a visitor might have changed, and the machine-learning algorithms of [!DNL Target] decide that the visitor is more likely to convert on a new experience. As visitors move from experience to experience, the visit count increments for each experience seen. This is unlike regular A/B Testing activities, where experiences are sticky to a visitor across visits.
* If a visitor sees multiple experiences across visits, any conversion is always attributed to the last experience that the visitor saw. As mentioned, the visit count increments for each experience that the visitor saw. This can artificially depress the per-experience conversion rates when viewing experiences under the **[!UICONTROL Targeted]** dimension in [!DNL Adobe Analytics] reports.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-viewing-reports.md}}
