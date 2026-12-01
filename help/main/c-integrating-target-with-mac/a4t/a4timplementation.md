---
keywords: A4T;Adobe Analytics;Analytics-based activity;Analytics report suite;report suite;Analytics Target integration;configure report suite;at.js;atjs;adobe experience platform web sdk;aep web sdk;platform web sdk
description: Learn the steps required to implement Analytics for [!DNL Target] (A4T) in Adobe [!DNL Target] and Adobe Analytics.
title: Analytics for [!DNL Target] implementation
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate, Experienced
exl-id: b5269b9e-01ef-449a-bb03-3dcc2cd68af7
TQID: 'https://experienceleague.adobe.com/1e51ngQ1R8qogTPpEQ-mNo601s7zq2DGgKi62VhnfYA'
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Analytics for [!DNL Target] implementation {#a4t-implementation}

>[!BEGINSHADEBOX]

**On this page:** Learn the steps to implement [!DNL Analytics for Target] (A4T) with the [!DNL Adobe Experience Platform Web SDK] or with at.js.

>[!ENDSHADEBOX]

Implementing [!DNL Adobe Analytics] as the reporting source for [!DNL Adobe Target] (A4T) requires several steps. The steps depend on whether A4T is implemented with the [[!DNL Adobe Experience Platform Web SDK]](https://experienceleague.adobe.com/docs/experience-platform/edge/home.html) or with at.js.

## ![Adobe Experience Platform Web SDK badge](/help/main/assets/platform.png) Implementation steps for the Adobe Experience Platform Web SDK {#platform}

The following steps deploy the integration to a site that uses the Platform Web SDK.

1. Request provisioning for [!DNL Analytics] and [!DNL Target]. The account must be provisioned before A4T is implemented. [Use this form to request provisioning](https://survey.adobe.com/jfe/form/SV_ekBHTLSoP5Zki2y){target=_blank}.

1. Set up the user permissions. The user account requirements must be met before an activity based on [!DNL Analytics] can be created in [!DNL Target]. See [User permission requirements](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md).

1. Create an Edge configuration in [!DNL Adobe Experience Platform] using the edge configuration tool. For the configuration, see [Create and configure datastreams](https://experienceleague.adobe.com/docs/experience-platform/datastreams/configure.html).

1. [Install](https://experienceleague.adobe.com/docs/experience-platform/edge/fundamentals/installing-the-sdk.html) and [configure](https://experienceleague.adobe.com/docs/experience-platform/edge/fundamentals/configuring-the-sdk.html) the Platform Web SDK on the site pages. The SDK delivers [!DNL Target] experiences and applies [!DNL Analytics] for tracking and analysis purposes.

1. Enable the reporting options. In the [!DNL Target] UI, click **[!UICONTROL Administration]** > **[!UICONTROL Reporting]**, then choose either **[!UICONTROL Select per activity]** or **[!UICONTROL Adobe Analytics]**.

    * **[!UICONTROL Select per activity]** allows a choice between [!DNL Target] and [!DNL Analytics] when each activity is created.
    * **[!UICONTROL Adobe Analytics]** sets [!DNL Analytics] as the reporting source for all activities that are created.

## ![at.js badge](/help/main/assets/atjs.png) Implementation steps for at.js {#section_73961BAD5BB4430A95E073DE5C026277}

The following steps deploy the integration to a site that uses at.js. The required library versions are listed in [Implementation requirements](/help/main/c-integrating-target-with-mac/a4t/before-implement.md#section_A0D2EF18033D4C3997B08A6EBB34C17A).

1. Request provisioning for [!DNL Analytics] and [!DNL Target]. After [!DNL Analytics] is implemented as the reporting source for [!DNL Target], the account must be provisioned. [Use this form to request provisioning](https://survey.adobe.com/jfe/form/SV_ekBHTLSoP5Zki2y){target=_blank}.

1. Set up the user permissions. The user account requirements must be met before an [!DNL Analytics]-based activity can be created in [!DNL Target]. See [User permission requirements](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md).

1. Implement the Experience Cloud Visitor ID service, which identifies users across [!DNL Adobe Experience Cloud] solutions. Implement or migrate to the required version of the Experience Cloud Visitor ID.

    For setup instructions, see [Implement the Experience Cloud ID Service for Target](https://experienceleague.adobe.com/docs/id-service/using/implementation/setup-target.html) in the *Experience Cloud Visitor ID Service* documentation.

1. Update AppMeasurement for JavaScript or s_code. Implement or migrate to the required version of appMeasurement.js.

    For a new implementation, see [JavaScript implementation overview](https://experienceleague.adobe.com/docs/analytics/implementation/js/overview.html) in the *Analytics Implementation Guide*. For a migration, see [Migrating to AppMeasurement for JavaScript](https://experienceleague.adobe.com/docs/analytics/implementation/js/migrate-from-hcode.html) in the same guide.

1. Download and update at.js. Implement or migrate to the required version of at.js using the production account. No modifications are required in the code.

1. Host at.js. If at.js was previously deployed, replace the existing file with the updated version. Otherwise, host the file together with the Visitor ID service and AppMeasurement for JavaScript files. These files must be hosted on a web server that is accessible to all pages of the site. The path to these files is needed in the next step.

1. Reference at.js on all site pages. Include at.js below VisitorAPI.js by adding the following line of code in the tag on each page:

    ```javascript
    <script language="JavaScript" type="text/javascript"
    src="http://INSERT-DOMAIN-AND-PATH-TO-CODE-HERE/at.js"></script>
    ```

    VisitorAPI.js must be loaded before at.js. When an existing at.js file is updated, verify the load order.

    By default, the SDID that is passed from the page stitches the [!DNL Target] and [!DNL Analytics] requests together automatically in the backend. How and when analytics data related to [!DNL Target] is sent to [!DNL Analytics] for reporting can also be controlled. To opt out of the default stitching, use one of the following approaches. Versions of at.js below 2.1 do not support them.

    +++ Send the payload for every request (global setting)

    Set **analyticsLogging = client_side** via **window.targetGlobalSettings**.

    For example:

    ```javascript
    window.targetGlobalSettings = {
      analyticsLogging: "client_side"
    };
    ```

    This setup has a global effect: every call made by at.js sends **analyticsLogging: "client_side"** within the [!DNL Target] requests, and an analytics payload is returned for every request. The returned payload has the following format:

    ```javascript
    "analytics": {
      "payload": {
          "pe": "tnt",
          "tnta": "167169:0:0|0|100,167169:0:0|2|100,167169:0:0|1|100"
      }
    }
    ```

    The payload can then be forwarded to [!DNL Analytics] via the [Data Insertion API](https://helpx.adobe.com/analytics/kb/data-insertion-api-post-method-adobe-analytics.html). For Auto-Allocate and Auto-Target activities, the sessionId must also be forwarded. For more information, see [Analytics for Target (A4T) reporting](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/integration/a4t-reporting.html){target=_blank} in the *Adobe Target SDKs* guide.

    +++

    +++ Send the payload for a single call (on demand)

    If a global setting is not desired and a more on-demand approach is preferable, use the at.js function [getOffers()](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffers-atjs-2.html){target=_blank} and pass **analyticsLogging: "client_side"**. The analytics payload is returned for this call only, and the [!DNL Target] backend does not forward the payload to [!DNL Analytics]. With this approach, the payload is returned only when it is specified, instead of by default for every at.js [!DNL Target] request.

    For example:

    ```javascript
    adobe.target.getOffers({
      request: {
        experienceCloud: {
          analytics: {
            logging: "client_side"
          }
        },
        prefetch: {
          mboxes: [{
            index: 0,
            name: "a1-serverside-xt"
          }]
        }
      }
    })
    .then(console.log)
    ```

    This call invokes a response from which the analytics payload can be extracted. The response looks like the following:

    ```javascript
    {
      "prefetch": {
        "mboxes": [{
          "index": 0,
          "name": "a1-serverside-xt",
          "options": [{
            "content": "<img src=\"http://s7d2.scene7.com/is/image/TargetAdobeTargetMobile/L4242-xt-usa?tm=1490025518668&fit=constrain&hei=491&wid=980&fmt=png-alpha\"/>",
            "type": "html",
            "eventToken": "n/K05qdH0MxsiyH4gX05/2qipfsIHvVzTQxHolz2IpSCnQ9Y9OaLL2gsdrWQTvE54PwSz67rmXWmSnkXpSSS2Q==",
            "responseTokens": {
              "profile.memberlevel": "0",
              "geo.city": "bucharest",
              "activity.id": "167169",
              "experience.name": "USA Experience",
              "geo.country": "romania"
            }
          }],
          "analytics": {
            "payload": {
              "pe": "tnt",
              "tnta": "167169:0:0|0|100,167169:0:0|2|100,167169:0:0|1|100"
            }
          }
        }]
      }
    }
    ```

    The payload can then be forwarded to [!DNL Analytics] via the [Data Insertion API](https://helpx.adobe.com/analytics/kb/data-insertion-api-post-method-adobe-analytics.html).

    +++

1. Validate the implementation. After the JavaScript libraries are updated, load the pages to confirm that the `mboxMCSDID` parameter values in [!DNL Target] calls match the `sdid` parameter value in the [!DNL Analytics] page-view call. Confirming the match is especially important in Single Page Applications (SPAs), where the order of calls is not always predictable.

    >[!NOTE]
    >
    >The matching of these values is required for A4T to function correctly.

1. (Optional) Remove the previous integration code. Adobe recommends removing the previous integration to simplify the implementation and to eliminate the need to sort out discrepancies between the systems. Any code deployed for a previous SC to T&T integration can be removed, including `mboxLoadSCPlugin`.

1. Enable the reporting options. In the [!DNL Target] UI, click **[!UICONTROL Administration]** > **[!UICONTROL Reporting]**, then choose either **[!UICONTROL Select per activity]** or **[!UICONTROL Adobe Analytics]**.

    * **[!UICONTROL Select per activity]** allows a choice between [!DNL Target] and [!DNL Analytics] when each activity is created.
    * **[!UICONTROL Adobe Analytics]** sets [!DNL Analytics] as the reporting source for all activities that are created.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-a4timplementation.md}}
