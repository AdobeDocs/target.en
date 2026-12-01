---
keywords: visual experience composer options;experience composer options;experience options;offer decision;offer decisioning;ajo;journey optimizer
description: Learn how to add an offer decision created in [!DNL Adobe Journey Optimizer] to an activity.
title: Use offer decisions
feature: Integrations
role: User
level: Intermediate
exl-id: cec46d5c-bb5e-4cc9-8785-370f158d3f8e
badge: label="Legacy" type="Informative"
TQID: https://experienceleague.adobe.com/xEae4As4rNbPv-an3Iu8PCMzxftSAmN4iu0PEq6VDFQ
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
---
# Use offer decisions {#offer-decision}

>[!BEGINSHADEBOX]

**On this page:** Learn how to add an offer decision created in [!DNL Adobe Journey Optimizer] to a [!DNL Target] activity, including the requirements, sample use cases and limitations.

>[!ENDSHADEBOX]

[!DNL Adobe Target] with [!DNL Adobe Journey Optimizer] offer decisions determines and delivers the next best offer to visitors on web and mobile.

Offer decisions created in [!DNL Adobe Journey Optimizer] can be added to [!DNL Target] activities (manual **[!UICONTROL A/B Test]** or **[!UICONTROL Experience Targeting]**) using either the **[!UICONTROL Visual Experience Composer]** (VEC) or the **[!UICONTROL Form-Based Composer]**, to test and deliver personalized offers to visitors on the inbound channels powered by [!DNL Target].

