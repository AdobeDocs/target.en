---
keywords: ajo;adobe journey optimizer;adobe journey optimizer target integration;recommendations;target recommendations;integration
description: Integrate [!DNL Adobe Target Recommendations] with [!DNL Adobe Journey Optimizer].
title: Integrate Target Recommendations and Adobe Journey Optimizer
feature: Integrations
role: User
level: Intermediate
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="See what's included in Target Premium."
badgeBeta: label="Beta" type="Informative" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html#beta newtab=true" tooltip="What are Beta features in [!DNL Adobe Target]."
hide: true
hidefromtoc: true
exl-id: 81bbbd51-47fc-4e23-a1cb-7c18fea1c159
TQID: https://experienceleague.adobe.com/JA--Ll80bDZwn9WtGqIb-z3YxyJLOvOYPzuhZeKA17w
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
---
# Integrate [!DNL Adobe Target Recommendations] and [!DNL Adobe Journey Optimizer] {#recs-ajo-integration}

>[!BEGINSHADEBOX]

**On this page:** Learn how [!DNL Adobe Target Recommendations] integrates with [!DNL Adobe Journey Optimizer], including the requirements and sample use cases.

>[!ENDSHADEBOX]

This page provides use cases and guidance for integrating [!DNL Adobe Target Recommendations] with [!DNL Adobe Journey Optimizer], to deliver connected, contextual, and personalized customer experiences.

The integration helps drive more conversions and shows the impact of email messages that contain personalized recommendations.

## Requirements {#requirements}

The following requirements apply to the [!DNL Target Recommendations] and [!DNL Adobe Journey Optimizer] integration.

| Requirement | Details |
|---|---|
| [!DNL Adobe Target] | [[!DNL Adobe Target Premium]](/help/main/c-intro/intro.md#premium) implemented using the [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/aep/aep-web-sdk-overview){target=_blank}. This feature is not available with a [!DNL Target Standard] license or when [!DNL Target] is implemented with at.js or other [!DNL Target] SDKs. |
| [!DNL Adobe Journey Optimizer] | [[!DNL Adobe Journey Optimizer]](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/ajo-home){target=_blank}. |

## Sample use cases {#sample-use-cases}

The following use cases are a few of the possible use cases for integrating [!DNL Target Recommendations] with [!DNL Adobe Journey Optimizer].

### Personalized email after cart abandonment

[!DNL Adobe Journey Optimizer] sends a personalized email after cart abandonment. This use case is based on a customer visiting a website, placing items in the shopping cart, and then leaving the site without completing the purchase process.

After a specified period, perhaps a few hours or a day, a custom action in [!DNL Journey Optimizer] makes a call to [!DNL Target Recommendations] to determine the contents of the abandoned shopping cart using a [cart-based recommendations](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md) algorithm. [!DNL Journey Optimizer] then sends this visitor a personalized email as a reminder that the purchasing process was not completed, along with images and links to the abandoned items.

For example, a visitor visits the website of a clothing company and places two winter coats and a sweatshirt in the shopping cart. The visitor then gets distracted and leaves the website, or is unsure of the purchases and closes the browser or app.

### Bulk email after site visits to remind visitors which items were viewed

[!DNL Adobe Journey Optimizer] sends a bulk email after site visits to remind visitors which items were viewed. This use case is based on visitors visiting a website, viewing various items, and then leaving the site or app without placing items in the shopping cart.

After a specified period, a custom action in [!DNL Journey Optimizer] makes a call to [!DNL Target Recommendations] to determine which items each visitor viewed, using the [!DNL Adobe Experience Cloud Identifier] (ECID) of each visitor, the [!DNL Target] profile of the visitor, and a [user-based](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md) algorithm. [!DNL Adobe Journey Optimizer] then sends each member of the qualified audience a personalized email with images and links to the items that the visitor viewed, to get the visitor to return and make a purchase.

In this scenario, the **[!UICONTROL Experience Cloud Visitor ID]** (ECID) and the contents of the [!DNL Target] profile of each visitor are used to generate the recommendation based on the recently viewed algorithm.

For example, a visitor visits a retail website and views several watches. The [!DNL Target] profile of this visitor is updated with a list of the viewed watches. Using the ECID and the [!DNL Target] profile of the visitor, [!DNL Target] sends the recommendation to [!DNL Journey Optimizer]. [!DNL Journey Optimizer] then sends an email containing images and links to the watches that this visitor viewed, using the recently viewed algorithm. Another visitor receives a personalized email containing images and links to the items that this visitor viewed. Each email message is personalized for each visitor.

### Bulk email to qualified visitors after site visits to suggest popular items

[!DNL Adobe Journey Optimizer] sends a bulk email to qualified visitors after site visits to suggest popular items. This use case is based on a visitor visiting a website, but not viewing any particular items. The email is sent in bulk to all the visitors who qualify for a particular audience.

For example, a visitor does not view any particular watches. Perhaps the visitor simply clicked around the site and viewed category pages or blog entries. As a result, the [!DNL Target] profile does not have specific information about recently viewed items. In this situation, [!DNL Target Recommendations] uses a [backup recommendation](/help/main/c-recommendations/c-algorithms/backup-recs.md) so that [!DNL Journey Optimizer] can send an email with images and links to popular items on the website, to get the visitor to return and possibly make a purchase.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-ajo-recs-ajo-integration.md}}
