---
keywords: exclusions
description: Learn how to create exclusions in [!DNL Target Recommendations] to prevent products or content from being recommended to visitors.
title: How Do I Use Exclusions in [!UICONTROL Recommendations] Activities?
feature: Recommendations
role: User
level: Intermediate
exl-id: e41487c7-6d47-4958-8e4b-616a2ad56b3c
TQID: 'https://experienceleague.adobe.com/6-PWkqq5eXAwyLcGGbSqSZmFdJa85yU3x7FPNEt8-2o'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
---
# Exclusions {#exclusions}

>[!BEGINSHADEBOX]

**On this page:** Learn how to create and manage exclusions in [!DNL Adobe Target Recommendations] to prevent products or content from being recommended to visitors.

>[!ENDSHADEBOX]

An exclusion is a subset of products or content that should not be recommended to visitors. Exclusions are available across the entire account. Unlike collections, which are selected for each experience when a [!DNL Recommendations] activity is created, exclusions apply to all activities across the account, and no exclusion group can be assigned during activity creation.

Exclusions are typically used for:

* Products that have been discontinued.
* Items from a catalog that is no longer available. For example, when only the Fall and Winter catalog should be present online, any item from the Summer catalog cannot be purchased.
* Items that might be inappropriate to recommend on most pages or screens (adult products, NC-17 movies, and so forth).
* Products with incomplete metadata fields (missing thumbnail, price, or other important metadata).
* Products that should never be recommended, such as a SKU that exists in the system but is not a purchasable item, or a fake SKU that the QA team uses to simulate a purchase without ordering anything.

>[!IMPORTANT]
>
>Exclusion rules are applied globally to all [environments](/help/main/administrating-target/environments.md).
>
>For detailed information, examples, and use-case scenarios about static and dynamic exclusion rules, see [Use Dynamic and Static Inclusion Rules](/help/main/c-recommendations/c-algorithms/use-dynamic-and-static-inclusion-rules.md#inclusion-rules).

## Create an exclusion

Exclusion rules are defined once and then apply to every [!DNL Recommendations] activity in the account.

1. Click **[!UICONTROL Recommendations]** > **[!UICONTROL Exclusions]** to display the list of existing exclusions.

   >[!NOTE]
   >
   >The "Number of Items" reported for each exclusion on the **[!UICONTROL Exclusions]** list view is the number of products matching the rules for that exclusion within the configured default Recommendations [host group](/help/main/administrating-target/hosts.md) (environment). See [Plan and implement [!DNL Recommendations]](https://experienceleague.adobe.com/en/docs/target-dev/developer/recommendations){target=_blank} in the *Adobe Target Developer Guide* for information about how to change the default host group.


1. Click the **[!UICONTROL Show Filters]** icon ( ![Show Filters icon](/help/main/assets/icons/Filter.svg) ), then choose the desired [environment](/help/main/administrating-target/environments.md) from the **[!UICONTROL Environment]** drop-down list to preview the contents of the exclusion in that environment. By default, results from the default host group are displayed.

    ![Exclusions page with the filters panel open and the Environment list](../assets/exclusions_2.png)

1. Click **[!UICONTROL Create Exclusion]**.

    ![Exclusions page with the Create exclusion button](../assets/exclusions_1.png)

1. Type an exclusion **[!UICONTROL Name]**. An optional description can also be entered.

1. Use the rule builder to define the exclusion.

   Select a parameter in the **[!UICONTROL Rules]** list, select an operator, and then enter one or more values to identify the products. Separate multiple values with commas.

1. Click **[!UICONTROL Create]**.

1. Click the More Actions icon ( ![More Actions icon](/help/main/assets/icons/MoreSmallList.svg) ) next to the desired exclusion in the list, then click the appropriate option: **[!UICONTROL Edit]**, **[!UICONTROL Copy]**, or **[!UICONTROL Delete]**.

    ![Exclusions list with the More Actions menu open, showing Edit, Copy, and Delete](../assets/exclusions_3.png)

<!--
## Create an exclusion using Advanced Search

You can also create exclusions using [!UICONTROL Advanced Search] on the [Catalog Search](/help/main/c-recommendations/c-products/catalog-search.md#save-as) page ( [!UICONTROL Recommendations] > [!UICONTROL Catalog Search] > [!UICONTROL Advanced Search]). 

![Save as dialog](/help/main/c-recommendations/c-products/assets/save-as.png)

After creating a search using "id > contains," for example, you can then click [!UICONTROL Save As] > [!UICONTROL Exclusion].

>[!IMPORTANT]
>
>The [!UICONTROL Advanced Search] functionality is case-insensitive; however, products returned at the time of delivery are based on case-sensitive search. This mismatch might lead to confusion. Ensure that you consider case-sensitivity when you create exclusions based on results using the Advanced Search functionality. For example, if you perform a search for "Holiday," that initial search lists results containing "Holiday" and "holiday." If you then create an exclusion with the intent to exclude products containing "holiday," only products containing "holiday" are excluded. Products containing "Holiday" are not excluded.
-->


## Training video: Create collections and exclusions in Recommendations (7:05) ![Tutorial badge](/help/main/assets/tutorial.png)

This video contains the following information:

* Create a collection
* Create an exclusion

>[!VIDEO](https://video.tv.adobe.com/v/27689)

{{$include /help/_includes/do-not-localize/c-recommendations/ai-augmented-c-products-exclusions.md}}
