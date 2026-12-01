---
keywords: spa vec;getOffers;applyOffers;A4T;page delivery;views
description: Learn how to retrieve Views with up-to-date profile data, use A4T and configure Page Delivery settings for the Adobe [!DNL Target] SPA VEC.
title: Advanced topics for the SPA VEC
feature: Visual Experience Composer (VEC)
role: User, Developer
level: Experienced
exl-id: df418dc5-f41a-4094-b463-18e1a050c898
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
# Advanced topics for the SPA VEC {#spa-advanced-topics}

>[!BEGINSHADEBOX]

**On this page:** Learn how to retrieve Views with up-to-date profile data, use Analytics for Target (A4T) and configure Page Delivery settings for the SPA VEC.

>[!ENDSHADEBOX]

## Retrieve Views with up-to-date profile data {#getoffers-applyoffers}

With at.js 2.x, all Views and actions are cached when the site loads, so that subsequent user actions do not trigger server calls to retrieve offers. To retrieve Views that depend on the most up-to-date profile data, which subsequent user actions might have changed, call `getOffers()` and `applyOffers()` with the latest audience or profile data.

+++ Example: a telecom SPA

For example, a telecom company has an SPA that uses at.js 2.x and has the following objectives:

* For a logged-out or anonymous user, show the latest company promotion, such as a "First month free" hero offer on `http://www.telecom.com/home`.
* For a logged-in user, show an upgrade promotional offer to users whose contracts are coming up, such as "You are eligible for a free phone!" on `http://www.telecom.com/loggedIn/home`.

The developers name the Views and call `triggerView()` as follows:

* For `http://www.telecom.com/home`, the View name is "Logged Out Home", and `triggerView("Logged Out Home")` is invoked.
* For `http://www.telecom.com/loggedIn/home`, the View name is "Logged In Home", and `triggerView("Logged In Home")` is invoked on route change.

The marketers run the following A/B activities in the VEC:

* An A/B activity with the "First Month Free" offer, for audiences with the parameter "`loggedIn= false`", displayed on `http://www.telecom.com/home`, where the View name is Logged Out Home.
* An A/B activity with the "You are eligible for a free phone!" offer, for audiences with the parameter "`loggedIn=true`", displayed on `http://www.telecom.com/loggedIn/home`, where the View name is Logged In Home.

Consider the following user flow:

1. An anonymous logged-out user lands on the page.
1. With at.js 2.x, the parameter "`loggedIn = false`" is passed on page load to retrieve all Views of the active activities that qualify for that parameter.
1. at.js 2.x retrieves the Logged Out Home View and the action that shows the "First Month Free" offer, and stores them in the cache.
1. When `triggerView("Logged Out Home")` is invoked, the "First Month Free" offer is retrieved from the cache and displayed without a server call.
1. The user clicks **Log in** and provides credentials.
1. The website is an SPA, so no full page load occurs. The user is routed to `http://www.telecom.com/loggedIn/home`.

The problem occurs at this point. The code that invokes `triggerView("Logged In Home")` is placed on route change. It tells at.js 2.x to retrieve the View and actions from the cache, but the only View in the cache is Logged Out Home. The Logged In Home View must be retrieved to show the "You are eligible for a free phone!" offer. In addition, all subsequent actions are performed from a logged-in perspective, so they must also result in personalized offers for logged-in users.

The `getOffers()` and `applyOffers()` functions of at.js 2.x resolve this problem:

```javascript
adobe.target.getOffers({
  request: {
  prefetch: {
    "views": [
      {
        "parameters": {
          "loggedIn": true
        },
      }
    ]
  },
});
```

Pass the response of `getOffers()` to `applyOffers()`. All Views and actions associated with "loggedIn = true" then update the at.js cache. In other words, at.js 2.x retrieves Views, actions and offers with the most up-to-date audience data on demand.

+++

## Analytics for Target (A4T) {#spa-a4t}

at.js 2.x supports A4T for SPAs through the `triggerView()` function, provided that Adobe Analytics and the Experience Cloud Visitor ID Service are implemented. The following diagram shows the flow, and the table describes each step.

![Target flow](/help/main/c-experiences/assets/atjs-spa-flow.png)

