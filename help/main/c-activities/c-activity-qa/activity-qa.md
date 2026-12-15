---
keywords: qa;qa mode; activity qa;qa url;qa urls;preview url;preview urls
description: Learn how to use Adobe [!DNL Target] QA URLs to perform easy end-to-end activity QA with preview links that never change, optional audience targeting, and QA reporting that stays segmented from live activity data.
title: How Do I QA Activities?
feature: Activities
role: User, Developer
level: Intermediate
exl-id: 5c606d61-6d13-4a9b-9a23-4840f1754d3c
TQID: 'https://experienceleague.adobe.com/glE1Kx2xhqagq9v-SgSkdwr6lYwpioe4DlSkLRFQ0jI'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 6efa6b7a-8062-5c41-aef4-b4853cc306ae
    internal-label: Activities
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
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
---
# Get started with Activity QA {#activity-qa}

>[!BEGINSHADEBOX]

**On this page:** Learn how to use Activity QA links to test an activity end to end, review QA reporting, and release yourself from QA mode.

>[!ENDSHADEBOX]

**[!UICONTROL Activity QA]** lets you fully test your [!DNL Adobe Target] activities before launching them live, with preview links that never change, optional audience targeting, and QA reporting that stays separate from live activity data. The **[!UICONTROL Activity QA]** functionality includes:

* **Permanent links:** Share links with team members that never change or require regeneration, regardless of updates made to the experiences or activities.
* **Optional audience targeting:** Test targeting criteria, or ignore them to check the appearance of experiences without having to meet the audience conditions.
* **Separate QA reporting:** Confirm that metrics increment as expected. The QA report data is kept separate from production reporting (for non-A4T reporting).
* **Preview with other activities:** Preview an experience in isolation or with other live activities that satisfy the delivery criteria (page/[!DNL Target] request/audience).
* **Full user journey:** Access your site once with the QA link, then browse the entire site while in **[!UICONTROL Activity QA]**. You remain in **[!UICONTROL Activity QA]** until you end the session or until you use the [QA Target bookmarklet](/help/main/c-activities/c-activity-qa/activity-qa-bookmark.md) to force yourself out. This feature is useful if you have an activity spanning multiple web pages.

  >[!NOTE]
  >
  >This functionality is true for at.js implementations with version 2.*x* or later. For at.js 1.*x* implementations, this functionality is true only if the visitor's browser does not block third-party cookies.

## Access and share a QA URL {#section_1C59BAA247B247BDB125D1BE8EAD4547}

Activity QA links let you and your team view each experience of an activity on your site before the activity goes live. The QA traffic is reported separately from live traffic, so testing does not affect your live reports.

1. From the **[!UICONTROL Overview]** page of the activity, click **[!UICONTROL Activity QA]**.

   ![Activity QA button in the Activity Location section of the Overview page](../assets/activity-qa.png)

1. Set **[!UICONTROL Match audience rules to see experiences]** to choose whether testers must qualify for the audience. Turn it on to confirm that your audience matching works, or off to check the look and feel of the activity.

   * **On:** Testers must meet the targeting requirements to see the experiences. For Experience Targeting (XT) activities, a single activity URL is provided, and the experience you see depends on the targeting rule that you qualify for.
   * **Off:** The links show the experiences regardless of whether you qualify. You can switch between the two settings at any time during QA.

   ![Activity QA window with the two settings and the QA URL of each experience](../assets/activity-qa-1.png)

