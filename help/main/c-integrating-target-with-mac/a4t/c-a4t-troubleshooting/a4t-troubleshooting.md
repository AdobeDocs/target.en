---
keywords: analytics tracking server;A4T;analytics segments;report suites;incorrect data;orphaned;sdid;VisitorAPI.js;mboxMCSDID;phantom;unspecified
description: Explore common issues customers have encountered when using Analytics for [!DNL Target] (A4T).
title: Troubleshoot the Analytics and [!DNL Target] integration (A4T)
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate, Experienced
exl-id: 7d155cbe-e799-43b5-afc2-1aea43f432ba
TQID: 'https://experienceleague.adobe.com/R-gDENE45OcDN1OmptsqpH3iMF9f2pllHJbJl2Vmk2o'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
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
---
# Troubleshoot the Analytics and [!DNL Target] integration (A4T) {#troubleshoot-a4t}

>[!BEGINSHADEBOX]

**On this page:** Learn how to resolve common issues that occur when [!DNL Adobe Analytics] is used as the reporting source for [!DNL Adobe Target] (A4T).

>[!ENDSHADEBOX]

This page describes common issues encountered with A4T, with the cause or the checks to perform for each one. Each issue below starts with a short answer. Expand an issue for the details.


+++ Activities are listed as "unspecified" in Analytics

**Classification is not complete, the report suite has no hits yet, or the classification call failed.**

Several reasons can cause data to show as "unspecified":

* Classification in [!DNL Target] has not fully processed. Classification generally takes from 24 through 72 hours after the first save.
* The report suite does not contain any data, but [!DNL Target] has tried to classify hits. [!DNL Target] cannot classify data until the first hit occurs. Ensure that the report suite has had at least one hit.
* The classification call from [!DNL Target] to [!DNL Analytics] failed. [Contact Customer Care](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C) for assistance.

If the "unspecified" row is broken down by the **[!UICONTROL Analytics for Target]** dimension and it lists no activity IDs, everything is classified properly. If activity IDs are listed, a classification issue is indicated.

>[!NOTE]
>
>Data sometimes displays correctly in reports, but then reverts to "unspecified" because a new activity was added that has not completed classification. Classification generally takes from 24 through 72 hours after the first save.
>
>No data is lost when listed as "unspecified". The data is properly assigned to the appropriate activity or experience after the classification runs.

+++

+++ An "Unspecified" row with many events in A4T activity reports

**This is expected with metrics that are not [!DNL Target]-specific.**

An "[!UICONTROL Unspecified]" events row can be shown in a report, depending on the metric used to display the data.

Typically, this row displays when a common metric that is not [!DNL Target]-specific is chosen in the report (for example, **[!UICONTROL Page Views]**, **[!UICONTROL Visits]** or **[!UICONTROL Unique Visitors]**). In this case, the "[!UICONTROL Unspecified]" row includes all the page views, visits and unique visitors that are not associated with [!DNL Target] activities.

That row has no [!DNL Target]-associated information (for example, no visitors, visits or impressions). For more information, see ["Unspecified," "None," "Other," and "Unknown" in reporting](https://experienceleague.adobe.com/docs/analytics/technotes/unspecified.html?lang=en) in the *Analytics tech notes*.

When a [!DNL Target]-specific metric is chosen in the report, the "[!UICONTROL Unspecified]" row does not display. The only way to avoid the row in the report altogether is to set a [!DNL Target] call on every request sent from that page, which is not common or necessary.

+++

+++ Estimated lift in revenue metric does not show correct data

**Lift and confidence are available only in [!DNL Target] reports.**

Lift and confidence details are not available in [!DNL Analytics]. They are, however, available in the [!DNL Target] reports.

+++

+++ Activities do not appear in Analytics reports

**An [!DNL Analytics] tracking server must be specified.**

A4T activities require an [!DNL Analytics] tracking server to be specified. See [Use an Analytics tracking server](/help/main/c-integrating-target-with-mac/a4t/analytics-tracking-server.md#analytics-tracking-server) to make sure that the tracking server is set up correctly.

>[!NOTE]
>
>A tracking server does not need to be specified during activity creation with at.js version 0.9.1 (or later). The at.js library automatically sends tracking server values to [!DNL Target], so the **[!UICONTROL Tracking Server]** field on the **[!UICONTROL Goals & Settings]** page can be left empty during activity creation.

+++

+++ Analytics segments do not appear in Target

**Check the permissions and the access to [!DNL Analytics] and [!DNL Target].**

Make sure that the following permissions are in place before A4T activities are created:

* Membership in the Web Services Access group in [!DNL Adobe Analytics], to be able to use [!DNL Analytics] as the reporting source for [!DNL Target].
* Membership in one or more [!DNL Experience Cloud] groups that have access to [!DNL Analytics] and [!DNL Target].
* [!DNL Analytics] and [!DNL Target] appear in the Marketing Apps section of the left navigation.

For more information, see [Permissions for A4T](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md).

+++

+++ Bounce rates, bounces and exits metrics appear as positives in reports

**This is a known issue. The lift is shown as if the metrics were positive.**

These metrics appearing as positives in reports is a known issue.

Although these metrics are negative, the lift is shown as if they were positive in the [!DNL Target] reports. For example, even though a lower bounce rate is the aim, a higher bounce rate is shown as the winner with the highest lift. Be aware of these and similar metrics, and of whether an increase or a decrease is preferable, when making decisions based on the reports.

+++

+++ The required report suite does not display

**Only report suites configured for A4T are listed.**

The list of report suites that appears in [!DNL Target Standard/Premium] is the list of report suites that have been configured for [!DNL Analytics] as the reporting source for [!DNL Target] (A4T). Not every available report suite is necessarily listed.

When multiple reporting sources are used, the report suites must also be present in the default reporting source set in [!DNL Target]. If the report suites are not in the default reporting source, the report suites do not display.

If the report suite is still not listed, contact [Client Care](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C) to get it enabled.

+++

+++ Less data in reports than expected

**The supplemental data IDs must match in the [!DNL Target] and [!DNL Analytics] calls.**

Review the implementation, especially on pages where visitors qualify for experiences, and ensure that the supplemental data IDs match in the [!DNL Target] and [!DNL Analytics] calls.

* **at.js 1.x**: In the [!DNL Target] call, the supplemental ID is contained in the `mboxMCSDID` parameter. In the [!DNL Analytics] call, the supplemental ID is contained in the `sdid` parameter.
* **at.js 2.x**: In the [!DNL Target] call, the supplemental ID is returned in the HTTP header as the value for `experienceCloud.analytics.supplementalDataId`. In the [!DNL Analytics] call, the supplemental ID is contained in the `sdid` parameter.

The supplemental ID is examined most easily with the [!DNL Adobe Experience Platform Debugger]. If the debugger is not installed, see [Introduction to the Adobe Experience Platform Debugger](https://experienceleague.adobe.com/docs/platform-learn/tutorials/data-ingestion/web-sdk/introduction-to-the-experience-platform-debugger.html).

![Debugger](/help/main/c-integrating-target-with-mac/a4t/assets/debugger.png)

If there is no supplemental data ID in the [!DNL Target] call, confirm that the [!DNL VisitorAPI.js] file is loaded before [!DNL at.js]. If there is no supplemental data ID in the [!DNL Analytics] call, confirm that the [!DNL Target] call fires before the [!DNL Analytics] call.

For more information, see [Analytics for Target Implementation](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md#a4t-implementation) or contact [Customer Care](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-c-a4t-troubleshooting-a4t-troubleshooting.md}}