For more information about [!DNL Adobe Journey Optimizer] and offer decisions, see [Get started with Journey Optimizer](https://experienceleague.adobe.com/docs/journey-optimizer/using/get-started/get-started.html) and [About Decision Management](https://experienceleague.adobe.com/docs/journey-optimizer/using/offer-decisioning/get-started-decision/starting-offer-decisioning.html).

## Requirements {#requirements}

The following requirements apply to the use of offer decisions in [!DNL Target].

| Requirement | Details |
|---|---|
| Implementation | [!DNL Adobe Target Standard] or [!DNL Adobe Target Premium] implemented using the [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html){target=_blank}. The feature is not available when [!DNL Target] is implemented with at.js or other [!DNL Target] SDKs. |
| [!DNL Adobe Journey Optimizer] | [!DNL Adobe Journey Optimizer Ultimate] (AJO + Offer Decisioning), or [!DNL Adobe Experience Platform] and the **[!UICONTROL Offer Decisioning]** application service add-on. |
| Activity types | The [!DNL Target]/[!DNL Adobe Journey Optimizer] integration supports [manual **[!UICONTROL A/B Test]**](/help/main/c-activities/t-test-ab/test-ab.md#types) and [**[!UICONTROL Experience Targeting]**](/help/main/c-activities/t-experience-target/experience-target.md) (XT) activities only. The feature is not available for other activity types. |

## Sample use cases {#sample-use-cases}

The following examples show how the [!DNL Target]/[!DNL Adobe Journey Optimizer] integration can be used to deliver offer decisions in [!DNL Target] activities.

### Sports merchandising

A marketer for a sporting league wants to personalize content on the homepage (on both the desktop and the mobile website). The content is personalized based on multiple dimensions, and an offer to shop related franchise merchandise is presented. The dimensions are:

* The favorite team of the visitor
* Recent athlete or player activity (for example, team movement, contract updates, or injuries)

For example, a personalized experience is delivered for each of the following regions: Dortmund, Frankfurt, and Bochum, and for users who are implicit and explicit fans of these teams. As metrics, the marketer looks at visits and clicks to the merchandise site.

The marketer designs an **[!UICONTROL A/B Test]** activity (50/50 split) between the default experience and the personalized experience (which includes an offer decision with offers for each region and team). This activity determines the conversion and the lift for the personalized experience versus the control.

### Game streaming platforms

A marketer for a gaming organization wants to deliver a personalized offer for a game streaming platform to desktop and mobile users from different geographies: Germany, France, Mexico, and Brazil. When a visitor accesses the desktop or mobile website from one of those geographies, an offer for game streaming is delivered in the local language and with a corresponding price in the local currency.

In [!DNL Adobe Journey Optimizer], a personalized homepage hero offer can be created for each of the geographies targeted, plus a fallback offer with a default homepage hero. An offer decision that incorporates these offers and their eligibility rules can then be created. Then, in [!DNL Target], an [!DNL Experience Targeting] (XT) activity can be created, and that offer decision can be inserted into the desktop or mobile website to deliver the personalized experience to visitors.

## Create an experience that uses an offer decision {#create-experience}

To test and deliver personalized offers, add an offer decision to an experience of a [!DNL Target] activity.

1. While editing or creating a manual **[!UICONTROL A/B Test]** or **[!UICONTROL Experience Targeting]** (XT) activity in the **[!UICONTROL Visual Experience Composer]** (VEC), click a page element to display the [options menu](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md).

   ![Options menu in the Visual Experience Composer](assets/options-menu1.png)

   >[!NOTE]
   >
   >An experience that uses **[!UICONTROL Offer Decisions]** can also be created in the [**[!UICONTROL Form-Based Experience Composer]**](/help/main/c-experiences/form-experience-composer.md).

1. Click **[!UICONTROL Replace Content]**, then click **[!UICONTROL Offer Decision]**.

   The **[!UICONTROL Offer Decision]** option is available when editing or creating [manual **[!UICONTROL A/B Test]**](/help/main/c-activities/t-test-ab/test-ab.md#types) or [**[!UICONTROL Experience Targeting]**](/help/main/c-activities/t-experience-target/experience-target.md) (XT) activities only. This option is not available for other activity types. The available options in the menu vary depending on the selected element.

   ![Options menu in the Visual Experience Composer](assets/options-menu.png)

1. In the **[!UICONTROL Add Offer Decision]** rail on the right side of the VEC, select the desired sandbox, then click **[!UICONTROL Select Offer decision]**.

   A [sandbox](https://experienceleague.adobe.com/docs/experience-platform/sandbox/ui/overview.html){target=_blank} in [!DNL Adobe Experience Platform] partitions an instance into virtual environments. For example, a production environment and a staging environment can exist. A [placement](https://experienceleague.adobe.com/docs/journey-optimizer/using/offer-decisioning/create-components/creating-placements.html){target=_blank} in [!DNL Adobe Journey Optimizer] helps ensure that the right offer content displays in the right location.

   ![Sandbox and Placements drop-down lists in the Add Offer Decision dialog box](/help/main/c-integrating-target-with-mac/ajo/assets/sandbox-placement.png)

1. Select the desired offer placement and offer decision, then click **[!UICONTROL Add]**.

   ![Select Offer decision dialog box](/help/main/c-integrating-target-with-mac/ajo/assets/select-offer-decision.png)

1. The website displays in the VEC, where the newly created offer decision is shown in the **[!UICONTROL Modifications]** rail. An offer under **[!UICONTROL Offer Preview]** at the bottom of the **[!UICONTROL Offer Decision]** rail can be clicked to examine the offer decision.

   <!--You can examine the various offers contained in the offer by clicking the appropriate icon at the bottom of the [!UICONTROL Offer Preview] dialog box, including the fallback offer. A fallback offer is the default offer displayed when a visitor is not eligible for any of the personalized offers in the collection.-->

   ![Offer preview](assets/offer-preview2.png)

1. Finish creating the activity by completing the **[!UICONTROL Targeting]** and **[!UICONTROL Goals & Settings]** steps of the three-part guided workflow.

   >[!IMPORTANT]
   >
   >To ensure that the [!DNL Target] activity is personalized, make sure that the start and end dates of the current activity are in sync with the start and end dates of the offer decision in [!DNL Adobe Journey Optimizer]. If the [!DNL Target] start and end dates are outside the date range of the offer decision, the default [!DNL Target] content displays to visitors.

## Notes and limitations {#limitations}

Consider the following information when working with offer decisions:

* [[!UICONTROL Analytics as the reporting source]](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T) cannot be used when offer decisions are used in an activity. Choose [!DNL Target] as the reporting source on the **[!UICONTROL Goals and Settings]** page during activity setup if offer decisions are used in the activity.
* Offers with the text/html content type do not support deliveryURL content delivery. The deliveryURL is supported through the [Form-Based Experience Composer](/help/main/c-experiences/form-experience-composer.md) only, where the client is responsible for explicitly fetching and composing the content.
* [!DNL Target] reporting does not provide offer-decision level reporting.
* Visualizing [QA links](/help/main/c-activities/c-activity-qa/activity-qa.md) for [!DNL Target] experiences that contain offer decisions affects frequency capping set in [!DNL Adobe Journey Optimizer] for those offer decisions.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-ajo-offer-decision.md}}