1. Set **[!UICONTROL Show default content for all other activities]** to choose whether other live activities appear on the page.

   * **On:** Default content is shown for all other activities. The preview is shown in isolation, without considering the other live activities on the same page/[!DNL Target] request.
   * **Off:** If there are collisions between the activity you are testing and other live activities, [normal priority rules](/help/main/c-activities/priority.md#priority) apply, so you might not see the activity that you intend to QA. Metrics increment for the viewed activities, but only in the QA reporting environment.

1. Click **[!UICONTROL Done]** to save your changes.

1. Share the activity link URLs with members of your organization for testing.

   Each link URL (for Experience A, Experience B, and so forth) starts the user journey from the corresponding experience. Only one URL is generated per experience, even if the experience spans multiple pages (template testing or multi-page testing).

   Links never expire, and changes to an activity or experience do not require you to resend them. However, if you apply a different audience from the **[!UICONTROL Audience Library]** instead of editing the activity, a new link is generated that you must share again.

1. Click the URL of an experience, then browse your site normally to see the experiences on multiple pages (if multiple pages exist).

   You can navigate the site to see the other pages because **[!UICONTROL Activity QA]** mode persists across pages. This is true for at.js implementations with version 2.*x* or later. For at.js 1.*x* implementations, this is true only if the visitor's browser does not block third-party cookies.

1. To see the reports generated from the activity link URLs, access the **[!UICONTROL Reports]** page of the activity, click the **[!UICONTROL Settings]** icon (  ![icon_gear image](assets/icon_gear.png) ), then select **[!UICONTROL QA Mode Traffic]** from the **[!UICONTROL Environment]** drop-down list.

   ![QA Mode Traffic option in the Environment list of the Reports settings](../assets/activity-qa-2.png)

## Exit Activity QA mode

**[!UICONTROL Activity QA]** mode persists until you exit it. After you browse a website in **[!UICONTROL Activity QA]**, you remain in QA mode until your [!DNL Target] session expires or you force yourself out. You must exit before you can view your site like a typical visitor.

### at.js 2.*x*

If your site has at.js 2.*x* deployed, use the [Target QA bookmarklet](/help/main/c-activities/c-activity-qa/activity-qa-bookmark.md) to force yourself out of **[!UICONTROL Activity QA]**. Loading a page on your site with an empty value, as described in the next section, does *not* remove the QA cookie from the browser when at.js 2.*x* is deployed.

### at.js 1.*x*

If your site has at.js 1.*x* deployed, in addition to using the [Target QA bookmarklet](/help/main/c-activities/c-activity-qa/activity-qa-bookmark.md), you can manually force yourself out by loading a page on your site with the `at_preview_token` parameter set to an empty value. For example:

`https://www.mysite.com/?at_preview_token=`

### [!DNL Adobe Experience Platform Web SDK]

If your site has the [[!UICONTROL Platform Web SDK]](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html){target=_blank} deployed, you can manually force yourself out by loading a page on your site with the `at_qa_mode` parameter set to an empty value. For example:

`https://www.mysite.com/?at_qa_mode=`

## Considerations {#section_B256EDD7BFEC4A6DA72A8A6ABD196D78}

### Availability and limits {#availability}

+++ Automated Personalization experience preview URLs

**[!UICONTROL Activity QA]** is now available for all [!DNL Target] activity types, so the "Preview Automated Personalization activities with experience preview URLs" feature is no longer necessary.

+++

+++ Analytics as the reporting source (A4T)

**[!UICONTROL Activity QA]** URLs are available with activities with [Analytics as the reporting source](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T). Hits generated while performing QA using **[!UICONTROL Activity QA]** flow to the same report suite where the activity data flows even after the activity goes live.

+++

+++ Archived or ended activities

**[!UICONTROL Activity QA]** does not display content for archived activities or activities that are past their end dates. If you deactivate an ended activity, you must save the activity again for **[!UICONTROL Activity QA]** to work.

+++

+++ Imported activities

Activities imported into [!DNL Target Standard/Premium] (from [!DNL Target Classic], for example) do not support QA URLs.

+++

+++ Auto-Allocate and Recommendations models

In **[!UICONTROL Auto-Allocate]** and **[!UICONTROL Recommendations]** activities, the model is not affected by the visits captured in **[!UICONTROL Activity QA]**.

+++

### Links and browsing {#links-and-browsing}

+++ Activities with a "URL is" condition

If you specified "URL is" while creating the activity in the [refinements in the Form-based Composer](/help/main/c-experiences/form-experience-composer.md) or the [page delivery options in the Visual Experience Composer](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md), the QA URL does not work, because **[!UICONTROL Activity QA]** appends URL parameters. To solve this issue, click the QA URL to go to your site, remove the appended parameters from the URL, then load the new URL.

+++

+++ Browsers that block third-party cookies (at.js 1.*x*)

If you have at.js 1.*x*, **[!UICONTROL Activity QA]** mode does not persist across pages if you use Safari or another browser that blocks third-party cookies. In these cases, you must add the preview parameters to each URL you navigate to. The same is true if you have implemented [CNAME](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/implement-cname-support-in-target.html){target=_blank}.

+++

+++ Activities with multiple experience audiences

If an activity uses multiple experience audiences (for example, a US and UK site that are included in the same activity), QA links are not generated for the four combinations (Experience A/US Site, Experience A/UK Site, Experience B/US Site, Experience B/UK Site). Only two QA links (Experience A and Experience B) are created, and users must qualify for the appropriate audience to see the page. A UK QA person cannot see the US site.

+++

+++ Multi-page activities

The **[!UICONTROL Target QA Mode]** UI shows only the first URL of an experience in a multi-page activity. The assumption is that you are creating a journey test and you move from URL1 to URL2. However, if you want to go to URL2 independently, copy all the URL parameters provided for URL1 and apply them to URL2 after placing a "?" as you see in URL1.

+++

### Preview links that do not load {#preview-not-loading}

+++ Too many saved activities

**[!UICONTROL Activity QA]** preview links for saved activities might not load if there are too many saved activities in your account. Retry the preview links. To prevent this issue from recurring, archive saved activities that are no longer actively used.

+++

+++ Double-encoded preview parameters

All `at_preview` parameters and values are already URL encoded. Most of the time, everything works as expected. However, some customers use load balancers or web servers that try to encode the query string parameters again.

With this double encoding, [!DNL Target] cannot extract the correct token value when it tries to decode `at_preview_token`, so the preview does not work.

[!DNL Adobe] recommends that you talk to your IT team to ensure that all preview parameters are allowlisted so that these values are not transformed in any way.

The following table lists the parameters that can be allowlisted in your domain:

| Parameter | Type | Value | Description |
|--- |--- |--- |--- |
|`at_preview_token`|Encrypted string|Mandatory; no default value|An encrypted entity that contains the list of campaign IDs that can be executed in QA mode.|
|`at_preview_index`|String|Empty|Format of the parameter is `<campaignIndex>` or `<campaignIndex>_< experienceIndex>`<br>Both indexes start with 1.|
|`at_preview_listed_activities_only`|Boolean (true/false)|Default value: false|If "true," all campaigns specified in the `at_preview_index` parameters are processed.<br>If "false," all the campaigns from the page are processed, even if they were not specified in the preview token.|
|`at_preview_evaluate_as_true_audience_ids`|String|Empty|Underscore-separated ("_") list of segment IDs that should always (at targeting and reporting level) be evaluated as "true" in the scope of the [!DNL Target] request.|
|`_AT_Debug`|String|Window or console|Console logging or new window.|
|`adobe_mc_ref`|||Passes the referring URL of the default page to the new page. When used with `AppMeasurement.js` version 2.1 (or later), [!DNL Adobe Analytics] uses this parameter value as the referring URL on the new page.|
|`adobe_mc_sdid`|||Passes the [!DNL Supplemental Data Id] (SDID) and [!DNL Experience Cloud Org Id] from the default page to the new page. Passing these IDs allows **[!UICONTROL Analytics for Target]** (A4T) to "stitch" together the [!DNL Target] request on the default page with the [!DNL Analytics] request on the new page.|

+++

## Target JavaScript library [!UICONTROL QA Mode] compatibility {#compatibility}

[!DNL Target] supports the following JavaScript libraries:

* [at.js 1.x](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/at-js/how-atjs-works.html)
* [at.js 2.x](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/at-js/how-atjs-works.html)
* [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html)

The following table lists the various activity types and indicates whether **[!UICONTROL Activity QA]** mode is supported for each library:

|Activity type|at.js 1.x|at.js 2.x|Platform Web SDK|
| --- | --- | --- | --- |
|**[!UICONTROL A/B Test]**|Yes|Yes|Yes|
|**[!UICONTROL Auto-Allocate]**|Yes|Yes|Yes|
|**[!UICONTROL Auto-Target]**|Yes|Yes|Yes|
|**[!UICONTROL Automated Personalization]** (AP)|Yes|Yes|Yes|
|**[!UICONTROL Experience Targeting]** (XT)|Yes|Yes|Yes|
|**[!UICONTROL Multivariate Test]** (MVT)|Yes|Yes|Yes|
|**[!UICONTROL Recommendations]**|Yes|Yes|Yes|

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-c-activity-qa-activity-qa.md}}
