---
keywords: recommendations;market;multi-market;region;regional;environment;collection;item attribute;profile attribute;backup
description: Learn how to show visitors recommendations that match their market in Adobe Target Recommendations.
title: Deliver market-specific recommendations
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="See what's included in Target Premium."
hide: hide-from-toc
feature: Recommendations
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
---
# Deliver market-specific recommendations

Businesses that sell in several countries or regions often need each market to see its own products, ranked by what shoppers in that market actually view and buy. Without extra configuration, [!DNL Adobe Target Recommendations] builds one candidate pool for the whole catalog, so a visitor can receive a product that is not sold locally, or an empty slot when the local catalog is small.

You can address this with the existing capabilities of [!DNL Recommendations]. This page helps you decide which approach fits your catalog and sites, then explains how to configure it and how to handle markets with little data.

## Before you start

* Your account includes [!DNL Target Premium], which provides **[!UICONTROL Recommendations]** activities.
* Your implementation can tell which market a visitor is shopping in. Base this on the storefront or shipping region that the visitor selected rather than on physical location.
* The catalog, request parameters, profile attributes, and activity settings use the same market values. The examples on this page use `UK` and `FR`, and the attribute names are illustrative.

For general implementation requirements, see [Plan and implement Recommendations](/help/main/c-recommendations/plan-implement.md).

## Decide which approach to use

A market-specific experience answers two different questions:

* Eligibility decides which products a visitor may receive. 

* Ranking decides which of those products appear first, and which behavior drives that order. 

Each approach below answers one or both.

