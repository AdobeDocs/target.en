---
keywords: Adobe Experience Platform Web SDK;aep web sdk;aep sdk;search engine optimization;search engine optimization;seo;edge clusters, central clusters;at.js;mbox.js;
description: Learn how [!DNL Adobe Target] works, including information about JavaScript libraries (AEP Web SDK and at.js), activity types, Adobe data centers, SEO testing, and bots.
title: How [!DNL Target] works
feature: Overview
role: User, Developer
level: Intermediate
exl-id: 8a93e061-0be7-4ecc-b511-2210094547f2
TQID: 'https://experienceleague.adobe.com/KZR3HivCPj0FVhB7fmt-WEjsniUsupTK1-52UqwtbKE'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: a09a5a04-e30b-4d55-b031-38e6f5ec86db
    internal-label: Experience design
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
---
# How [!DNL Adobe Target] works {#how-target-works}

>[!BEGINSHADEBOX]

**On this page:** Learn how [!DNL Target] is implemented with JavaScript libraries, how each activity type delivers content, and how the [!DNL Target] Edge Network, SEO guidelines, and bot detection affect the experience.

>[!ENDSHADEBOX]

Understanding how [!DNL Adobe Target] works helps with implementing it, choosing the right activity type, and protecting the experience of visitors. This article covers the JavaScript libraries ([!DNL Adobe Experience Platform Web SDK] and at.js), the activity types, the [!DNL Target] Edge Network, protection of the user experience, SEO guidelines, and bot detection.

## [!DNL Adobe Target] JavaScript libraries {#libraries}

[!DNL Target] integrates with websites through the [!DNL Experience Platform Web SDK] or at.js:

