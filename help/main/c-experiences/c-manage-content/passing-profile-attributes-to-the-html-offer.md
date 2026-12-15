---
keywords: dynamic data;assets;data;offers;personalized offers;personal offers;token replace
description: Learn how to display visitor and activity information in offers with dynamic values that [!DNL Adobe Target] replaces on the server side.
title: Pass dynamic data into offers
feature: Experiences and Offers
role: User, Developer
level: Intermediate
exl-id: b8f9c6eb-1000-41a2-aa3f-bc42c1ef5669
TQID: 'https://experienceleague.adobe.com/SzzxgYAYlWviRCrG-LhAixFJbgHEN73shrt7jZOmp4Y'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
---
# Pass dynamic data into offers {#pass-dynamic-data}

>[!BEGINSHADEBOX]

**On this page:** Learn how to display visitor and activity information in offers with dynamic values that [!DNL Adobe Target] replaces on the server side.

>[!ENDSHADEBOX]

Offers can display visitor information stored in the [!DNL Adobe Target] profile. Activity information, such as the name of the activity or of the experience, can be used in the same way. A single offer then returns personalized content based on the interests, past behavior, and overall profile of each visitor.

Preferences, behaviors, and status of a visitor can be stored in the profile, so the message can be repeated on the next visits. Dynamic offers also scale: a single offer within an activity displays personalized messages for all visitors. As the intent of a visitor changes, the content of the website reflects those changes automatically.

## Business cases

* Promote a discounted offer to "refill" or "replenish" the last product purchased. Instead of a separate offer for every item in the catalog, one offer with dynamic text reads the "last product purchased" from the profile and displays a link in the offer.
* A visitor arrives on the landing page with `keyword=world cup`. The offer displays the term *World cup*.
* Personalize a recommendations label with information such as (1) the last item added to the cart of the visitor (Nike Air Max 1000s), (2) the color preference of the visitor (black), and (3) the favorite non-shoe category of the visitor (hoodies). Example: "Accessorize your 'Nike Air Max 1000s' with these cool 'black' 'hoodies'!"

## Example

With at.js 2.x, the profile parameter is passed in the page load request with [targetPageParams()](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/targetpageparams.html):

```javascript
targetPageParams = function() {
  return {
    "profile.keyword": "World Cup"
  };
};
```

The offer then uses the parameter:

* HTML offer code: `Get your ${profile.keyword} information here!`
* Text displayed to the visitor: Get your World Cup information here!

## Values available for token replacement {#token-values}

The following values can be replaced by their content in an offer:

|Value|Examples|
|--- |--- |
|In-mbox profile parameters|`${profile.age}`|
|Script profile parameters|`${user.lifetimeSpend}`|
|Mbox parameters|`${mbox.favoriteColor}`|
|Campaign information|`${campaign.name}`, `${campaign.recipe.name}`, `${campaign.id}`, `${campaign.recipe.id}`, and `${campaign.recipe.trafficType}`|
|Unique visitor ID|`${user.pcId}`|
|Unique session ID|`${user.sessionId}`|
|First session of the visitor (true or false)|`${user.isFirstSession}`|
|Past behavior|`${user.endpoint.lastPurchasedEntity}`, `${user.endpoint.lastViewedEntity}`, `${user.endpoint.mostViewedEntity}`, `${user.endpoint.categoryAffinity}`|

For debugging purposes, information such as `${campaign.name}`, `${campaign.id}`, `${campaign.recipe.name}`, `${campaign.recipe.id}`, `${offer.name}`, and `${offer.id}` can be logged in the console.

For [!DNL Recommendations] designs, see the additional examples in [Design Overview](/help/main/c-recommendations/c-design-overview/design-overview.md).

## Implementation

Profile parameters passed into an mbox use the following syntax:

```text
${profile.parameter}
```

Profile parameters created in a profile script use the following syntax:

```text
${user.parameter}
```

In a [!DNL Recommendations] design, a dynamic attribute renders properly only with a backslash ( &#92; ) before the dollar sign ( $ ):

```text
\${user.endpoint.lastViewedEntity}
```

These variables are replaced with their value on the server side, so the display requires no quotes or other JavaScript.

Values exposed to offers can also have a default value, with the following syntax:

```text
${user.testAttribute default="All Items!"}
```

When `testAttribute` does not exist or is blank, "All Items!" is written out. When an empty attribute value is valid and must be written out instead of the default, use:

```text
${user.testAttribute default="All Items!" show_blank="true"}
```

Displayed values can also be escaped and unescaped. For example, a value with an apostrophe can be escaped so that it does not break the JavaScript on the page: offers are written in JavaScript, so a single apostrophe can be confused with a quote. For example:

```text
${user.encodedValue encode="unescape"}
```

```text
${user.unencodedValue encode="escape"}
```

Offer parameters (`offer.name`, `offer.id`) used in the content of an offer are evaluated at the experience level. When the offer is one of several offers set on an experience, the parameter takes the value of the last added offer.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-passing-profile-attributes-to-the-html-offer.md}}
