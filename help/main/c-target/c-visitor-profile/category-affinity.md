---
keywords: affinity;category affinity
description: Learn about category affinity in [!DNL Adobe Target] that automatically captures categories a user visits and then calculates the user's affinity for the category so it can be targeted and segmented on.
title: What Is Category Affinity?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 9478a7fb-e4b5-46d9-be73-b72cb99c3e5e
TQID: https://experienceleague.adobe.com/B5H-MhD005gmDbRErDOmfifwk-WIsOubWUYpQagRKgU
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
---
# Category affinity {#category-affinity}

>[!BEGINSHADEBOX]

**On this page:** Learn how category affinity captures the categories that a visitor views, how the affinity score is calculated, and how to target visitors based on it.

>[!ENDSHADEBOX]

The category affinity feature in [!DNL Adobe Target] automatically captures the categories of a site that a user visits and then calculates the affinity of the user for each category, so that it can be targeted and segmented on. Category affinity helps to ensure that content is targeted to visitors who are most likely to act on that information.

## When to use category affinity {#when-to-use}

A visitor's activity in one session, such as which category is viewed most often, can be used for targeting in subsequent visits. Each category page a visitor views during a session is captured, and the "favorite" category of the visitor is calculated based on a recency and frequency model. Then, every time the visitor returns to the home page, the hero image area can be targeted to show content related to the favorite category of that user.

For example, an online seller of musical instruments wants to target sales promotions on bass guitars to visitors who have already expressed interest in guitars in the past. Using category affinity, offers can be created that display only to visitors with this category affinity.

## Pass category affinity information to [!DNL Target] {#pass-category-information}

Whenever a user visits the site, profile parameters specific to the visitor are recorded in the [!DNL Target] database. This data is tied to the cookie of the user. One useful parameter is `user.categoryId`, an mbox parameter assigned on a product page. As the visitor continues to browse, or returns for another session, the categories of products a particular user views can be recorded. Category information can also be recorded by passing it in one of the following ways:

* As the mbox parameter `user.categoryId` in any mbox (including a nested mbox).
* As a URL parameter `user.categoryId`.
* In [!DNL Target] page parameters with a global mbox.

See the account representative for more details.

Separate categories with a comma to include an item in multiple categories. For example:

* `user.categoryId=clothing,shoes,nike,running,nike clothing,nike shoes,nike running shoes`

Based on the frequency and recency of visits to the product categories, the category affinity (if any) of a user is recorded. Category affinity can be used to target populations for activities.

Use `user.categoryAffinities[]` in a profile script to return an array of the affinities that a visitor has populated. For more information, see [user.categoryAffinities under Objects and methods in Profile attributes](/help/main/c-target/c-visitor-profile/profile-parameters.md#objects).

>[!IMPORTANT]
>
>The `user.categoryId` attribute used for the category affinity algorithm is distinct from the `entity.categoryId` attribute used for [!DNL Adobe Target Recommendations]' product and content recommendations. `user.categoryId` is required to track the favorite category of a user. `entity.categoryId` is required to base recommendations on the category of the current page or current item. Pass both values to [!DNL Target] to use both capabilities.

## Category affinity algorithm {#algorithm}

The category affinity algorithm works as follows:

* Ten points for the first category viewed
* Five points for each category clicked after the first
* When a new category is clicked, 1 is subtracted from all previously clicked categories
* If a category was already clicked (seen), clicking it again does not subtract 1 from all other categories
* If a sixth new category is clicked, the lowest scored category of the first five categories is dropped from the calculation
* At the end of the session, all values are divided by 2

>[!NOTE]
>
>When several categories are passed within a single mbox call, the order of categories in `categoryAffinities` is not guaranteed. An arbitrary category is recorded first and receives a score of 10.

### Example: category affinity algorithm {#algorithm-example}

In the first session, a user views the `mens-clothing` category, then `accessories`, then `jewelry`, then `accessories` again. When the session ends and the user later returns to the site, the scores are halved:

| Category | Score at the end of the session | Calculation | Score after halving |
| --- | --- | --- | --- |
| `accessories` | 9 | +5 – 1 + 5 | 4.5 (9/2) |
| `mens-clothing` | 8 | +10 – 1 – 1 | 4 (8/2) |
| `jewelry` | 5 | +5 | 2.5 (5/2) |

In the next session, the user then views, in order, `jewelry`, `accessories`, `beauty`, `shoes` and `womens-clothing`. When the session ends and the user later returns to the site, the scores are halved again:

| Category | Score at the end of the session | Calculation | Score after halving |
| --- | --- | --- | --- |
| `accessories` | 6.5 | 4.5 + 5 – 1 – 1 – 1 | 3.3 (6.5/2) |
| `womens-clothing` | 5 | +5 | 2.5 (5/2) |
| `jewelry` | 4.5 | 2.5 + 5 – 1 – 1 – 1 | 2.3 (4.5/2) |
| `shoes` | 4 | +5 – 1 | 2 (4/2) |
| `beauty` | 3 | +5 – 1 – 1 | 1.5 (3/2) |

The `mens-clothing` category is dropped after the final click of `womens-clothing`, as the lowest-scoring category with a score of 1 (4 – 1 – 1 – 1).

## Use category affinity for targeting {#targeting}

Use a category affinity audience for targeting in an activity.

### Create an audience to use category affinity {#create-audience}

Create the audience to target visitors based on the categories they view most often.

1. Choose one of the following options:

   * **Create a new audience:** From the **[!UICONTROL Audiences]** list, click **[!UICONTROL Create Audience]**.
   * **Copy an existing audience:** From the **[!UICONTROL Audiences]** list, hover over the desired audience, then click the **[!UICONTROL Copy]** icon. The copy can then be edited to create a similar audience.

1. Type a descriptive audience name.

1. Click **[!UICONTROL + Add Rule]** > **[!UICONTROL Visitor Profile]**.

1. From the **[!UICONTROL Visitor Profile]** drop-down list, select **[!UICONTROL Category Affinity]**.

   ![Visitor Profile > Category Affinity](assets/affinity.png)

1. Select the desired category: Favorite Category, First Category, Second Category, Third Category, Fourth Category or Fifth Category. The "Favorite Category" and "First Category" options are equivalent.

   ![Category Affinity > Category](assets/affinity-category.png)

1. Choose the evaluator: Contains (case insensitive), Does Not Contain (case insensitive) or Equals.

1. Specify each new value on a separate line (for example, "shoes").

1. Click **[!UICONTROL Save]**.

### Use the category affinity audience in an activity {#use-in-activity}

Category affinity audiences can be used in any activity. During the three-step guided workflow, on the **[!UICONTROL Target]** step, choose the desired audience.

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-category-affinity.md}}
