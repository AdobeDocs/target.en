---
keywords: faq;frequently asked questions;analytics for target;a4T;redirect;redirect offer;adobe-mc-sdid;adobe_mc_ref
description: Find answers to questions about using redirect offers when using Analytics for [!DNL Target] (A4T). A4T enables Analytics reporting for [!DNL Target] activities.
title: Redirect offers - A4T FAQ
feature: Analytics for Target (A4T)
role: Developer, User
level: Intermediate, Experienced
exl-id: 4706057f-bd8b-4562-94e0-be22b2e19297
TQID: 'https://experienceleague.adobe.com/hB-Umhf7zuD0T13ArxfxId2JA1SAi7siLBdPQklWLmA'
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
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
---
# Redirect offers - A4T FAQ {#a4t-faq-redirect-offers}

>[!BEGINSHADEBOX]

**On this page:** Learn the answers to frequently asked questions about using redirect offers in activities that use [!DNL Analytics] as the reporting source (A4T), including the requirements, the redirect URL parameters and data discrepancies.

>[!ENDSHADEBOX]

This page answers frequently asked questions about using redirect offers when [!DNL Adobe Analytics] is used as the reporting source for [!DNL Adobe Target] (A4T).

## Support and requirements

+++ Support for redirect offers in A4T

[!DNL Analytics for Adobe Target] (A4T) supports [redirect offers](/help/main/c-experiences/c-manage-content/offer-redirect.md#task_33C80CD722564303B687948261484F94) with the following implementations.

| Implementation | Support |
|---|---|
| [!DNL at.js] | Yes. The implementation must meet the minimum requirements listed in "Minimum requirements for redirect offers with A4T" to use redirect offers in activities that use [!DNL Analytics] as the reporting source. |
| [!DNL Adobe Experience Platform Web SDK] | Yes. A4T via the [!DNL Platform Web SDK] supports redirect offers. |

+++

+++ Minimum requirements for redirect offers with A4T

The implementation must meet the following minimum requirements:

* [!DNL Experience Cloud Visitor ID Service]: [!DNL visitorAPI.js] version 2.3.0 or later.
* [!DNL Adobe Analytics]: [!DNL appMeasurement.js] version 2.1.
* [!DNL Adobe Target]: [!DNL at.js] version 1.6.2 or later.

The three libraries must be included on both the page with the redirect offer and the page to which the visitor is redirected.

+++

+++ Support for the Visual Experience Composer and the Form-Based Experience Composer

Yes, both the [[!UICONTROL Visual Experience Composer]](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC) and the [[!UICONTROL Form-Based Experience Composer]](/help/main/c-experiences/form-experience-composer.md) are supported with [!DNL at.js] and with the [!DNL Platform Web SDK], as long as the built-in redirect offers are used.

When custom code is used for the redirect, the two new parameters that are associated with redirect URLs (`adobe_mc_sdid` and `adobe_mc_ref`, explained in [Redirect URL parameters](#redirect-url-parameters)) must be populated.

+++

+++ Custom or HTML redirect offers

No, a built-in redirect offer must be used for activities that use [!DNL Analytics] as the reporting source (A4T). This applies to [!DNL at.js] and to the [!DNL Platform Web SDK]. From the [!DNL Target] perspective, HTML offers are opaque: [!DNL Target] cannot know that a particular piece of HTML contains JavaScript that instantiates a redirect.

+++

## Redirect URL parameters {#redirect-url-parameters}

+++ New query string parameters added to the redirect URLs

The following query string parameters are associated with redirect offers:

| Parameter | Description |
|--- |--- |
|`adobe_mc_sdid`|The `adobe_mc_sdid` parameter passes the Supplemental Data Id (SDID) and Experience Cloud Org Id from the default page to the new page. These IDs allow A4T to "stitch" together the [!DNL Target] request on the default page with the [!DNL Analytics] request on the new page.<br>The expected format to pass sdid in the URL (for hybrid apps or from one app to the website or one website to another) is `ex. adobe_mc_sdid=SDID=123\|MCORGID=123456789@AdobeOrg\|TS=1498569322`|
|`adobe_mc_ref`|The `adobe_mc_ref` parameter passes the referring URL of the default page to the new page. When used with AppMeasurement.js version 2.1 (or later), [!DNL Analytics] uses this parameter value as the referring URL on the new page.|

These parameters are automatically added to the redirect URLs when the built-in redirect offers in the VEC and the Form-Based Experience Composer are used and the Visitor Id service is implemented on the page. When custom redirect code is used in the VEC or the Form-Based Composer, these parameters must be passed with the custom code.

+++

+++ Why the referring URL must be passed to the new page

Suppose that a visitor clicks a link on [!DNL `www.google.com`] to the homepage of a site (`www.mysite.com/index.html`) on which a redirect activity is live, and is then redirected to a new page (`www.mysite.com/index2.html`).

Previously, the [!DNL Analytics] request on the new page reported a referring URL of [!DNL `www.mysite.com/index.html`] instead of [!DNL `www.google.com`]. This caused inaccurate reporting in [!DNL Analytics] associated with the referring URLs (Marketing Channel reports, for example). The reports had lost the fact that the visit came from [!DNL `www.google.com`].

With [!DNL at.js] version 0.9.6 (or later) and [!DNL AppMeasurement.js] 2.1 (or later), the [!DNL Analytics] request on the new page reports a referring URL of [!DNL `www.google.com`].

+++

+++ Web servers stripping the parameters from the URLs

Work with the IT team to have the `adobe_mc_sdid` and `adobe_mc_ref` parameters allowlisted.

+++

+++ Redirect activity without A4T and without the extra parameters

Use a custom-coded redirect if all of the following apply:

* A4T is not used with the redirect activity.
* The Visitor Id service is implemented.
* The parameters must not be automatically added to the URLs.

However, as a best practice, the `adobe_mc_ref` parameter can be kept in the URL to report the referrer information to [!DNL Analytics] correctly.

+++

+++ Double URL encoding of the adobe_mc_ref and adobe_mc_sdid parameters

When A4T and redirect offers are used, [!DNL Target] appends the `adobe_mc_ref` and `adobe_mc_sdid` parameters to the URL. These values are already URL encoded. Most of the time everything works as expected. However, some customers might have load balancers or web servers that try to encode the query string parameters one more time.

With this double encoding, the Visitor API cannot extract the SDID value when it tries to decode the `adobe_mc_sdid` value, and it generates a new SDID. This process leads to incorrect SDID values being sent to [!DNL Target] and [!DNL Analytics], and to an uneven split for redirects in [!DNL Analytics] reports.

[!DNL Adobe] recommends talking to the IT team to ensure that `adobe_mc_ref` and `adobe_mc_sdid` are allowlisted so that these values are not transformed in any way.

+++

## Data discrepancies and counts

+++ Data discrepancies between A4T and Analytics

Some data discrepancies are expected. For more information, see [Expected data variances between Target and Analytics when using and not using A4T](/help/main/c-integrating-target-with-mac/a4t/understanding-expected-data-variances.md).

+++

+++ Minimizing discrepancies in traffic distribution with redirect offers in A4T activities

A limited number of customers have reported higher degrees of variance in traffic distribution when using redirect offers in activities configured with **[!UICONTROL Analytics for Target]** (A4T).

Consider the following:

* An incorrect order of [!DNL Target] and [!DNL Analytics] calls might be responsible for higher degrees of variance.

  The [!DNL Target] call must precede the [!DNL Analytics] call on the source page (where the redirect occurs) and on the destination page (where the redirect ends).

* Ensure that redirect offers are used in A4T redirect activities.
* If there are multiple [!DNL Target] location requests on the source page (where the redirect occurs), [!DNL Adobe] recommends running the redirect activity on the first [!DNL Target] location request.

  Running the redirect activity on the first [!DNL Target] location request reduces the chances of any activity qualifications happening on other [!DNL Target] location requests and getting counted in the report. Visitors who are redirected need not be counted in the reports of other activities, as they do not see the experiences.

+++

+++ Page views counted on the original page and on the redirect page

When at.js version 1.6.3 or later is used, counting page views on both pages is not an issue. This race condition affects only customers who use earlier versions. The [!DNL Target] team maintains two versions of at.js: the current version and the second-latest version. Upgrade at.js as necessary to ensure that a [supported version](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html){target=_blank} is running.

With an earlier, non-supported version of at.js, a race condition can occur that causes the [!DNL Analytics] call to fire before the redirect executes on the first page. This situation can cause page views on the original page and on the redirect page to all be counted. It results in an extra page view on the first page, when the visitor never really "saw" this first page.

The following practices are recommended:

* Use the Form-Based Experience Composer to build a redirect activity, to increase the speed of the page redirect because of where the code gets executed on the page.
* Create a redirect offer for every experience, even the default experience, where the redirect would return the original page. Creating a redirect offer for each experience ensures that if miscounting occurs, it happens across all experiences. Reporting and analysis are still valid for the test.

A reason to use redirect offers for all experiences in the activity, including the default (control) experience, is to put the same conditions on all experiences. For example, if the default experience does not have a redirect offer but the other experiences have redirect offers, the speed of the experience without the redirect offer has an inherent advantage.

Redirect offers are recommended for temporary scenarios only, such as testing. Redirect offers are not recommended for permanent scenarios, such as personalization. After the "winner" is determined, remove the redirect to improve page-load performance.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-redirect-offers.md}}
