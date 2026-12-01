---
keywords: spa vec;react;angular;react.js;spa visual experience composer;spa experience composer options;single page apps;single-page-app;spa;mobile experience options;target view
description: Learn how to use the SPA VEC in Adobe [!DNL Target] to create tests and personalize content on SPAs in a do-it-yourself fashion without continuous development dependencies.
title: Get started with the SPA Visual Experience Composer
feature: Visual Experience Composer (VEC)
role: User, Developer
level: Experienced
exl-id: fd3dcfaa-e5c6-45a1-8229-9c206562e5b0
TQID: 'https://experienceleague.adobe.com/SilMhoqEp7o5GvyO2vzBt83e8EmiULUvo14Y-E-PcJA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: f7501c88-b36a-590b-9cc4-dea607bda94b
    internal-label: Visual Experience Composer (VEC)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c18d9e03-ac7d-4811-9c92-3e92ddc70ade
    internal-label: Mobile experience
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Get started with the SPA Visual Experience Composer {#spa-vec}

>[!BEGINSHADEBOX]

**On this page:** Learn how to use the [!DNL Adobe Target] **[!UICONTROL Visual Experience Composer]** (VEC) to create A/B Test and Experience Targeting activities on single page applications.

>[!ENDSHADEBOX]

The **[!UICONTROL Visual Experience Composer]** (VEC) gives marketers a do-it-yourself way to create activities and personalize experiences on traditional multi-page applications, through the global mbox of [!DNL Adobe Target]. This approach relies on retrieving offers on page load or through subsequent server calls, which introduces latency, as shown in the following diagram. For single page applications (SPAs), this latency degrades the user experience and the application performance.

![Traditional lifecycle vs. SPA lifecycle](/help/main/c-experiences/assets/trad-vs-spa.png)

The VEC for SPAs enables marketers to create tests and personalize content on SPAs without continuous development dependencies. It can be used to create [A/B Test](/help/main/c-activities/t-test-ab/test-ab.md) and [Experience Targeting](/help/main/c-activities/t-experience-target/experience-target.md) (XT) activities on popular frameworks, such as React and Angular.

## Views and single page applications {#spa-views}

The VEC for SPAs relies on a concept called Views: a logical group of visual elements that together make up an SPA experience. An SPA is considered to transition through Views, instead of URLs, based on user interactions. A View can represent a whole site or a group of visual elements within a site.

The following table lists example Views of a hypothetical e-commerce site implemented in React. The links open the demo site in a new browser tab.

<table>
<thead><tr><th>Page</th><th>What the View covers</th><th>View name</th><th>Example</th></tr></thead>
<tbody>
<tr><td>Home site</td><td>The entire home site, which includes a hero image that promotes an Easter sale and the newest products.</td><td><code>home</code></td><td><img src="/help/main/c-experiences/assets/home.png" alt="Home site screenshot" width="600"></td></tr>
<tr><td>Product site</td><td>The entire products page, or the four products shown on that page when they are grouped as a View.</td><td><code>products</code></td><td><img src="/help/main/c-experiences/assets/product-site.png" alt="Product site screenshot" width="600"><img src="/help/main/c-experiences/assets/product-site-2.png" alt="Product site screenshot with the four products grouped as a View" width="600"></td></tr>
<tr><td>Product site after <strong>Load More</strong> is clicked</td><td>Only the second row of products. The URL does not change.</td><td><code>PRODUCTS-PAGE-2</code></td><td><img src="/help/main/c-experiences/assets/product-site-3.png" alt="Product site screenshot with the second row of products" width="600"></td></tr>
<tr><td>Checkout</td><td>The delivery options (normal delivery or express delivery).</td><td><code>View Delivery Preferences</code></td><td><img src="/help/main/c-experiences/assets/checkout.png" alt="Checkout screenshot" width="600"></td></tr>
<tr><td>Checkout with <strong>Normal Delivery</strong> selected</td><td>One View for each delivery preference, to personalize content depending on the selection.</td><td><code>Normal Delivery</code></td><td><img src="/help/main/c-experiences/assets/checkout-normal.png" alt="Checkout screenshot with Normal Delivery selected" width="600"></td></tr>
<tr><td>Checkout with <strong>Express Delivery</strong> selected</td><td>One View for each delivery preference, to personalize content depending on the selection.</td><td><code>Express Delivery</code></td><td><img src="/help/main/c-experiences/assets/checkout-express.png" alt="Checkout screenshot with Express Delivery selected" width="600"></td></tr>
</tbody>
</table>

With these Views, marketers can run an A/B Test to find out whether changing the color of a button from blue to red when **[!UICONTROL Express Delivery]** is selected increases conversions, compared with keeping the button blue for both delivery options.

## Set up and use the SPA VEC {#spa-vec-workflow}

Using the VEC on an SPA involves a one-time developer setup, followed by the creation of activities by marketers. The following pages describe the developer setup and the advanced scenarios, and the next section describes how to create activities:

* [Implement Views for the SPA VEC](/help/main/c-experiences/spa-implement-views.md): install at.js 2.x and call `triggerView()` for each View.
* [Advanced topics for the SPA VEC](/help/main/c-experiences/spa-advanced-topics.md): retrieve Views with up-to-date profile data, use Analytics for Target (A4T) and configure Page Delivery settings.

## Create activities in the VEC {#create-spa-activities}

When `adobe.target.triggerView()` is implemented on the SPA with the View names passed as parameters (see [Implement Views for the SPA VEC](/help/main/c-experiences/spa-implement-views.md)), the VEC detects these Views and users can create actions and modifications for their A/B or XT activities.

>[!NOTE]
>
>The VEC for SPAs is the same VEC as the one used on regular web pages. Additional capabilities are available when an SPA that implements `triggerView()` is opened.

Two improvements to the [Modifications](/help/main/c-experiences/c-visual-experience-composer/c-vec-code-editor/vec-code-editor.md) panel and to actions allow the VEC to work with SPAs.

* **Modifications panel:** the **[!UICONTROL Modifications]** panel captures the actions created for a View, and groups all actions of a View under that View.
* **Actions:** clicking an action highlights the element of the site to which the action applies. Each action created under a View has a menu, which opens with the **[!UICONTROL More]** (**...**) button, with the options shown in the following screenshot.

![Modifications panel](/help/main/c-experiences/assets/modifications.png)

|Option|Description|
| --- | --- |
|Info|Displays the details of the action.|
|Edit|Edits the properties of the action directly.|
|Apply to more views|Applies the action to one or more Views that exist in the **[!UICONTROL Modifications]** panel, or to one or more Views that were browsed and navigated to in the VEC. The action does not need to exist in the **[!UICONTROL Modifications]** panel.<br>**Note**: After this operation, navigate to the View in the VEC with **[!UICONTROL Browse]** to check whether the action is valid. An error displays when the action cannot be applied to the View.|
|Delete modification|Deletes the action.|

>[!NOTE]
>
>Many actions can be performed before the page loads in the VEC, or even when the page fails to load. Actions that cannot be edited before the site loads are disabled in the interface.

For more advanced scenarios, see [Advanced topics for the SPA VEC](/help/main/c-experiences/spa-advanced-topics.md).

## Supported activities

|Activity Type|Supported?|
| --- | --- |
|[A/B Test](/help/main/c-activities/t-test-ab/test-ab.md)|Yes|
|[Recommendations as an offer](/help/main/c-recommendations/recommendations-as-an-offer.md)<br>in A/B Test and Experience Targeting (XT) activities|Yes|
|[Auto-Allocate](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md)|Yes|
|[Experience Targeting](/help/main/c-activities/t-experience-target/experience-target.md)|Yes|
|[Multivariate Test](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md)|No|
|[Auto-Target](/help/main/c-activities/auto-target/auto-target-to-optimize.md)|No|
|[Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md)|No|
|[Recommendations](/help/main/c-recommendations/recommendations.md)|No|

The SPA VEC does not support Auto-Target, but Auto-Target A/B activities can still be run on a site where at.js 2.x is installed and `triggerView()` is implemented. 

## Supported integrations

|Integration|Supported?|
| --- | --- |
|[Analytics for Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md)|Yes|
|[Experience Cloud Audiences](/help/main/c-integrating-target-with-mac/mmp.md)|Yes|
|[Customer Attributes](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/customer-attributes.html){target=_blank}|Yes|
|[AEM Experience Fragments](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md)|Yes|

## Supported features {#supported-features}

|Feature|Supported?|
| --- | --- |
|[Workspaces and Properties](/help/main/administrating-target/c-user-management/property-channel/property-channel.md)|Yes|
|[QA Links](/help/main/c-activities/c-activity-qa/activity-qa.md)|Yes|
|[Form-based Experience Composer](/help/main/c-experiences/form-experience-composer.md)|No|
|[Custom Code](/help/main/c-experiences/c-visual-experience-composer/c-vec-code-editor/vec-code-editor.md)|Yes|
|[VEC options](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md)|All|
|[Click-tracking](/help/main/c-activities/r-success-metrics/click-tracking.md)|Yes|
|[Multi-Activity Delivery](/help/main/c-experiences/c-visual-experience-composer/multipage-activity.md)|Yes|

## Training video: Using the VEC for SPAs in Adobe Target

>[!VIDEO](https://video.tv.adobe.com/v/26249)

For more information, see [Using the Visual Experience Composer for Single Page Application (SPA VEC) in Adobe Target](https://helpx.adobe.com/target/kt/using/visual-experience-composer-for-single-page-applications-feature-video-use.html).

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-spa-visual-experience-composer.md}}