* **[Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/aep/aep-web-sdk-overview){target=_blank}:** This client-side JavaScript library allows [!DNL Adobe Experience Cloud] customers to interact with various services through the [!DNL Experience Platform Edge Network]. [!DNL Adobe] recommends that new [!DNL Target] customers implement the [!DNL Experience Platform Web SDK].
* **[at.js](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/at-js-implementation/deploy-at-js/how-to-deployatjs){target=_blank}:** This implementation library for [!DNL Target] improves page-load times for web implementations and offers better options for single-page applications. The library is frequently updated with new capabilities, so [!DNL Adobe] recommends that all at.js users [update to the latest version](https://experienceleague-review.corp.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html){target=_blank}.

>[!NOTE]
>
>The mbox.js library is a legacy implementation for [!DNL Target] and is no longer supported after March 31, 2021. Upgrade to the **[!UICONTROL Experience Platform Web SDK]** (preferred) or the latest version of at.js.

Reference the **[!UICONTROL Experience Platform Web SDK]** or at.js on every page of the site, for example in the global header. Alternatively, use [tags in Adobe Experience Platform](https://experienceleague.adobe.com/en/docs/experience-platform/tags/home){target=_blank} to implement [!DNL Target].

The following resources contain detailed information about implementing the [!DNL Experience Platform Web SDK] or at.js:

* [[!DNL Adobe Experience Platform Web SDK] extension](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/sdk/overview.html){target=_blank}
* [Implement [!DNL Target] using [!DNL Adobe Experience Platform]](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/at-js-implementation/deploy-at-js/implement-target-using-adobe-launch){target=_blank}

Each time a visitor requests a page optimized for [!DNL Target], a real-time request is sent to the targeting system to determine the content to serve. This request is made and fulfilled every time a page loads, governed by marketer-controlled activities and experiences. Content is targeted to individual site visitors, which maximizes response rates, acquisition rates, and revenue. Personalized content helps ensure that visitors respond, interact, or make purchases.

## Activity types {#activity-types}

In [!DNL Target], each element on the page is part of a single experience, which can include multiple elements. The content displayed depends on the type of activity.

|Activity|How content is chosen|For more information|
|---|---|---|
|**[!UICONTROL A/B Test]**|Content is randomly chosen from the assigned experiences, according to the traffic allocation percentage set for each experience.|[Create an A/B Test](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)|
|**[!UICONTROL Auto-Allocate]**|Identifies the winning experience among two or more options, then automatically reallocates more traffic to the winner, increasing conversions as the test continues to run and learn.|[[!UICONTROL Auto-Allocate]](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview)|
|**[!UICONTROL Auto-Target]** (AT)|Uses advanced machine learning to choose from multiple high-performing, marketer-defined experiences, and delivers the most tailored experience to each visitor based on individual customer profiles and the behavior of previous visitors with similar profiles.|[Auto-Target](/help/main/c-activities/auto-target/auto-target-to-optimize.md)|
|**[!UICONTROL Automated Personalization]** (AP)|Combines offers or messages and uses advanced machine learning to match different variations to each visitor. AP personalizes content based on individual customer profiles to drive lift.|[Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md#automated-personalization-overview)|
|**[!UICONTROL Experience Targeting]** (XT)|Delivers content to specific audiences based on marketer-defined rules and criteria. XT evaluates visitors to determine whether they meet the criteria. Visitors who qualify enter the activity and see the experience designed for them. A single activity can include experiences for multiple audiences, with multiple rules.|[Experience Targeting](/help/main/c-activities/t-experience-target/experience-target.md#get-started-xt)|
|**[!UICONTROL Multivariate Test]** (MVT)|Compares combinations of offers in page elements to determine which combination performs best for a specific audience, and identifies which element most affects the success of the activity.|[Multivariate Test](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md#get-started-mvt)|
|**[!UICONTROL Recommendations]**|Automatically displays products or content that might interest customers based on their previous activity or other algorithms, directing customers to relevant items that they might not otherwise discover.|[Recommendations](/help/main/c-recommendations/recommendations.md)|

In a basic A/B test, traffic can be unevenly distributed at first because of random splitting, but it equalizes as traffic increases. With two experiences, for example, the starting experience is chosen randomly, and low traffic can skew visitor percentages toward one experience. A random number is generated to select the experience to display, based on the percentage target specified for each experience. The resulting percentages might not exactly match the targets, but a higher traffic volume leads to a closer split.

An A/B test delivers content as follows:

1. A customer requests a page from the server, which displays in the browser.
1. A first-party cookie is set in the browser of the customer to store the behavior of the customer.
1. The page calls the targeting system.
1. Content is displayed based on the activity rules.

<!--
## How [!DNL Target] counts server-call usage {#usage}

[!DNL Target] counts only server calls that provide value to customers. The following table shows how [!DNL Target] counts endpoints, single mbox, batch mbox calls, execute, prefetch, and notification calls.

The following information helps you understand the counting strategy used for [!DNL Target] server calls, as shown in the table below:

* **Count Once**: Counts once per API call.
* **Count the Number of mboxes**: Counts the number of mboxes under the array in the payload of a single API call.
* **Ignore**: Is not counted at all.
* **Count the Number of Views (Once)**: Counts the number of views under the array in the payload. In a typical implementation, a view notification has only one view under the notifications array, making this equivalent to counting once in most implementations.

|Endpoint|Fetch type|Options|Counting strategy|
|--- |--- |--- |-- |
|`rest//v1/mbox`|Single|[!UICONTROL execute]|Count once|
|`rest/v2/batchmbox`|Batch|[!UICONTROL execute]|Count the number of mboxes|
||Batch|[!UICONTROL prefetch]|Ignore|
||Batch|[!UICONTROL notifications]|Count the number of mboxes|
|`/ubox/[raw\|image\|page]`|Single|[!UICONTROL execute]|Count once|
|`rest/v1/delivery`<p>`/rest/v1/target-upstream`|Single|[!UICONTROL execute] > [!UICONTROL pageLoad]|Count once|
||Single|[!UICONTROL prefetch] > [!UICONTROL pageLoad]|Ignore|
||Single|[!UICONTROL prefetch] > [!UICONTROL views]|Ignore|
||Batch|[!UICONTROL execute] > [!UICONTROL mboxes]|Count the number of mboxes|
||Batch|[!UICONTROL prefetch] > [!UICONTROL mboxes]|Ignore|
||Batch|[!UICONTROL notifications] > [!UICONTROL views]|Count the number of views (once)|
||Batch|[!UICONTROL notifications] > [!UICONTROL pageLoad]|Count once|
||Batch|[!UICONTROL notifications] > type ([!UICONTROL conversions])|Count once|
||Batch|[!UICONTROL notifications] > [!UICONTROL mboxes]|Count the number of mboxes|

-->

## The Edge Network {#edge-network}

An *edge* is a geographically distributed serving architecture that ensures optimal response times for visitors requesting content, regardless of their location.

To improve response times, [!DNL Target] Edges host only activity logic, cached profiles, and offer information. Activity and content databases, [!DNL Analytics] data, APIs, and marketer user interfaces are housed in [!DNL Adobe] Central Clusters. Updates are sent to the [!DNL Target] Edges, which are automatically synced with the Central Clusters to continually update cached activity data. All 1:1 modeling is also stored on each edge, which allows complex requests to be processed locally.

Each Edge Cluster contains all the information necessary to respond to visitor content requests and track analytics data. Instead of processing all targeting requests from a single location, requests are handled by the Edge Cluster nearest to the visitor, which mitigates the impact of network and Internet travel time.

For more information, see the [Adobe Target Security Overview](https://www.adobe.com/content/dam/cc/en/security/pdfs/AdobeTargetSecurityOverview.pdf) white paper.

[!DNL Target] is hosted on Adobe-owned and Adobe-leased data centers worldwide. Central Cluster locations house both data collection and data processing centers, while Edge Cluster locations contain only data collection centers. Each report suite is assigned to a specific data processing center.

Customer site activity data is collected by the nearest of seven Edge Clusters. This data is then directed to a pre-determined Central Cluster destination (Oregon, Dublin, or Singapore) for processing. Visitor profile data is stored on the Edge Cluster closest to the site visitor.

![Map showing the different types of Target servers](/help/main/c-intro/assets/target-servers.png)

The following table lists the locations of the [!DNL Target] clusters, which are hosted on Amazon Web Services (AWS).

|Location|Central Cluster|Edge Cluster|
|---|---|---|
|Oregon, USA|Yes|Yes|
|Dublin, Ireland|Yes|Yes|
|Republic of Singapore|Yes|Yes|
|Mumbai, India|No|Yes|
|Tokyo, Japan|No|Yes|
|Virginia, USA|No|Yes|
|Sydney, Australia|No|Yes|

The [!DNL Target Recommendations] service is hosted in an [!DNL Adobe] data center in Oregon.

>[!IMPORTANT]
>
>[!DNL Target] currently lacks an Edge Cluster in China, which limits visitor performance for [!DNL Target] customers in the region. The firewall and the absence of Edge Clusters can affect site experiences, causing slow rendering and page load times. Marketers can also experience latency when using the [!DNL Target] authoring UI.

If desired, [!DNL Target] Edge Clusters can be allowlisted. For more information, see [allowlist Target edge nodes](https://experienceleague.adobe.com/en/docs/target-dev/developer/implementation/privacy/allowlist-edges){target=_blank}.

## Protected user experience {#protected-user-experience}

[!DNL Adobe] works to keep its targeting infrastructure as available and performant as possible. However, communication breakdowns between the browser of a visitor and [!DNL Adobe] servers can interrupt content delivery.

To safeguard against service interruptions and connectivity issues, all locations are set up to include default content, defined by the client. This default content is displayed if the browser of the visitor cannot connect to [!DNL Target]. No changes are made to the page if the browser cannot connect within a defined timeout period (default: 15 seconds), and the default location content is displayed instead.

[!DNL Adobe] protects the user experience by optimizing and safeguarding performance:

* [!DNL Adobe] ensures performance benchmarks based on industry standards, guaranteed by the Adobe Service Level Agreement.
* The Edge Network ensures timely data delivery.
* [!DNL Adobe] employs a multi-tiered approach to secure its applications, providing the highest level of availability and reliability for customers.
* [!DNL Target] Consulting offers implementation assistance and ongoing product support.

## SEO-friendly testing {#seo}

[!DNL Adobe Target] aligns with search engine guidelines for testing. [!DNL Google] encourages user testing and states that A/B and **[!UICONTROL Multivariate Testing]** do not harm organic search engine rankings if certain guidelines are followed. For more information, see the [Google documentation](https://developers.google.com/search/docs/crawling-indexing/website-testing).

* **No cloaking:** Cloaking involves showing one set of content to users and a different set to search engine bots by specifically identifying bots and feeding them different content.

  [!DNL Target] is configured to treat search engine bots the same as any user. Consequently, bots can be included in activities if they are randomly selected and "see" the test variations.

* **Use rel="canonical":** Sometimes an A/B test requires different URLs for variations. In these cases, all variations should include a rel="canonical" tag referencing the original (control) URL. For example, if [!DNL Adobe] tests its home page with different URLs for each variation, the following canonical tag for the home page should be placed in the `<head>` tag of each variation:

  `<link rel="canonical" href="https://www.adobe.com" />`

* **Use 302 (temporary) redirects:** When separate URLs are used for variation pages in a test, [!DNL Google] recommends using a 302 redirect to direct traffic to the test variations. The 302 redirect informs search engines that the redirect is temporary and active only while the test is running.

  A 302 redirect is a server-side redirect, while [!DNL Target] and most optimization providers use client-side capabilities. Therefore, [!DNL Target] is not fully compliant with the redirect recommendations of [!DNL Google]. However, this affects only a small fraction of tests. The standard approach for running tests through [!DNL Target] involves changing content within a single URL, which eliminates the need for redirects. When multiple URLs are required for test variations, [!DNL Target] uses the JavaScript `window.location` command, which does not specify whether the redirect is a 301 or 302.

  [!DNL Adobe] is actively seeking solutions to fully comply with search engine guidelines. For clients needing separate URLs for testing, [!DNL Adobe] believes that correctly implementing canonical tags mitigates the associated risks.

* **Run experiments only as long as necessary:** [!DNL Adobe] defines "as long as necessary" as the time required to reach statistical significance. [!DNL Target] offers best practices and the [!DNL Adobe Target] [Sample Size Calculator](/help/main/c-activities/t-test-ab/sample-size-determination.md#section_6B8725BD704C4AFE939EF2A6B6E834E6) to determine when a test has reached this point. [!DNL Adobe] recommends incorporating the hardcoded implementation of winning tests into the testing workflow and allocating the appropriate resources.

  Using [!DNL Target] to "publish" winning tests is not recommended as a permanent solution. If the winning test is published for 100% of users all the time, this approach can be used temporarily while hard-coding the winning test.

  Consider what the test has changed. Minor updates, such as button colors, do not affect organic rankings, but text changes should be hardcoded.

  Also consider the accessibility of the tested page. If the page is not accessible to search engines and was never intended to rank in organic search, these considerations do not apply. An example is a dedicated landing page for an email campaign.

Google states that variations in a test often have little or no impact on the search result snippet or ranking of a page. [!DNL Adobe] feels that it would be difficult to unintentionally change the meaning of the original content within test variations. However, [!DNL Adobe] recommends being aware of the keyword themes on a page and maintaining those themes. Changes to page content, especially adding or deleting relevant keywords, can change the ranking of the URL in organic search. [!DNL Adobe] also recommends engaging with an SEO partner as part of the testing protocol.

## Bots {#bots}

[!DNL Target] uses the [DeviceAtlas](https://deviceatlas.com/device-data/user-agent-tester/) metric "isRobot" to detect known bots based on the User Agent String passed in the Request Header.

>[!NOTE]
>
>For [!DNL Server-Side] requests, the value passed in the [Request's "Context" node](https://developers.adobetarget.com/api/delivery-api/#tag/Delivery-API) is given precedence over the User Agent String for bot detection.

Traffic identified as bot-generated is still served content. Bots are treated like regular users to ensure that [!DNL Target] aligns with SEO guidelines. However, bot traffic can skew A/B tests or personalization algorithms if it is treated like normal user traffic, so known bot traffic in a [!DNL Target] activity is handled differently. Removing bot traffic provides a more accurate measurement of user activity.

For known bot traffic, [!DNL Target] does not:

* Create or retrieve a visitor profile
* Log profile attributes or execute profile scripts
* Look up [!DNL Adobe Audience Manager] (AAM) segments (if applicable)
* Use bot traffic in modeling or serving personalized content for **[!UICONTROL Recommendations]**, **[!UICONTROL Auto-Target]**, **[!UICONTROL Automated Personalization]**, or **[!UICONTROL Auto-Allocate]** activities
* Log an activity visit for reporting
* Log data to be sent to the [!DNL Adobe Experience Cloud] platform

For known bot traffic, when using **[!UICONTROL Analytics for Target]** (A4T), [!DNL Target] does not:

* Send events to [!DNL Analytics]

For known bot traffic when using `client_side` logging, [!DNL Target] does not return:

* `tnta payload`

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-how-target-works.md}}
