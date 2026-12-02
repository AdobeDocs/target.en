---
keywords: a4t;analytics;analytics for target;analytics reporting source;adobe analytics as the reporting source for target;atjs;at.js;adobe experience platform web sdk;platform web sdk;platform sdk
description: Use [!DNL Analytics] for [!DNL Target] (A4T) to create activities based on [!DNL Analytics] conversion metrics and audience segments and use [!DNL Analytics] reports to examine results.
title: Get started with A4T
feature: Analytics for Target (A4T)
role: User, Admin
level: Beginner, Intermediate
exl-id: 5bb80b03-8209-4932-a838-0e11c5865133
TQID: 'https://experienceleague.adobe.com/KZaqBS6BDJwdXJ3x1ltBoRS6eeCr4POuSp9Bkhqt1-8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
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
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
---
# Get started with A4T {#get-started-a4t}

>[!BEGINSHADEBOX]

**On this page:** Learn what [!DNL Analytics for Target] (A4T) is, what it brings to activity reporting, which activity types support it, and how A4T reports display in [!DNL Target].

>[!ENDSHADEBOX]

[!DNL Adobe Analytics for Target] (A4T) is a cross-solution integration that allows [!DNL Target] activities to rely on [!DNL Analytics] conversion metrics and audience segments, and allows the results to be examined in [!DNL Analytics] reports. When [!DNL Analytics] is the reporting source of an activity, the reporting and segmentation of that activity depend entirely on [!DNL Analytics] data collection.

## Overview {#section_92B66069210C40DBA937790E8CC596CF}

The [!DNL Analytics for Target] integration between [!DNL Analytics] and [!DNL Target] provides analysis and time-saving tools for an optimization program.

Using [!DNL Analytics] data in [!DNL Target] provides three primary benefits:

* Marketers can apply [!DNL Analytics] success metrics or reporting segments to [!DNL Target] activity reports at any time, so not everything needs to be specified before the activity runs.
* A single source of data removes the variance that occurs when data is collected in two separate systems.
* The existing [!DNL Analytics] implementation collects all the required data, so mboxes do not need to be implemented on pages solely to collect data for reports.

All [!DNL Analytics] metrics, including custom and calculated metrics, are available in [!DNL Target] and in the **[!UICONTROL Target Activities]** report in [!DNL Analytics]. The only exception is the calculated metrics for **[!UICONTROL Lift & Confidence]**, which are not supported. Any segment available in [!DNL Analytics] can also be applied in both solutions. A metric or an audience can be applied to the report in [!DNL Target] after the activity has started, or even after it has completed.

Once the classification period has passed, data appears in these reports approximately one hour after it is collected from the website. All metrics, segments and values in the reports come from the report suite that was selected when the activity was set up.

The implementation of A4T with at.js and the [!DNL Adobe Experience Platform Web SDK] is described in [Analytics for [!DNL Target] implementation](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md).

## Considerations {#a4t-considerations}

Review the following points before using A4T as the reporting source of an activity:

* Using [!DNL Analytics] as the reporting source for [!DNL Target] requires that both the user and the company have access to [!DNL Analytics] and to [!DNL Target]. To obtain either solution, [contact the account representative](/help/main/cmp-resources-and-contact-information.md#concept_34A1CA16F2244D42930BB77846A5ABBB).
* The reporting source is set for each activity. [!DNL Target] continues to collect data for reporting, so [!DNL Target] data remains available when an activity is based on data collected by [!DNL Target].
* Each activity uses a single reporting source. Data cannot be collected for the same activity from both sources.
* With A4T, all the success metrics available to an activity are [!DNL Analytics] metrics. With at.js, however, the goal metric can be based on an mbox call. For example, the out-of-the-box click-tracking capabilities of [!DNL Target] can be used with A4T, so no [!DNL Analytics] click-tracking code needs to be implemented.
* In the [!DNL Target] UI, the reporting of an A4T activity displays [!DNL Analytics] data. For example, the **[!UICONTROL Visitor]** metric is the [!DNL Analytics] **[!UICONTROL Visitor]** metric, not the [!DNL Target] **[!UICONTROL Visitors]** metric, which is now called **[!UICONTROL Entrants]**. This difference is most significant for the basic traffic metrics (**[!UICONTROL Visitors]**, **[!UICONTROL Visits]**, **[!UICONTROL Page Views]**) and for conversion metrics.
* Existing [!DNL Target] activities continue to use [!DNL Target] data collection, and enabling A4T does not affect them.
* An activity can use only one mbox-based metric with A4T.
* A server-to-server call from [!DNL Target] to [!DNL Analytics] sends the activity and experience information to [!DNL Analytics]. The integration does not add server calls for either [!DNL Target] or [!DNL Analytics].

  In some situations, the classification from [!DNL Target] to [!DNL Analytics] fails, so activities do not show data in [!DNL Analytics]. For troubleshooting, see [Troubleshoot the Analytics and Target integration (A4T)](/help/main/c-integrating-target-with-mac/a4t/c-a4t-troubleshooting/a4t-troubleshooting.md). For further assistance, [contact Client Care](/help/main/cmp-resources-and-contact-information.md#concept_34A1CA16F2244D42930BB77846A5ABBB).

## Supported activity types {#section_F487896214BF4803AF78C552EF1669AA}

The following table lists the activity types that support A4T with the [!DNL Adobe Experience Platform Web SDK] or at.js:

| Activity type | A4T compatible | Notes |
|--- |--- |--- |
|[A/B activity with manual traffic split](/help/main/c-activities/t-test-ab/test-ab.md)|Yes||
|[A/B activity with Auto-Allocate](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md)|Yes|See [A4T support for Auto-Allocate and Auto-Target activities](/help/main/c-integrating-target-with-mac/a4t/a4t-at-aa.md).|
|[A/B activity with Auto-Target](/help/main/c-activities/auto-target/auto-target-to-optimize.md)|Yes|A4T support for Auto-Target activities is available for both the [!DNL Platform Web SDK] and at.js.|
|[Experience Targeting (XT)](/help/main/c-activities/t-experience-target/experience-target.md)|Yes||
|[Multivariate test (MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md)|Yes|The **[!UICONTROL Element Contribution]** report requires an mbox-based goal metric. The **[!UICONTROL Element Contribution]** report does not currently support [!DNL Analytics] metrics.|
|[Automated Personalization (AP) activity](/help/main/c-activities/t-automated-personalization/automated-personalization.md)|No||
|[Recommendations activity](/help/main/c-recommendations/recommendations.md)|Yes||
|[Any activity using a redirect offer](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md)|Yes||

Not all activity types support A4T yet, so keep or implement the important conversion mboxes, such as the `orderConfirmPage` mbox.

## Examples of A4T reports {#section_F0A43A1CB2F04E8282B909E4D7034361}

A4T reports are available in [!DNL Target], and they can also be opened in [!DNL Analytics].

To view A4T reports in [!DNL Target], click **[!UICONTROL Activities]**, click an activity that uses [!DNL Analytics] as its reporting source, then click the **[!UICONTROL Reports]** tab.

>[!NOTE]
>
>The **[!UICONTROL Reporting Source]** drop-down list at the top of the **[!UICONTROL Activities]** page displays only the activities that use A4T.

To toggle between the **[!UICONTROL Table View]** and the **[!UICONTROL Graph View]** of the report, click the corresponding icon at the upper right of the report.

The following illustration shows the **[!UICONTROL Graph View]** of an A4T report, with the **[!UICONTROL Report Metric]** drop-down list displaying the available [!DNL Analytics] goal metrics:

![Graph View of an A4T report with the Report Metric drop-down list open on the list of Analytics goal metrics](assets/a4t_report_graph2.png)

The following illustration shows the **[!UICONTROL Table View]** of an A4T report:

![Table View of an A4T report with the Unique Visitors, Conversion Rate, Lift and Confidence columns for each experience](assets/a4t_report_graph1.png)

To view the report in [!DNL Analytics] instead of [!DNL Target], click **[!UICONTROL View in Analytics]** at the top of the report.

## Best practices for analysis tutorial {#section_3438E6E77A464424B717A4FD333B84B2}

The [Analytics & Target: Best Practices for Analysis](https://express.adobe.com/page/Lo3Spm4oBOvwF/) tutorial, provided by [!DNL Adobe Experience League], covers the analysis of A4T data.

## Training videos

The following videos contain more information about the concepts on this page.

### Analytics for Adobe Target (A4T) (4:32) ![Overview badge](/help/main/assets/overview.png)

This video explains how to use [!DNL Analytics] as a reporting source in [!DNL Target] to drive the analysis of the optimization program. It covers:

* What A4T is and why to use it
* How A4T works
* The prerequisites of A4T

>[!VIDEO](https://video.tv.adobe.com/v/17384)

### Analytics / Adobe Target Integration (A4T) (40:33) ![Tutorial badge](/help/main/assets/tutorial.png)

This video is a recording of "[Office Hours](/help/main/cmp-resources-and-contact-information.md#concept_58EA30379D3B48C4848BA2A8C464A5B7)," an initiative led by the Adobe Customer Care team. It covers:

* How to set up the integration and validate that it works
* How the integration works
* The ideal reports to use in Analytics
* Answers to common questions about A4T

[Analytics/Target Integration (A4T) Office Hours](https://helpx.adobe.com/customer-care-office-hours/target/analytics-target-A4T-integration.html)

>[!MORELIKETHIS]
>
>* [Analytics for [!DNL Target] implementation](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md): Contains implementation information for at.js and the Platform Web SDK.
>* [Redirect offers - A4T FAQ](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md)
>* [What is Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/experience-platform/edge/home.html): Contains overview information about the Platform Web SDK.
>* [Target overview](https://experienceleague.adobe.com/docs/experience-platform/edge/personalization/adobe-target/target-overview.html): Contains information specific to [!DNL Target] and the [!DNL Platform Web SDK].

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-a4t.md}}
