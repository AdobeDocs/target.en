---
keywords: visual experience composer options;experience composer options;experience options;offer decision;offer decisioning;ajo;journey optimizer
description: Learn how to add an offer decision created in [!DNL Adobe Journey Optimizer] to an activity.
title: How Do I Use Offer Decisions?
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
# Use offer decisions

Use [!DNL Adobe Target] with [!DNL Adobe Journey Optimizer] offer decisions to determine and deliver the next best offer for your visitors on web and mobile.

Add offer decisions created in [!DNL Adobe Journey Optimizer] to [!DNL Target] activities (manual [!UICONTROL A/B Test] or [!UICONTROL Experience Targeting]) using either the [!UICONTROL Visual Experience Composer] (VEC) or the [!UICONTROL Form-Based Composer] to test and deliver personalized offers to your visitors on your inbound channels powered by [!DNL Target].

For more information about [!DNL Adobe Journey Optimizer] and offer decisions, see the following topics in the *[!DNL Journey Optimizer]* documentation:

* [Get Started with Journey Optimizer](https://experienceleague.adobe.com/docs/journey-optimizer/using/get-started/get-started.html)

* [About Decision Management](https://experienceleague.adobe.com/docs/journey-optimizer/using/offer-decisioning/get-started-decision/starting-offer-decisioning.html)

## Prerequisites 

To use offer decisions in [!DNL Target], you need the following:

* [!DNL Adobe Target Standard] or [!DNL Adobe Target Premium] implemented using the [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html){target=_blank}.

  The feature is not available when implementing [!DNL Target] with at.js or other [!DNL Target] SDKs.

* [!DNL Adobe Journey Optimizer Ultimate] (AJO + Offer Decisioning) or [!DNL Adobe Experience Platform] and the [!UICONTROL Offer Decisioning] application service add-on.

## Sample use cases

The following examples are use cases of how you can use the [!DNL Target]/[!DNL Adobe Journey Optimizer] integration to use offer decisions in [!DNL Target] activities:

### Sports merchandising

As a marketer for a sporting league, you want to personalize content on your homepage (on both desktop and mobile website). You want to personalize content based multiple dimensions and present an offer to shop related franchise merchandise. You are interested in:

* The visitor's favorite team
* Recent athlete / player activity (for example, team movement, contract updates, or injuries)

For example, you want to deliver a personalized experience for each of the following regions: Dortmund, Frankfurt, and Bochum and for users that are implicit and explicit fans of these teams. As metrics, you want to look at visits and clicks to the merchandise site.

You want to design an [!UICONTROL A/B Test] activity (50/50 split) between the default experience and the personalized experience (which includes an offer decision with offers for each region and team). You want to use this activity to determine the conversion and the lift for the personalized experience versus control.

### Game streaming platforms

As a marketer for a gaming organization, you want to deliver a personalized offer for a game streaming platform for desktop and mobile users from different geographies: Germany, France, Mexico, and Brazil. When a visitor accesses the desktop or mobile website from one of those geographies, you want to deliver an offer for game streaming in the local language and with a corresponding price for the local currency.

In [!DNL Adobe Journey Optimizer], you can create a personalized homepage hero offer for each of the geographies targeted plus a fallback offer with a default homepage hero. You can then create an offer decision that incorporates these offers and their eligibility rules. Then, in [!DNL Target], you can create an [!DNL Experience Targeting] (XT) activity and insert that offer decision in your desktop or mobile website to deliver the personalized experience to visitors.

## Create an experience that uses an offer decision:

1. While editing or creating a manual [!UICONTROL A/B Test] or [!UICONTROL Experience Targeting] (XT) activity in the [!UICONTROL Visual Experience Composer] (VEC), click a page element to display the [options menu](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md).

   ![Options menu in the Visual Experience Composer](assets/options-menu1.png)

   >[!NOTE]
   >
   >You can also create an experience that uses [!UICONTROL Offer Decisions] in the [[!UICONTROL Form-Based Experience Composer]](/help/main/c-experiences/form-experience-composer.md).

1. Click **[!UICONTROL Replace Content]**, then click **[!UICONTROL Offer Decision]**.

   The [!UICONTROL Offer Decision] option is available when editing or creating [manual [!UICONTROL A/B Test]](/help/main/c-activities/t-test-ab/test-ab.md#types) or [[!UICONTROL Experience Targeting]](/help/main/c-activities/t-experience-target/experience-target.md) (XT) activities only. This option is not available for other activity types. The available options in the menu vary depending on the selected element.

   ![Options menu in the Visual Experience Composer](assets/options-menu.png)

1. In the **[!UICONTROL Add Offer Decision]** rail on the right side of the VEC, select the desired sandbox, then click Select Offer Decision.placement.

   A [sandbox](https://experienceleague.adobe.com/docs/experience-platform/sandbox/ui/overview.html){target=_blank} in the [!DNL Adobe Experience Platform] lets you partition your instance into virtual environments. For example, you might have a production environment and a staging environment. A [placement](https://experienceleague.adobe.com/docs/journey-optimizer/using/offer-decisioning/create-components/creating-placements.html){target=_blank} in [!DNL Adobe Journey Optimizer] helps ensure that the right offer content displays in the right location.

   ![Sandbox and Placements drop-down lists in the Add Offer Decision dialog box](/help/main/c-integrating-target-with-mac/ajo/assets/sandbox-placement.png)

1. Select the desired offer placement and offer decision, then click **[!UICONTROL Add]**.

   ![Select Offer decision dialog box](/help/main/c-integrating-target-with-mac/ajo/assets/select-offer-decision.png)

   Your web site displays in the VEC where you can see the newly created offer decision in the [!UICONTROL Modifications] rail. You can click an offer under [!UICONTROL Offer Preview] at the bottom of the [!UICONTROL Offer Decision] rail to examine the offer decision.

   <!--You can examine the various offers contained in the offer by clicking the appropriate icon at the bottom of the [!UICONTROL Offer Preview] dialog box, including the fallback offer. A fallback offer is the default offer displayed when a visitor is not eligible for any of the personalized offers in the collection.-->

   ![Offer preview](assets/offer-preview2.png)

1. Finish creating the activity by completing the [!UICONTROL Targeting] and [!UICONTROL Goals & Settings] steps of the three-part guided workflow.

   >[!IMPORTANT]
   >
   >To ensure that the [!DNL Target] activity is personalized, make sure the current activity start/end dates are in sync with the offer decision's start/end dates in [!DNL Adobe Journey Optimizer]. If the [!DNL Target] start/end dates are outside the offer decision's start/end date range, the default [!DNL Target] content displays to visitors.

## Notes and limitations

Consider the following information as you work with offer decisions:

* The offer decisioning integration works for [!DNL Target] implementations based on the [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html){target=_blank}. This feature is not available when implementing [!DNL Target] with at.js or other [!DNL Target] SDKs.

* The [!DNL Target]/[!DNL Adobe Journey Optimizer] integration supports [manual [!UICONTROL A/B Test]](/help/main/c-activities/t-test-ab/test-ab.md#types) and [[!UICONTROL Experience Targeting]](/help/main/c-activities/t-experience-target/experience-target.md) (XT) activities only. This feature is not available for other activity types.

* You cannot use [[!UICONTROL Analytics as the reporting source]](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T) if you are using offer decisions in an activity. Choose [!DNL Target] as the reporting source in the [!UICONTROL Goals and Settings] page during activity setup if you use offer decisions in the activity.

* Offers with the text/html content type do not support deliveryURL content delivery. The deliveryURL is supported through the [Form-Based Experience Composer](/help/main/c-experiences/form-experience-composer.md) only where the client is responsible for explicitly fetching and composing the content.

* [!DNL Target] reporting does not provide offer-decision level reporting.

* Visualizing [QA links](/help/main/c-activities/c-activity-qa/activity-qa.md) for [!DNL Target] experiences that contain offer decisions affects frequency capping set in [!DNL Adobe Journey Optimizer] for those offer decisions.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-ajo-offer-decision.md}}