|Step|Description|
| --- | --- |
|1|`triggerView()` is called in the SPA to render a View and apply the actions that modify the visual elements associated with the View.|
|2|Targeted content for the View is read from the cache.|
|3|Targeted content is revealed as quickly as possible, without flicker of default content.|
|4|A notification request is sent to the Target Profile Store to count the visitor in the activity and increment metrics.|
|5|Analytics data is sent to the Data Collection Servers.|
|6|Target data is matched to Analytics data through the SDID and processed into the Analytics reporting storage. Analytics data can then be viewed in both Analytics and Target through A4T reports.|

>[!NOTE]
>
>To avoid sending a notification to Adobe Analytics for impression counting every time a View is triggered, pass `{page: false}` to the `triggerView()` function. This option prevents inflated impression counts when a View is triggered multiple times for a component that re-renders constantly. For example:
>
>`adobe.target.triggerView("PRODUCTS-PAGE-2", {page:false})`

## Page Delivery settings for the SPA VEC {#page-delivery-settings}

The **[!UICONTROL Page Delivery]** settings configure the rules that determine when a [!DNL Target] activity qualifies and executes for an audience. To open them from the three-step guided activity creation workflow of the VEC, go to the **[!UICONTROL Experiences]** step, then click **[!UICONTROL Configure]** (the gear icon) > **[!UICONTROL Page Delivery]**.

![Page Delivery options dialog box](/help/main/c-experiences/assets/page-delivery.png)

With the **[!UICONTROL Page Delivery]** settings shown above, a [!DNL Target] activity qualifies and executes when a visitor lands directly on `https://www.adobe.com` *or* on any URL that contains `https://www.adobe.com/products`. This configuration works for any multi-page application in which every interaction with the page invokes a page reload, because at.js then retrieves the activities that qualify for the URL that the user navigates to.

SPAs work differently, so the **[!UICONTROL Page Delivery]** settings must be configured in a way that allows all actions to be applied to the Views defined in the SPA VEC activity.

### Example use case

In this example, the following changes were made:

![SPA VEC Modifications panel](/help/main/c-experiences/assets/page-delivery-example.png)

* The background color was changed in the Home View, located under the URL `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/`.
* The button color was changed in the Products View, located under the URL `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`.

Consider the case where the **[!UICONTROL Page Delivery]** settings include only `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/` in an SPA with at.js 2.*x*.

![Page Delivery dialog box](/help/main/c-experiences/assets/spa-page-delivery.png)

The following illustration shows the Target flow for a page load request in at.js 2.*x*.

![Target Flow - at.js 2.0 Page Load Request](/help/main/c-experiences/assets/page-load-request.png)

+++ User journey 1

* A user navigates directly to `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/`.
* at.js 2.*x* queries the Edge to find out whether any activity must execute for that URL.
* In step 6, the [!DNL Target] Edge returns the actions for the Home and Products Views, so that they are cached in the browser.

**Result**: The user sees the green background color in the Home View. When the user then navigates to `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`, the blue background color of the button displays, because the action is cached in the browser under the Products View.

Navigating to the Products page did not trigger a page load.

+++

+++ User journey 2

* A user navigates directly to `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`.
* at.js 2.*x* queries the Edge to find out whether any activity must execute for that URL.
* No activity qualifies for that URL.
* No activities qualify, so no actions and Views are cached for at.js 2.*x* to trigger.

**Result**: Even when `triggerView()` is defined for the Products View and an action was made to the Products View in the SPA VEC, the expected action does not display. No rule in the **[!UICONTROL Page Delivery]** settings includes `https://experienceleague.adobe.com/developer/ashop-react-demo/at-js/#/products`.

+++

### Best practice

Users can land on any URL of an SPA and navigate to any other page, which makes the user journey difficult to manage. Specify a **[!UICONTROL Page Delivery]** rule that includes the base URL, so that the rule covers the entire SPA. Then there is no need to consider all the journeys and paths that a user might take to reach a page on which an A/B Test or Experience Targeting (XT) activity runs.

For example, to resolve the issue of the previous example, specify the base URL in the **[!UICONTROL Page Delivery]** settings.

![Page Delivery dialog box](/help/main/c-experiences/assets/conclusion.png)

With this rule, the actions are applied wherever a visitor lands on the SPA and then navigates to the Home or Products View.

Whenever an action is added to a View in the SPA VEC, a pop-up message reminds the user to consider the **[!UICONTROL Page Delivery]** rules. The message displays when the first action is added to a View, for every new activity, and helps ensure that everyone in the organization learns how to apply these rules correctly.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-spa-advanced-topics.md}}
