---
keywords: Targeting;AP reports;automated personalization reports;auto-target;auto target;auto target report;auto-target report;personalization;insights;automated segments;faq;frequently asked questions;important attributes
description: Learn how to use the specialized reports for Automated Personalization (AP) and Auto-Target (AT) activities - Automated Segments and Important Attributes.
title: How Do I Use the Personalization Insights Reports?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="See what's included in Target Premium."
feature: Reports
role: User
level: Intermediate
exl-id: 89295d95-f179-4277-ae63-453350e1bba8
TQID: 'https://experienceleague.adobe.com/qDaIhyfV-m3oHJArqg8TKMAe-k5QwjEUjGzhZrPSTEI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
subfeature_v2:
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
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

# Get started with [!UICONTROL Personalization Insights] reports {#get-started-personalization-insights}

>[!BEGINSHADEBOX]

**On this page:** Learn what the **[!UICONTROL Personalization Insights]** reports show, when they are available, how to access them, and how to interpret the attributes they display.

>[!ENDSHADEBOX]

Two specialized reports are available to users of **[!UICONTROL Automated Personalization]** (AP) and **[!UICONTROL Auto-Target]** (AT) activities: the [**[!UICONTROL Automated Segments]** report](/help/main/c-reports/c-personalization-insights-reports/automated-segments-report.md) and the [**[!UICONTROL Important Attributes]** report](/help/main/c-reports/c-personalization-insights-reports/important-attributes-report.md). Together, they provide more information on how the [!DNL Target] personalization models behind your AP and AT activities personalize visitor traffic. The [Random Forest algorithm](/help/main/c-activities/t-automated-personalization/algo-random-forest.md) is the basis for these models.

Two **[!UICONTROL Personalization Insights]** reports are available:

| Report | Details |
|--- |--- |
|**[!UICONTROL Automated Segments]**|Different visitors respond differently to the offers and experiences in your AP or AT activity. This report shows how different automated segments defined by the [!DNL Target] personalization models responded to the offers and experiences in the activity.|
|**[!UICONTROL Important Attributes]**|In different activities, different attributes are more, or less, important to how the model decides to personalize. This report shows the top attributes that influenced the model and their relative importance.|

The reports explain how the [!DNL Target] personalization models decided to send which visitor to what piece of content. For this reason, they reflect only a sub-segment of all the traffic served by your AP or AT activity: the traffic that used the personalization model. The reports do not consider control traffic or traffic that is served by the overall winner model.

## Considerations

Consider the following when using **[!UICONTROL Personalization Insights]** reports:

