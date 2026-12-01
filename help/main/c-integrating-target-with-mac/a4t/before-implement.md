---
keywords: Recommendations
description: Learn the implementation requirements for Analytics for [!DNL Target] (A4T) and what to consider before implementing this integration.
title: Before you implement A4T with at.js
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate, Experienced
exl-id: 1c98b20b-4dd1-4011-b0cd-5096471af095
TQID: 'https://experienceleague.adobe.com/KtHxPpwI1XiyK-Wz8BegBgsBfdPpcW8f9v08jCgVv0k'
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
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
---
# Before you implement Analytics for Target (A4T) with at.js {#before-implement-a4t}

>[!BEGINSHADEBOX]

**On this page:** Learn the library versions, the provisioning step and the data collection changes to review before implementing [!DNL Analytics for Target] (A4T) with at.js.

>[!ENDSHADEBOX]

Enabling [!DNL Adobe Analytics] as the reporting source for [!DNL Adobe Target] (A4T) changes several aspects of the data collection process. Reviewing the following sections helps to decide whether to use the integration and to assess its impact on reporting processes.

>[!NOTE]
>
>This page applies to at.js implementations only. For information about implementing [!UICONTROL Analytics for Target] (A4T) with the [!DNL Adobe Experience Platform Web SDK], see [Adobe Analytics for Target (A4T) logging in the Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/a4t/overview-a4t.html){target=_blank}.

## Implementation requirements {#section_A0D2EF18033D4C3997B08A6EBB34C17A}

The A4T integration requires the following library versions, or newer versions. The required versions depend on whether redirect offers are used with A4T, and the rows follow the order of operations.

| Library | Without redirect offers | With redirect offers |
|---|---|---|
| [!DNL Experience Cloud Visitor ID Service] (visitorAPI.js) | 1.8.0 | 2.3.0 |
| [!DNL Adobe Target] (at.js) | 0.9.1 | 1.6.2 |
| Adobe Analytics (appMeasurement.js) | 1.7.0 | 2.1 |

at.js 1.8.0+ and at.js 2.x+ no longer work with Visitor API versions older than 2.5.0 for passing Adobe Audience Manager (AAM) parameters.

>[!NOTE]
>
>The listed versions are the **minimum** at.js versions needed to implement A4T. The [!DNL Target] team maintains only two versions of [!DNL at.js]: the current version and the second-latest version. Upgrade [!DNL at.js] as necessary to run a supported version. For more information about each version, see [at.js Version Details](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html){target=_blank}.

Download and deployment instructions for the libraries are available in [Analytics for Target Implementation](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md). For information about implementing A4T with the [!DNL Platform Web SDK], see [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html){target=_blank}.

## Provisioning {#provisioning}

The integration is enabled on new activities when [!DNL Analytics] is selected as the reporting source. Existing activities are not affected after the implementation changes described on this page are made.

Setting up [!DNL Analytics] as the reporting source for [!DNL Target] includes several implementation steps, followed by a provisioning step. Reading through the whole process before implementing is advisable. After the steps are complete, [!DNL Analytics] can be used as the reporting source once the integration is enabled for the account.

>[!IMPORTANT]
>
>The account must be provisioned for the integration before A4T can be used. To request provisioning, use the [Marketing Cloud Integrations Provisioning Form](https://survey.adobe.com/jfe/form/SV_ekBHTLSoP5Zki2y){target=_blank}. The provisioning process can take up to five business days.

### Shared audiences {#shared-audiences}

The provisioning form includes the **[!UICONTROL Shared Audiences]** option under "[!UICONTROL For which capabilities are you requesting provisioning]?". Note the following information before filling in the form.

![Request form](/help/main/c-integrating-target-with-mac/a4t/assets/request-form.png)

Requesting **[!UICONTROL Shared Audiences]** enables [!UICONTROL Target] and [!UICONTROL Adobe Audience Manager] (AAM) to share information, in this case audiences.

>[!IMPORTANT]
>
>This integration between [!UICONTROL Target] and AAM comes with extra costs. Each [!UICONTROL Target] call in AAM is billed.

## Data collection changes {#data-collection-changes}

The following sections describe how the integration affects visitor identification, the latency of [!DNL Analytics] data and the supplemental ID that A4T relies on.

### Visitor ID service {#visitor-id-service}

The [!DNL Visitor ID service] creates a shared [!DNL Visitor ID] across the [!DNL Adobe Experience Cloud]. It does not replace the [!DNL Target] mboxPC id or the [!DNL Audience Manager] UUID, but it does replace the way [!DNL Analytics] identifies new visitors. When the service is set up properly, returning [!DNL Analytics] visitors are also identified by their old [!DNL Analytics] ID. In addition, the [!DNL Target] mboxPCid remains intact, so no [!DNL Target] visitor profile data is lost when upgrading to the [!DNL Visitor ID service].

The [!DNL Visitor ID service] must execute before the [!DNL Analytics] and [!DNL Target] page code. Make sure that `VisitorAPI.js` appears above the tags for all other [!DNL Experience Cloud] solutions.

### Latency {#section_9489BE6FD21641A4844E591711E3F813}

After the integration is enabled, [!DNL Analytics] latency increases by an extra 5-10 minutes. The increase allows data from [!DNL Analytics] and [!DNL Target] to be stored on the same hit, which makes it possible to break down activities by page and site section.

The increase is reflected in all [!DNL Analytics] services and tools, including live stream and real-time reporting, and applies in the following scenarios:

* For live stream, real-time reports and API requests, and current data for traffic variables, only hits with a supplemental data ID are delayed.
* For current data on conversion metrics, finalized data and data feeds, all hits are delayed by an extra 5-7 minutes.

The latency increase starts after the [!DNL Experience Cloud] Visitor ID service is implemented, even if the integration is not fully implemented.

### Supplemental ID {#section_2C1F745A2B7D41FE9E30915539226E3A}

For A4T to work properly, every [!DNL Target] call that an A4T activity uses to deliver content or record the goal metric must have a corresponding [!DNL Analytics] hit that shares the supplemental ID.

Hits that contain data from both [!DNL Analytics] and [!DNL Target] carry a supplemental data ID. This ID is visible in the [Adobe Experience Cloud Debugger](https://experienceleague.adobe.com/docs/debugger/using/experience-cloud-debugger.html) as the `sdid` parameter, for example `sdid=2F3C18E511F618CC-45F83E994AEE93A0`. The ID is generated whenever the following criteria are met:

* The Visitor ID service is implemented.

When [troubleshooting](/help/main/c-integrating-target-with-mac/a4t/c-a4t-troubleshooting/a4t-troubleshooting.md), confirm that the supplemental ID is present on [!DNL Analytics] hits.

## Client-side Analytics logging {#client-side}

When at.js, the [!DNL Experience Cloud Visitor ID Service] and appMeasurement.js are on the page, [!DNL Analytics] and [!DNL Target] stitch events correctly in the backend for reporting and analytics purposes, as long as the correct supplemental ID is included from the page. No additional operations are needed for A4T to function correctly.

In some cases, more control over when and how analytics data related to [!DNL Target] is sent to [!DNL Analytics] may be wanted. For example, an in-house analytics tool may be used for internal purposes, while the data must also be sent to [!DNL Analytics] through that tool so that other members of the organization can continue to use [!DNL Analytics] as a visual reporting source. For more information, see the step that references at.js on all site pages in [Implementation steps for at.js](/help/main/c-integrating-target-with-mac/a4t/a4timplementation.md#section_73961BAD5BB4430A95E073DE5C026277) in *Analytics for Target Implementation*.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-before-implement.md}}
