---
keywords: response tokens;tokens;plugins;plug-ins;at.js;response;platform web sdk;google analytics
description: Learn how to use response tokens in Adobe [!DNL Target] to output specific information for debugging and integrating with third-party tools.
title: Response tokens
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: d0c1e914-3172-466d-9721-fe0690abd30b
TQID: https://experienceleague.adobe.com/Fm2VW0HmAPjf0ZCDawI-s1nPl3c-wjU-evhq-tSAKqA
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
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
subfeature_v2:
  - id: c011fe9c-b94b-4a88-93d8-f2acece55112
    internal-label: Administration
  - id: c5abb976-5170-45d6-bcac-66d15d10a4d4
    internal-label: Release notes
  - id: faed1c89-faf7-4df1-910d-a88263e03b15
    internal-label: Target UI
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Response tokens {#response-tokens}

>[!BEGINSHADEBOX]

**On this page:** Learn how response tokens output [!DNL Target] information to the page, how to activate them and read their values, how to send the data to Google Analytics, and how to debug.

>[!ENDSHADEBOX]

Response tokens automatically output information specific to [!DNL Adobe Target] to the web page of a brand. This information can include details about the activity, offer, experience, user profile, geo information, and more. These details provide extra response data to share with internal or third-party tools or to use for debugging.

Response tokens allow choosing which variables (in key-value pairs) to send as part of a [!DNL Target] response. A variable is enabled with a switch, and it is then sent with [!DNL Target] responses, where it can be validated in network calls. Response tokens also work in **[!UICONTROL Preview]** mode.

A key difference between plug-ins and response tokens is that plug-ins deliver JavaScript to the page that executes upon delivery, while response tokens deliver an object that can then be read and acted upon with event listeners. The response token approach is safer and allows easier development and maintenance of third-party integrations.

{{permissions-update}}

## Requirements {#requirements}

Response tokens are available with [!DNL Platform Web SDK] version 2.6.0 or later and with at.js version 1.1 or later.

|Target SDK|Suggested actions|
|---|---|
|[Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html){target=_blank}|Use [!DNL Platform Web SDK] version 2.6.0 or later. For information about downloading the latest version, see [Install the SDK](https://experienceleague.adobe.com/docs/experience-platform/edge/fundamentals/installing-the-sdk.html){target=_blank}. For information about new functionality in each version, see [Release notes](https://experienceleague.adobe.com/docs/experience-platform/edge/release-notes.html).|
|[at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/at-js/how-atjs-works.html){target=_blank}|Use at.js version 1.1 or later. For information about downloading the latest version, see [Download at.js](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/deploy-at-js/implement-target-without-a-tag-manager.html?lang=en){target=_blank}. For information about new functionality in each version, see [at.js Version Details](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html){target=_blank}.<br>Customers using at.js are encouraged to use response tokens and move away from plugins. Some plugins that rely on internal methods that existed in mbox.js (now deprecated), but not in at.js, are delivered but fail.|

## Use response tokens {#using-response-tokens}

A response token is sent with the [!DNL Target] responses only after it is activated, so that its value can be validated in network calls and used by internal or third-party tools.

1. Make sure that the requirements are met: [!DNL Platform Web SDK] version 2.6.0 (or later) or at.js version 1.1 (or later).

1. In [!DNL Target], click **[!UICONTROL Administration]** > **[!UICONTROL Response Tokens]**.

    s![General Settings section](assets/response_token_create.png)

1. Activate the desired response tokens, such as `activity.id` and `offer.id`.

   The following parameters are available by default:

   <table>
   <thead><tr><th>Type</th><th>Parameter</th><th>Notes</th></tr></thead>
   <tbody>
   <tr><td rowspan="9">Built-in Profiles</td><td><code>profile.activeActivities</code></td><td>Returns an array of the <code>activityIds</code> that the visitor is qualified for. It increments as users are qualified. For example, on a page with two [!DNL Target] requests delivering two different activities, the second request includes both activities.</td></tr>
   <tr><td><code>profile.isFirstSession</code></td><td>Returns "true" or "false."</td></tr>
   <tr><td><code>profile.isNewSession</code></td><td>Returns "true" or "false."</td></tr>
   <tr><td><code>profile.daysSinceLastVisit</code></td><td>Returns the number of days since the last visit of the visitor.</td></tr>
   <tr><td><code>profile.tntId</code></td><td>Returns the tntID of the visitor.</td></tr>
   <tr><td><code>profile.marketingCloudVisitorId</code></td><td>Returns the Experience Cloud Visitor ID of the visitor.</td></tr>
   <tr><td><code>profile.thirdPartyId</code></td><td>Returns the third-party ID of the visitor.</td></tr>
   <tr><td><code>profile.categoryAffinity</code></td><td>Returns the favorite category of the visitor.</td></tr>
   <tr><td><code>profile.categoryAffinities</code></td><td>Returns an array of the top 5 categories of the visitor as strings.</td></tr>
   <tr><td>Activity</td><td><code>activity.name</code><br><code>activity.id</code><br><code>experience.name</code><br><code>experience.id</code><br><code>offer.name</code><br><code>offer.id</code></td><td>Details of the current activity.<br>Note that the values for offer parameters are evaluated on the experience level.</td></tr>
   <tr><td>Geo</td><td><code>geo.country</code><br><code>geo.countryCode</code><br><code>geo.state</code><br><code>geo.city</code><br><code>geo.zip</code><br><code>geo.dma</code><br><code>geo.domainName</code><br><code>geo.ispName</code><br><code>geo.connectionSpeed</code><br><code>geo.mobileCarrier</code></td><td>See <a href="/help/main/c-target/c-audiences/c-target-rules/geo.md">Geo</a> for more information about using geo targeting in activities.</td></tr>
   <tr><td rowspan="2">Traffic Allocation Method<br>(Applies to <b>[!UICONTROL Auto-Target]</b> and <b>[!UICONTROL Automated Personalization]</b> activities only.)</td><td><code>experience.trafficAllocationId</code></td><td>Returns 0 if a visitor received an experience from being in "control" traffic and 1 if a visitor received an experience from the "targeted" traffic distribution.</td></tr>
   <tr><td><code>experience.trafficAllocationType</code></td><td>Returns "control" or "targeted."</td></tr>
   </tbody>
   </table>

   User profile attributes and Customer Attributes also display in the list.

   >[!NOTE]
   >
   >Parameters with special characters do not display in the list. Only alphanumeric characters and underscores are supported.

1. If needed, add a profile parameter that has not been passed through a [!DNL Target] request, and so has not loaded into the [!DNL Target] UI, to use it as a response token. Click **[!UICONTROL Add Response Token]**, provide the token name, and then click **[!UICONTROL Activate]**.
1. Create an activity.

## Listen for responses and read response tokens {#listen}

The process for listening for [!DNL Target] responses and reading response tokens differs depending on whether the implementation uses [!DNL Platform Web SDK] or at.js.

### ![Adobe Experience Platform Web SDK badge](/help/main/assets/platform.png) [!DNL Platform Web SDK] using the Handle object class {#platform-web-sdk}

Use the Handle object class, which has a metadata object and a data object, to listen for [!DNL Target] responses and read the response tokens.

The following response example adds a [!DNL Platform Web SDK] custom event handler directly to the HTML page. The table explains the objects used in the code.

|Object|Information|
|---|---|
|Type – Personalization.decision|Whether the decision was made by the [!DNL Target] or Offer Decisioning provider.|
|DecisionProvider – TGT|TGT-[!DNL Target]. [!DNL Target] provides the response token metadata and values to the page.|
|Meta|Metadata that is passed to the page.|
|Data|Values of the metadata passed to the page.|

```html
<html>

<head>
 ...
 <script src="alloy.js"></script>
 <script>
  {
   "requestId": "4d0a7cfd-952c-408c-b3b8-438edc38250a",
   "handle": [{
    "type": "personalization:decisions",
    "payload": [{
     "id": "....",
     "scope": "__view__",
     "scopeDetails": {
      "decisionProvider": "TGT",
      "activity": {
       "id": "..."
      },
      "experience": {
       "id": "...."
      }
     },
     "items": [{
      "id": "123",
      "schema": "https://ns.adobe.com/personalization/dom-action",
      "meta": {
       "activity.id": "...",
       "activity.name": "...",
       "profile.foo": "...",
       "profile.bar": "..."
      },
      "data": {
       "id": "123",
       "type": "setHtml",
       "selector": "#foo",
       "prehidingSelector": "#foo",
       "content": "<div>Hello world</div>"
      }
     }]
    }]
   }]
  }
  });
 </script>
</head>

<body>
 ...
</body>

</html>
```

### ![at.js badge](/help/main/assets/atjs.png) at.js using custom events {#atjs-custom-events}

Use [at.js custom events](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/atjs-custom-events.html?lang=en){target=_blank} to listen for the [!DNL Target] response and read the response tokens.

The following code sample adds an [!DNL at.js] custom event handler directly to the HTML page:

```html
<html> 
  <head> 
    .... 
    <script src="at.js"></script> 
    <script> 
      document.addEventListener(adobe.target.event.REQUEST_SUCCEEDED, function(e) { 
        console.log("Request succeeded", e.detail); 
      }); 
    </script> 
  <head> 
  <body> 
  ... 
  </body> 
</html>
```

## Response token FAQs {#response-token-faqs}

+++ Which role is required to activate or deactivate response tokens?

Response tokens can be activated or deactivated only by users with the [!DNL Target] **[!UICONTROL Administrator]** role.

+++

+++ What happens if I am running [!DNL Platform Web SDK] 2.6.0 (or earlier)?

There is no access to response tokens.

+++

+++ What happens if I am running at.js 1.0 (or earlier)?

The response tokens are visible, but at.js cannot use them.

+++

+++ Can I have both [!DNL Target Classic] plugins and response tokens active at the same time?

Plugins and response tokens are available in parallel. However, plugins will be deprecated in the future.

+++

+++ Are response tokens delivered through all [!DNL Target] responses or only through [!DNL Target] responses delivering an activity?

Response tokens are delivered only through [!DNL Target] responses delivering an activity.

+++

+++ My [!DNL Target Classic] plugin included JavaScript. How do I replicate its functionality using response tokens?

When migrating to response tokens, this type of JavaScript must be kept in the codebase or tag management solution. The code can be triggered with [!DNL Platform Web SDK] or [!DNL at.js] custom events, passing the response token values to the JavaScript functions.

+++

+++ Why does my profile or Customer Attributes parameter not display in the response tokens list?

[!DNL Target] normally refreshes parameters every 15 minutes. The refresh depends on user action, and data is refreshed only when the response tokens page is viewed. When the parameters do not display in the response token list, [!DNL Target] has not yet refreshed the data.

A parameter also does not appear in the list when it contains characters other than alphanumeric characters and underscores. Currently, only alphanumeric and underscore characters are supported.

+++

+++ Does the response token still deliver content if it uses a deleted profile script or a profile parameter?

Response tokens extract information from user profiles and then deliver that information. Deleting a profile script or parameter does not remove the information from the user profiles, which still have the data corresponding to the profile script. The response token continues delivering the content. For users that do not have that information saved in their profiles, or for new visitors, the token is not delivered because the data is not present in their profiles.

[!DNL Target] does not toggle off the token automatically. When a profile script is deleted and the token should no longer be delivered, toggle off the token.

+++

+++ I renamed my profile script. Why is the token using that script still active with the old name?

As explained in the previous answer, response tokens work on the profile information saved for users. Even when a profile script is renamed, users who have visited the website have the old profile script value saved in their profiles, and the token continues to pick up that old value. To deliver content on the new name, toggle off the previous token and toggle on the new token.

+++

+++ When are attributes that have changed removed from the list?

[!DNL Target] refreshes the attributes at regular intervals, and any attribute that is not toggled on is removed during the next refresh. However, an attribute that was toggled on and has since been removed stays in the attribute list until it is toggled off. For example, a profile script that was used as a token and then removed stays in the list until the token is toggled off. [!DNL Target] removes only the toggled-off attributes from the list when they are deleted or renamed.

+++

## Send data to Google Analytics {#google-analytics}

The following sections describe how to send [!DNL Target] data to Google Analytics 4. Data sent by response tokens can also be sent to other third-party integrations.

### ![AEP badge](/help/main/assets/platform.png) Sending data to Google Analytics via Platform Web SDK {#ga-platform-web-sdk}

Data can be sent to Google Analytics via [!DNL Platform Web SDK] version 2.6.0 (or later) by adding the following code to the HTML page.

>[!NOTE]
>
>Make sure that the response token key-value pair is under the `alloy("sendEvent"` object.

```javascript
<script async src="https://www.googletagmanager.com/gtag/js?id=TAG_ID"></script>
<script type="text/javascript">
    alloy("sendEvent", {
 
 
    })
    .then(({ renderedPropositions, nonRenderedPropositions }) => {
        // concatenate all the propositions
        const propositions = [...renderedPropositions, ...nonRenderedPropositions];
        // extractResponseTokens() extract the meta from item -> meta
        const tokens = extractResponseTokens(propositions);
        const activityNames = [];
        const experienceNames = [];
        const uniqueTokens = distinct(tokens);
    
    
        uniqueTokens.forEach(token => {
            activityNames.push(token["activity.name"]);
            experienceNames.push(token["experience.name"]);
        });
 
        gtag('config', 'TAG_ID');
        gtag('event', 'action_name', {'eventCategory': 'target',
            'eventAction': experienceNames, 'eventLabel': activityNames
        });
    });
</script>
```

### ![at.js badge](/help/main/assets/atjs.png) Sending data to Google Analytics via at.js {#ga-atjs}

Data can be sent to Google Analytics via at.js by adding the following code to the HTML page:

```javascript
<script async src="https://www.googletagmanager.com/gtag/js?id=TAG_ID"></script>

<script type="text/javascript">
    document.addEventListener(adobe.target.event.REQUEST_SUCCEEDED, function(e) {
        var tokens = e.detail.responseTokens;

        if (isEmpty(tokens)) {
            return;
        }

        var activityNames = [];
        var experienceNames = [];
        var uniqueTokens = distinct(tokens);

        uniqueTokens.forEach(function(token) {
            activityNames.push(token["activity.name"]);
            experienceNames.push(token["experience.name"]);
        });

        gtag('config', 'TAG_ID');
        gtag('event', 'action_name', {'eventCategory': 'target',
            'eventAction': experienceNames, 'eventLabel': activityNames
        });
    });

    function isEmpty(val) {
        return (val === undefined || val == null || val.length <= 0) ? true : false;
    }

    function key(obj) {
        return Object.keys(obj)
        .map(function(k) { return k + "" + obj[k]; })
        .join("");
    }

    function distinct(arr) {
        var result = arr.reduce(function(acc, e) {
            acc[key(e)] = e;
            return acc;
        }, {});

        return Object.keys(result)
        .map(function(k) { return result[k]; });
    }
</script>
```

## Debugging {#debugging}

Response tokens can be debugged with Google Analytics by using the code in [Sending data to Google Analytics via at.js](#ga-atjs).

The equivalent of the ttMeta plugin for debugging purposes can be created by adding the following code to the HTML page:

```javascript
<script type="text/javascript" > 
  document.addEventListener(adobe.target.event.REQUEST_SUCCEEDED, function (e) { 
    window.ttMETA= typeof(window.ttMETA)!="undefined" ? window.ttMETA : []; 
 
    var tokens=e.detail.responseTokens; 
 
    if (isEmpty(tokens)) { 
      return; 
    } 
     
    var uniqueTokens = distinct(tokens); 
 
    uniqueTokens.forEach(function(token) { 
      window.ttMETA.push({ 
        'CampaignName': token["activity.name"], 
        'CampaignId' : token["activity.id"], 
        'RecipeName': token["experience.name"], 
        'RecipeId': token["experience.id"], 
        'OfferId': token["offer.id"], 
        'OfferName': token["offer.name"], 
        'MboxName': e.detail.mbox}); 
      console.log(ttMETA); 
    }); 
  }); 
 
  function isEmpty(val){ 
    return (val === undefined || val == null || val.length <= 0) ? true : false; 
  } 
 
  function key(obj) { 
     return Object.keys(obj) 
    .map(function(k) { return k + "" + obj[k]; }) 
    .join(""); 
  } 
 
  function distinct(arr) { 
    var result = arr.reduce(function(acc, e) { 
      acc[key(e)] = e; 
      return acc; 
    }, {}); 
   
    return Object.keys(result) 
    .map(function(k) { return result[k]; }); 
  } 
</script>
```

## Training video {#training-video}

+++ Response tokens and at.js custom events

The following video explains how to use response tokens and at.js custom events to share profile information from [!DNL Target] to third-party systems.

The [!DNL Target] **[!UICONTROL Administration]** menu UI (formerly **[!UICONTROL Setup]**) has been redesigned to provide improved performance, reduce the maintenance time required when releasing new features, and improve the user experience across the product. The information in the video is correct, but options are in slightly different locations. The video mentions `option.name` and `option.id`, which have been replaced with `offer.name` and `offer.id`, respectively.

>[!VIDEO](https://video.tv.adobe.com/v/23253/)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-response-tokens.md}}
