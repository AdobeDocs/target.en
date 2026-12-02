---
keywords: json offer;create json offer
description: Learn how to create JSON offers in [!DNL Adobe Target] and how to retrieve their content in a page or an application.
title: Create JSON offers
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
# Create JSON offers {#create-json-offers}

>[!BEGINSHADEBOX]

**On this page:** Learn how to create JSON offers in [!DNL Adobe Target] and how to retrieve their content in a page or an application.

>[!ENDSHADEBOX]

JSON offers are created in the **[!UICONTROL Offer Library]** of [!DNL Adobe Target] for use in the **[!UICONTROL Form-Based Experience Composer]**. In form-based activities, they support use cases where [!DNL Target] decisioning must send an offer in JSON format, for consumption in an SPA framework or in server-side integrations.

## JSON considerations

The following information applies to JSON offers:

* JSON offers are currently available only for **[!UICONTROL A/B Test]**, **[!UICONTROL Automated Personalization]** (AP), and **[!UICONTROL Experience Targeting]** (XT) activities.
* JSON offers can be used only in [form-based activities](/help/main/c-experiences/form-experience-composer.md).
* JSON offers can be retrieved directly with the [Server Side APIs and the Mobile Node.js, Java, .NET, and Python SDKs](https://experienceleague.adobe.com/en/docs/target-dev/developer/server-side/server-side-overview){target=_blank}.
* In the browser, JSON offers can be retrieved only with at.js 1.2.3 or later, through [getOffer()](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffer){target=_blank}, by filtering the actions on the `setJson` action.
* JSON offers are delivered as native JSON objects rather than as strings. Consumers of these objects no longer need to handle them as strings and convert them to JSON objects.
* Unlike other offers, such as HTML offers, JSON offers are not applied automatically, because they are non-visual. Developers must write code that explicitly gets the offer with [getOffer()](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-getoffer){target=_blank}.

## Create a JSON offer {#section_BB9C72D59DEA4EFB97A906AE7569AD7A}

A JSON offer holds the JSON content that [!DNL Target] decisioning sends to an SPA framework or to a server-side integration.

1. Click **[!UICONTROL Offers]** > **[!UICONTROL Code Offers]**.

1. Click **[!UICONTROL Create Offer]** > **[!UICONTROL JSON Offer]**.

    ![Change Redirect Offer dialog with one redirect offer selected and the Add button](assets/json_offer.png)

1. Enter a name for the offer.

1. (Conditional) For a [[!DNL Target Premium] account](/help/main/c-intro/intro.md#premium), select the [workspace](/help/main/administrating-target/c-user-management/property-channel/property-channel.md#workspace).
1. (Conditional) Select the profile attributes.

   Real-Time CDP profile attributes can be shared with [!DNL Target] for use in HTML and JSON offers. See [Share Real-Time CDP Profile Attributes with [!DNL Target]](/help/main/c-integrating-target-with-mac/integrating-with-rtcdp.md#rtcdp-profile-attributes).

1. Type or paste the JSON code in the **[!UICONTROL Code]** box.

   ![Create JSON Offer dialog with the Name and Workspace fields, the Profile Attributes list with the Adobe Experience Platform and Adobe Target folders, and the Code box](/help/main/c-experiences/c-manage-content/assets/json-example.png)

1. Click **[!UICONTROL Create]**.

To display only JSON offers in the **[!UICONTROL Offers]** library, click the **[!UICONTROL Show filters]** icon ( ![Show Filters icon](/help/main/assets/icons/Filter.svg) ), then select the **[!UICONTROL JSON Offers]** check box.

## Structure of the actions array {#section_A54F7BB2B55D4B7ABCD5002E0C72D8C9}

JSON offers are supported only in activities created with the [Form-Based Experience Composer](/help/main/c-experiences/form-experience-composer.md). Currently, JSON offers can be used only through direct API or SDK calls.

The actions passed to the success callback are an array of objects. For example, a single JSON offer can have the following content:

```json
{ 
  "demo": {"a": 1, "b": 2} 
}
```

The actions array then has the following structure:

```javascript
[ 
 { 
   action: "setJson", 
   content: [{ 
     "demo": {"a": 1, "b": 2} 
   }] 
 }  
]
```

To extract the JSON offer, iterate through the actions, find the action with the `setJson` action, then iterate through the content array.

## Example: access an attribute {#section_85B07907B51A43239C8E3498EF58B1E5}

In this example, the following JSON offer is delivered to a web page:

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

The following code accesses the `greeting` attribute:

```javascript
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

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-create-json-offer.md}}
