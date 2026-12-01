---
keywords: json offer;create json offer
description: Learn how to create JSON offers for use in the [!UICONTROL Form-Based Experience Composer].
title: How Do I Create JSON Offers?
feature: Experiences and Offers
role: User, Developer
level: Experienced
exl-id: 793665a4-4cd6-458f-8225-ba23e503a115
TQID: 'https://experienceleague.adobe.com/BI7N44iK4Ce2xOiz1vgh4O9efGZFAvK83RsL1368ItU'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
---
# Create JSON offers

Create JSON offers in the [!UICONTROL Offer Library] in [!DNL Adobe Target] for use in the [!UICONTROL Form-Based Experience Composer].

JSON offers can be used in form-based activities to enable use cases where [!DNL Target] decisioning is required to send an offer in JSON format for consumption in SPA framework or server-side integrations.

## JSON considerations

Consider the following information as you work with JSON offers:

* JSON offers are currently available only for [!UICONTROL A/B Test], [!UICONTROL Automated Personalization] (AP), and [!UICONTROL Experience Targeting] (XT) activities. 
* JSON offers can be used in [form-based activities](/help/main/c-experiences/form-experience-composer.md) only. 
* JSON offers can be retrieved directly when you are using the [Server Side APIs and Mobile Node.js, Java, .NET, and Python SDKs](https://experienceleague.adobe.com/en/docs/target-dev/developer/server-side/server-side-overview){target=_blank}. 
* In the browser, JSON offers can be retrieved only via at.js 1.2.3 (or later) and using [getOffer()](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffer){target=_blank} by filtering actions using the `setJson` action. 
* JSON offers are delivered as native JSON objects rather than as strings. Consumers of these objects are no longer required to handle objects as strings and convert them to JSON objects. 
* JSON offers are not applied automatically as opposed to other offers (such as HTML offers) because JSON offers are non-visual offers. Developers must write code to explicitly get the offer using [getOffer()](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffer){target=_blank}. 

## Create a JSON offer {#section_BB9C72D59DEA4EFB97A906AE7569AD7A}

1. Click **[!UICONTROL Offers]** > **[!UICONTROL Code Offers]**.  
1. Click **[!UICONTROL Create Offer]** > **[!UICONTROL JSON Offer]**.
1. Type an offer name.
1. (Conditional) If you have a [[!DNL Target] Premium account](/help/main/c-intro/intro.md#premium), choose the desired [workspace](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#workspace).
1. (Conditional) Choose the desired profile attributes.
1. Type or paste your JSON code in the **[!UICONTROL Code]** box. 
1. Click **[!UICONTROL Create]**.

## JSON example {#section_A54F7BB2B55D4B7ABCD5002E0C72D8C9}

JSON offers are supported only in activities created using the [Form-Based Experience Composer](/help/main/c-experiences/form-experience-composer.md). Currently the only way to be able to use JSON offers is via direct API/SDK calls.

Here is an example:

![Create JSON offer dialog box](/help/main/c-experiences/c-manage-content/assets/json-example.png)

The actions passed to success callback is an array of object. Assuming that you have a single JSON offer, that has this content:

```json
{ 
  "demo": {"a": 1, "b": 2} 
}
```

The actions array has this structure:

```json
[ 
 { 
   action: "setJson", 
   content: [{ 
     "demo": {"a": 1, "b": 2} 
   }] 
 }  
]
```

To extract the JSON offer, you iterate through actions and find the action with the `setJson` action, and then iterate through the content array.

## Use case {#section_85B07907B51A43239C8E3498EF58B1E5}

Let's say the following JSON offer gets delivered to your web page:

```json
{ 
    "_id": "5a65d24d8fafc966921e9169", 
    "index": 0, 
    "guid": "7c006504-c6f7-468d-a46f-f72531ea454c", 
    "isActive": true, 
    "balance": "$2,075.06", 
    "picture": "https://placehold.it/32x32", 
    "tags": [ 
      "esse", 
      "commodo", 
      "excepteur"
    ], 
    "friends": [ 
      { 
        "id": 0, 
        "name": "Carla Lyons" 
      }, 
      { 
        "id": 1, 
        "name": "Ollie Mooney" 
      } 
    ], 
    "greeting": "Hello, Stephenson Fernandez! You have 4 unread messages.", 
    "favoriteFruit": "strawberry" 
} 
  
```

The following code shows how to access the "greeting" attribute:

```json
adobe.target.getOffer({   
  "mbox": "name_of_mbox", 
  "params": {}, 
  "success": function(offer) {           
        console.log(offer[0].content[0].greeting); 
  },   
  "error": function(status, error) {           
      console.log('Error', status, error); 
  } 
});
```

## JSON offer example using Real-time CDP Profile Attributes

Real-time CDP Profile Attributes can be shared with [!DNL Target] for use in HTML and JSON offers.

For more information, see [Share Real-time CDP Profile Attributes with [!DNL Target]](/help/main/c-integrating-target-with-mac/integrating-with-rtcdp.md#rtcdp-profile-attributes).

## Filtering offers by the JSON offer type {#section_52533555BCE6420C8A95EB4EB8907BDE}

You can filter the [!UICONTROL Offers] library by the JSON offer type by clicking the **[!UICONTROL Show filters]** icon ( ![Show Filters icon](/help/main/assets/icons/Filter.svg) ), then by selecting the **[!UICONTROL JSON Offers]** checkbox.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-create-json-offer.md}}