|If your situation is...|Use|It controls|
|---|---|---|
|Products carry an attribute that names their market, and you want popular products from that market|[Popularity by item attribute](#item-attribute)|Ranking within a product group|
|Each market has its own domains, such as `example.co.uk` and `example.fr`|[Separate environments](#environments)|Eligibility and ranking, because each environment computes its own results|
|Only some products are sold in a given market, and you can target the visitors of that market|[Collections with audiences](#collections)|Eligibility only|
|You want products that are popular with the shoppers of a market, wherever the products come from|[Popularity by profile attribute](#profile-attribute)|Ranking by shopper market|

The two popularity approaches differ in what they group. Suppose a product sells in both the UK and France, and French shoppers buy it far more often. **[!UICONTROL Popularity by item attribute]** asks which products in the UK product group are popular overall, and French behavior still counts. **[!UICONTROL Popularity by profile attribute]** asks which products are popular with UK shoppers, so only UK behavior counts. A collection never changes the ranking. It only removes products that the market must not see.

You can combine approaches. For example, use **[!UICONTROL Popularity by profile attribute]** for ranking and a collection for eligibility, so that shoppers see products that are both popular in their market and available there.

The attribute-based approaches apply only to the **[!UICONTROL Most Viewed]** and **[!UICONTROL Top Sellers]** criteria. They do not make other algorithms market-aware.

## Option 1: Use popularity by item attribute {#item-attribute}

Choose this approach when each product carries an attribute that names its market or region, and you want the most viewed or best-selling products of the visitor's market. 

This approach uses:

A catalog item attribute representing the item's market.
A visitor profile attribute representing the visitor's selected market.

1. Populate the market attribute on the catalog items.

1. Populate a visitor profile attribute with the market, using the same values as the catalog.

1. Access **[!UICONTROL Recommendations]** > **[!UICONTROL Criteria]** menu and select **[!UICONTROL Create Criteria]**.

    ![](assets/uc-reco-3.png)

1. Choose **[!UICONTROL Popularity based]** as your **[!UICONTROL Algorithm type]**.

1. From the **[!UICONTROL Algorithm]** drop-down, select **[!UICONTROL Most Viewed by Item Attribute]** or **[!UICONTROL Top Sellers by Item Attribute]**.

    ![](assets/uc-reco-4.png)

1. Select the market **[!UICONTROL Item Attribute]** and the **[!UICONTROL Profile Attribute to Match]**, then finish the remaining settings. 
  
    See [Create criteria](/help/main/c-recommendations/c-algorithms/create-new-algorithm.md).
    
1. Use the criteria in an activity and test visitors with different market values.

For example, an item whose market attribute is `UK` is evaluated against the visitor profile value `UK`. Validate the resulting recommendations rather than relying on the attribute names alone.

Keep these points in mind:

* The setting applies only to the popularity-based criteria listed above. Other algorithms stay global.

* The two attributes play different parts: the item attribute labels the product, and the profile attribute provides the value that the label must match.

* The grouping follows the market of the product, not the market of the shopper who viewed or bought it. To rank by the behavior of the shoppers in a market, use [popularity by profile attribute](#profile-attribute) instead.

* Confirm with your implementation team how products that belong to several markets are stored and matched.

* Test visitors and items that have a missing or unexpected market value, and decide what they should receive.

* The ranking covers the lookback window that you set, and the data source determines how often it refreshes. New behavior therefore takes some time to change the list.

For more about this criteria type, see [Base the recommendation on a recommendation key](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md).

## Option 2: Use separate environments {#environments}

An [environment](/help/main/administrating-target/environments.md) is a named group of hosts within your [!DNL Target] account. It is not a separate account, and it does not copy your activities or audiences. Every algorithm computes its recommendations separately for each environment, which makes this the strongest form of separation. It also adds the most upkeep, since each market needs its own host mapping, catalog updates, and validation.

This approach is a poor fit when markets share a host and differ only by URL path or by a visitor choice.

To set it up:

1. Map each market host to an environment, including development and staging hosts.

1. Access **[!UICONTROL Administration]** > **[!UICONTROL Environments]** menu and select **[!UICONTROL Add environment]**. 

    For customer-facing hosts, select **[!UICONTROL Active Activities]** as **[!UICONTROL Activity mode]**. 

    ![](assets/uc-reco-1.png)

1. Then, assign the hosts under **[!UICONTROL Administration]** > **[!UICONTROL Hosts]**. See [Hosts](/help/main/administrating-target/hosts.md).

1. Decide how items reach each environment. New items are available in all host groups unless you specify an environment ID when you create or update them, so work with your implementation team to set up market-specific ingestion.

1. Access **[!UICONTROL Recommendations]** > **[!UICONTROL Catalog Search]**, select an environment, and confirm that it contains the expected items. See [Catalog search](/help/main/c-recommendations/c-products/catalog-search.md).

    ![](assets/uc-reco-2.png)

1. Configure the criteria, collections, and activity targeting for each market. Membership in an environment does not replace activity qualification rules.

1. Request recommendations from the real host of each market and confirm that the request resolves to the intended environment.

Keep these points in mind:

* Host assignment is not item assignment. Existing items stay where they are, and no item becomes exclusive to an environment because of the hosts that you assign.

* The default host group sets only the environment that **[!UICONTROL Catalog Search]** previews. A delivery request still uses the environment of the host that sent it, so the preview does not confirm what visitors receive.

* Moving an existing host to a different host group forces a rebuild of the recommendation and product databases. Schedule that change with your implementation team before you make it.

* If your site selects the environment with an ID in the delivery API call instead of the host, validate that routing on its own.

For catalog and preview behavior, see [Configure settings for Recommendations](https://experienceleague.adobe.com/en/docs/target-dev/developer/recommendations#configure-recommendations-settings).

## Option 3: Use collections with audiences {#collections}

Choose this approach when the catalog already identifies the market of each product, and you can recognize the visitors of each market. The audience selects who receives the experience. The [collection](/help/main/c-recommendations/c-products/collections.md) selects which products are eligible.

1. Identify the catalog attribute that marks a product as available in a market, and check the rule against real catalog items.

1. Access **[!UICONTROL Recommendations]** > **[!UICONTROL Collections]** menu and click **[!UICONTROL Create collection]**.

1. Then, create a collection whose conditions select the products of the market.

1. Preview it in the right environment and confirm that products from other markets are absent.

1. In the **[!UICONTROL Recommendations]** activity, set the audience to the visitors of the market and select the collection in the activity options. See [Create a Recommendations activity](/help/main/c-recommendations/t-create-recs-activity/create-recs-activity.md).

1. Add the inclusion rules and backup settings that your availability rules require.

1. Test with a visitor who belongs to the audience and one who does not.

Keep these points in mind:

* A collection acts on the items that the criteria return. The ranking itself stays global, so a collection can hide products from other markets but cannot make the ranking reflect only local behavior.

* Filtering can leave fewer items than the design needs. Plan the backup and default content behavior for that case.

* The **[!UICONTROL Recently Viewed Items]** key also honors the collection that you select, so the same market collection applies to it. Include this key in your tests.

* A collection is refreshed whenever its criteria run, so a product that changes availability stays visible or hidden until the next run. Compare that delay with how often your market availability changes.

* Review the collection rules whenever the catalog or the market coverage changes. For products that are sold in several markets, check how the attribute stores more than one value before you depend on a rule that expects a single value.

## Option 4: Use popularity by profile attribute {#profile-attribute}

Choose this approach when you want popularity lists grouped by a visitor characteristic, such as the market in which the visitor shops. 

It relies on the **[!UICONTROL Most Viewed by Profile Attribute]** and **[!UICONTROL Top Sellers by Profile Attribute]** criteria. [!DNL Target] ranks products separately for each value of the profile attribute. At delivery time, it returns the list that matches the value stored for the visitor.

1. Create and activate a profile script that captures the market. The script name must start with `recsAttribute`, for example `recsAttributeRegion`, and [!DNL Target] stores the result as `user.recsAttributeRegion`. The value can come from a request parameter, a cookie, or any other source that the script can read. Return consistent values.

1. If the value comes from a request parameter, adapt the script example in [Profile attribute algorithms](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md#profile-attribute-algorithms).

1. Access **[!UICONTROL Recommendations]** > **[!UICONTROL Criteria]** menu and select **[!UICONTROL Create Criteria]**.

    ![](assets/uc-reco-3.png)

1. Choose **[!UICONTROL Popularity based]** as your **[!UICONTROL Algorithm type]**.

1. From the **[!UICONTROL Algorithm]** drop-down, select **[!UICONTROL Most Viewed by Profile Attribute]** or **[!UICONTROL Top Sellers by Profile Attribute]**.

    ![](assets/uc-reco-4.png)

1. Select the attribute from the list. Its label does not show the `recsAttribute` prefix.

1. Set the data source and lookback window, add a collection or inclusion rules for product eligibility, and configure the backup behavior.

1. Test each supported market value, visitors who switch markets, and visitors with no market value.

Keep these points in mind:

* A list that reflects the shoppers of a market does not prove that each product is sold there, so pair it with eligibility rules such as a collection.

* The criteria accept only attributes that a profile script provides under the `recsAttribute` naming rule. An existing profile attribute, including one from Adobe Experience Platform, is not available until you create that script.

* Before you rename or copy a production profile script, check which activities and stored profile data depend on it.

* A market with little traffic or little relevant behavior can return fewer items than the design needs. Set up the fallback behavior and test it, instead of expecting a full list from the start.

## Handle missing market values in eligibility rules

If you use dynamic inclusion rules to enforce market availability, configure the behavior for empty values explicitly. **[!UICONTROL Profile Attribute Matching]** and **[!UICONTROL Parameter Matching]** default to **[!UICONTROL Ignore this filtering rule]** when the matching value is empty.

For a required market restriction, choose an intentional alternative, such as **[!UICONTROL Do not show any results for this criteria]** or **[!UICONTROL Use a static value]** that represents an approved fallback market. Test the backup and default content behavior as well. A missing market value must not silently remove an eligibility restriction.

See [Use dynamic and static inclusion rules](/help/main/c-recommendations/c-algorithms/use-dynamic-and-static-inclusion-rules.md).

## Configure fallback behavior for sparse markets

A market can have too little eligible content or behavioral data to fill the design. Decide what visitors should see in this situation.

### Backup recommendations

The built-in backup feature uses the top-viewed products from across the site. Backup recommendations are therefore not grouped by market in the way that the primary algorithm can be. 

To keep backups appropriate for a market, apply the following practices:

* Use the market collection where supported. Backup recommendations use the collection that is selected for the activity.
* Select **[!UICONTROL Apply inclusion rules to backup recommendations]** when those rules enforce market eligibility.
* Keep the relevant global exclusions in place.
* Test which products actually appear as backups for each market. Backups must not relax a required market restriction just to fill more slots.

If the eligibility rules leave too few backup items, the design can still be underfilled or fall back to default content. Backup content does not guarantee a complete result set.

### Partial rendering and default content

The following table shows the result of each combination of the **[!UICONTROL Partial Design Rendering]** and **[!UICONTROL Show Backup Content]** options.

|[!UICONTROL Partial Design Rendering]|[!UICONTROL Show Backup Content]|Result|
|---|---|---|
|Disabled|Disabled|If the primary recommendations cannot fill the design, default content is displayed instead.|
|Enabled|Disabled|The design renders with the available recommendations and can contain blank space.|
|Enabled|Enabled|Backups fill the remaining slots where possible. If the inclusion rules leave too few backups, the design renders partially. If there are no primary recommendations and the inclusion rules leave zero backups, default content is displayed.|
|Disabled|Enabled|Backups fill the remaining slots where possible. If the inclusion rules leave too few backups to fill the design, default content is displayed instead.|

Choose a design that tolerates partial results, or provide default content for the market. See [Create criteria](/help/main/c-recommendations/c-algorithms/create-new-algorithm.md#content) and [Use a backup recommendation](/help/main/c-recommendations/c-algorithms/backup-recs.md).

## Test before you launch

Test the full experience rather than only the audience or the catalog rule. 

For each market, confirm the following:

* A visitor receives the expected experience and only eligible products.
* A visitor who changes market receives the results of the new market.
* A visitor with a missing or unrecognized market receives an intended fallback and no products from the wrong market.
* A product that belongs to several markets matches as expected.
* A market with little data or a small catalog behaves as configured for backups, partial rendering, and default content.
* Backups stay eligible for the market when the primary criteria return too few items.
* A change in product availability reaches the recommendations on the schedule that you need.
* For environments, the host group of the request and the environment selected for preview are both correct.

If a result set is empty or smaller than expected, review the market value in the request or profile, the catalog attributes, the selected environment, collection membership, inclusion rules, behavioral data, and backup settings. If none of these approaches fits your situation, contact your Adobe account team or implementation team.