* AP and AT activities are available as part of the [[!DNL Target Premium] solution](/help/main/c-intro/intro.md#premium). They are not included with [!DNL Target Standard] without a [!DNL Target Premium] license.

* **[!UICONTROL Personalization Insights]** reports are available only for AP and AT activities that are configured as follows:

  * [!DNL Target] reporting > **[!UICONTROL Conversion]**

    For example:

    ![Target reporting > Conversion](/help/main/c-reports/assets/conversion.png)

  * [!DNL Analytics] reporting > [!DNL Conversion]

    For example:

    ![Analytic Reporting > Conversion](/help/main/c-reports/assets/analytics-reporting-conversion.png)

  * [!DNL Analytics] reporting > **[!UICONTROL Use an Analytics metric]** > **[!UICONTROL Maximize Visit Conversion Rate]**

    For example:

    ![Use an Analytics metric > Maximize Visit Conversion Rate](/help/main/c-reports/assets/maximize-visit-conversion-rate.png)

* Activities where the optimization goal was changed to conversion from revenue after the activity was already live are also not supported.

* **[!UICONTROL Personalization Insights]** reports are available only if the **[!UICONTROL Primary Goal]** is selected from the **[!UICONTROL Report Metric]** drop-down list.

* **[!UICONTROL Personalization Insights]** reports are supported in the [default environment](/help/main/administrating-target/hosts.md) only.

* **[!UICONTROL Personalization Insights]** reports are generated only for activities that are in the **[!UICONTROL Live]** status and have been activated and receiving traffic for at least 15 days.

## Access the reports {#access-the-reports}

Both reports are available from the **[!UICONTROL Reports]** tab of the activity, 15 days after the activity is activated.

1. Click **[!UICONTROL Activities]**, then click the desired [Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md#automated-personalization-overview) or [Auto-Target](/help/main/c-activities/auto-target/auto-target-to-optimize.md) activity from the list.

   To filter a long list of activities, see [Display a report](/help/main/c-reports/reports.md#section_C4591A32F6D04C95A1AD5A377C27C28B).

1. Click **[!UICONTROL Reports]**.

    ![Target reporting > Conversion](/help/main/c-reports/assets/personalize_report.png)

1. The [Automated Personalization Summary](/help/main/c-reports/personalization-reports/reports-ap.md) or [Auto-Target Summary](/help/main/c-reports/personalization-reports/auto-target-summary-report.md) report displays, which provides information about the performance of your activities, represented by the first screen icon. The two additional icons represent the two **[!UICONTROL Personalization Insights]** reports: **[!UICONTROL Automated Segments]** ( ![Automated Segments report](/help/main/assets/icons/AutomatedSegment.svg) ) and **[!UICONTROL Important Attributes]** ( ![Important Attributes icon](/help/main/assets/icons/ViewList.svg) ). **[!UICONTROL Auto-Target]** has an additional graph icon for the graphical view of the **[!UICONTROL Summary]** report.

   >[!IMPORTANT]
   >
   >The **[!UICONTROL Personalization Insights]** reports are not available until at least 15 days after you have activated your activity. During this initial period, you cannot access the reports or click their icons. After 15 days have passed, the reports are available, assuming there is sufficient personalized traffic in your activity.

    ![Target reporting > Conversion](/help/main/c-reports/assets/personalize_report_2.png)

1. After 15 days from activating the activity, click the icon of the report that you want to view.

1. Select the desired date range.

   Unlike the **[!UICONTROL Summary]** report (performance reporting), **[!UICONTROL Personalization Insights]** is available only for fixed date ranges, which you can access from the **[!UICONTROL Preset Date Range]** drop-down list. These fixed date ranges allow **[!UICONTROL Personalization Insights]** to use a large enough range of data to reduce the likelihood that you derive insights from a short-lived pattern in your activity.

   You can choose two settings for your date range: the **End Date** and the **Duration**. The **Start** date is greyed out because it changes automatically based on your selections for the end date and the duration.

1. Review the report data.

1. (Optional) Click the **[!UICONTROL Download]** ( ![Download icon](/help/main/assets/icons/Download.svg) ) icon to [download the report in CSV format](/help/main/c-reports/c-report-settings/report-settings.md#report-toolbar) for analysis in Excel and other tools.

   The report in the UI contains select information, while the CSV download contains additional details. The details of each report are described on its own page.

## Interpret attributes in [!UICONTROL Personalization Insights] {#section_B5C45E723EC941BDA2A7A642EEB30E4D}

There are two types of attributes represented in **[!UICONTROL Personalization Insights]** reports that are used in your AP or AT models:

* **Attributes automatically collected by Target:** [!DNL Target] uses a base data set to build its personalization algorithms in AP and AT activities that are reflected in **[!UICONTROL Personalization Insights]**. See [Data Collection for Target's Personalization Algorithms](/help/main/c-activities/t-automated-personalization/ap-data.md) for data types, example attributes, and their **[!UICONTROL Personalization Insights]** naming convention. Although these attributes are considered, an individual activity's models might not use all of them in the final model.
* **Attributes passed to Target:** See [Uploading Data for the Target Personalization Algorithms](/help/main/c-activities/t-automated-personalization/uploading-data-for-the-target-personalization-algorithms.md).

[!DNL Target] provides many ways for you to pass in additional data to enrich the base data set used to build its personalization algorithms in AP and AT activities:

| Data Type | Description | Data Type Naming Convention |
|--- |--- |--- |
|Profile Attributes, including profile scripts, Profile Update API, and in-page profile attributes|Any information you have decided to include in the [!DNL Target] user profile.<br>This information could come from profile scripts, information uploaded using the Profile Update API, or in-mbox profile parameters prefixed with "profile."|`Custom - Profile - [parameter name]`|
|Page Parameters (also called "mbox parameters")|Name/value pairs passed in directly through page code that are not stored in the visitor's profile for future use.|`Custom - Mbox Parameter - [parameter name]`|
|Customer Attributes|Customer attributes let you upload visitor profile data via FTP to the Experience Cloud. Once uploaded, you can use the data in [!DNL Adobe Analytics] and [!DNL Adobe Target].|`Custom - Customer Attributes - [parameter name]`|
|Shared Audiences ([!DNL Adobe Audience Manager] or [!DNL Adobe Analytics])|Audiences created through [!DNL Adobe Audience Manager] or [!DNL Adobe Analytics] and shared with [!DNL Target].|`Custom - Experience Cloud Segment - [segment name]`|
|Shared Audiences ([!DNL Adobe Experience Platform]/[!DNL Real-time CDP])|Audiences created through [!DNL Adobe Experience Platform]/[!DNL Real-time CDP] and shared with [!DNL Target] via Destinations.|`Custom - Adobe Experience Platform Segment - [segment name]`|
|Shared Attributes ([!DNL Adobe Experience Platform]/[!DNL Real-time CDP])|Attributes created through [!DNL Adobe Experience Platform]/[!DNL Real-time CDP] and shared with [!DNL Target] via Destinations. This feature is currently in Beta.|`Custom - Adobe Experience Platform Attribute - [attribute name]`|
|In-Activity Reporting Audiences/Segments|Audiences defined in your AP or AT activity during setup in "Goals & Metrics."|`Custom - Reporting Segment - [segment name]`|

## Frequently asked questions

The following questions apply to both **[!UICONTROL Personalization Insights]** reports.

+++ Why are the Personalization Insights reports not available yet for my activity?

There are several reasons why the **[!UICONTROL Personalization Insights]** reports might not yet be available for your activity:

* Fewer than 15 days have passed since you activated the activity.
* Your activity has not had sufficient traffic during the specified time frame. After 15 days have passed, the reports are available if there is [sufficient personalized traffic](/help/main/c-activities/auto-target/auto-target-to-optimize.md#section_BA4D83BE40F14A96BE7CBC7C7CF2A8FB) in your activity to build the personalization models.
* Your activity has a revenue optimization goal. At this time, **[!UICONTROL Personalization Insights]** is available only for conversion optimization goal activities. Adobe will be adding support for revenue optimization goal activities in a future release.

+++

+++ What is an attribute?

An attribute is information about a visitor or their specific visit that the personalization algorithms use to learn how to personalize traffic. For example, an attribute might be the browser type, the location, or the time of day of the visit.

For more information about what attributes [!DNL Target] uses in its personalization models, see [Data Collection for Target's Personalization Algorithms](/help/main/c-activities/t-automated-personalization/ap-data.md). For more information about how to upload new attributes into [!DNL Target] to use in its personalization models, see [Methods to get Data into Target](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html){target=_blank}.

+++

+++ Is the information in the reports the same as in the CSV download?

No, the UI report contains select information. The CSV download contains additional details. The **[!UICONTROL Automated Segments]** report download includes additional automated segments beyond the top segments included in the UI, along with how those segments performed against your offers or experiences. The **[!UICONTROL Important Attributes]** report download includes the top 100 visitor attributes and their relative importance, while the UI includes only the top 10 visitor attributes.

+++

+++ Can I see Personalization Insights for a custom date range?

No. **[!UICONTROL Personalization Insights]** reporting (both **[!UICONTROL Automated Segments]** and **[!UICONTROL Important Attributes]**) is available only for fixed date ranges. These fixed date ranges allow **[!UICONTROL Personalization Insights]** to use a large enough range of data to reduce the likelihood that you derive insights from a short-lived pattern in your activity. You can select these durations for any end date, where there is enough data in the activity to satisfy the duration.

+++

+++ How is Personalization Insights created?

**[!UICONTROL Personalization Insights]** is created using an Adobe patent-pending technique called MAGIX (Model Agnostic Globally Interpretable Explanations). You can learn more about MAGIX in the Adobe research team's published paper on the [arXiv.org website](https://arxiv.org/abs/1706.07160).

+++

+++ Why do offers or experiences with a lower conversion rate receive more traffic for a certain automated segment?

There are several potential reasons why you might see more visits to a lower-conversion offer or experience within an automated segment:

* A small number of views for some or all of the offers or experiences for a certain automated segment.
* Lower-volume activities in which certain offers or experiences do not have models built.
* Lower-volume activities in which models were built sooner for some offers or experiences than others. For example, suppose an additional model was built on day 22, and you are looking at data from days 10 to 24.
* Targeting rules on a specific offer that limit which visitors can see which offers or experiences.
* There are no confidence intervals in the insight reporting. However, if conversion rates are close enough, the model might serve traffic so that it is higher in the point amount, but they are not statistically different numbers.

Each individual is served based on their total profile. However, the **[!UICONTROL Personalization Insights]** reports generalize this behavior to make it more interpretable by a human. As a result, segments are not mutually exclusive, which can lead to individual segments displaying this type of behavior because the same person can appear in multiple segments.

+++

+++ How can I use the information in Personalization Insights?

* Discover new audiences to target: if you see a particular automated segment that performs well, you might consider creating an audience so you can reuse that segment in other reports.
* Test your hypotheses of what type of visitors respond to which of your experiences.
* Derive insight into what content worked for what kind of visitors: what offers were responsible for lift across which visitors.
* Identify underperforming content.
* Understand what attributes were most critical to how the model learned.
* See which attributes are used in the personalization models and how important they are.
* Identify opportunities for additional data points you can pass into [!DNL Target] to further inform your personalization.

+++

+++ How long does data for Automated Personalization (AP) and Auto-Target models persist?

**[!UICONTROL Automated Personalization]** (AP) and **[!UICONTROL Auto-Target]** models are trained on the last 45 days of user behavior (user profiles, impression events, and conversion events) for the activity.

AP and AT models retain user behavior, training records, and model decision data for 90 days to produce **[!UICONTROL Insights]** reports. After 90 days, training records and model decisions are discarded. AP and AT models also retain aggregated experience and offer-level impression and conversion data for reporting purposes for two years. This data is aggregate-level data only and does not contain any individual-level profile data.

+++

## Training video: Using the Personalization Insights reports ![Tutorial badge](/help/main/assets/tutorial.png)

>[!VIDEO](https://video.tv.adobe.com/v/25601/)

For more information, see [Using the Personalization Insights Reports in Adobe Target](https://helpx.adobe.com/target/kt/using/personalization-insights-report-feature-video-use.html).

## Adobe blogs

* Part 1: [Taking the Mystery Out of the Magic of AI-Driven Personalization](https://theblog.adobe.com/taking-mystery-magic-ai-driven-personalization-part-1/)
* Part 2: [A Peek Behind the Curtain of AI for Personalization in Adobe Target](https://theblog.adobe.com/a-peek-behind-the-curtain-of-ai-for-personalization-in-adobe-target/)
* Part 3: [MAGIX — the Solution to the Black Box Issue of AI-Driven Personalization](https://theblog.adobe.com/magix-the-solution-to-the-black-box-issue-of-ai-driven-personalization/)

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-c-personalization-insights-reports-personalization-insights-reports.md}}
