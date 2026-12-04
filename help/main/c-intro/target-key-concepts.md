---
keywords: Overview and Reference;activity types;introduction
description: Learn the basics of Adobe Target. This article introduces you to Target, its activity types, and other features.
title: Target key concepts
feature: Overview
role: User
level: Beginner
exl-id: c9555d79-d505-41ff-ba4b-ab94793f9efa
TQID: 'https://experienceleague.adobe.com/l4bZ9esCTiZNakTrNp89n5mAeFci5dp0HCLZYV-GleA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: b077c1f1-7e5f-4dbf-a193-70e9fe784bb2
    internal-label: Analytics data
  - id: b6f5758b-84f7-4943-8b05-1297a046943c
    internal-label: Experience target
  - id: c2923fce-066f-4e68-bc28-ac56b57ccb5c
    internal-label: Custom segments
  - id: ca2e0bf6-f9f8-4b6b-a630-a3c4b1455817
    internal-label: Reusable audiences
  - id: db15a02f-03cd-46fe-a53e-02064cdeadfa
    internal-label: Auto target
  - id: e73b329c-f712-4a22-abe7-bfbf3be6d0f9
    internal-label: Multivariate test
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
  - id: f2d0aafb-18af-41a0-a32e-2788eafacc2b
    internal-label: Auto-allocate
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
---

# Target key concepts {#target-key-concepts}

>[!BEGINSHADEBOX]

**On this page:** Learn the key concepts of [!DNL Adobe Target]: activities, locations, experiences, offers, and audiences.

>[!ENDSHADEBOX]

These concepts are the building blocks of every test and personalization in [!DNL Adobe Target]. Understanding what each one describes makes it easier to plan activities and to see how they work together.

## Activities and tests {#activities-and-tests}

An activity determines the experiences a site visitor might encounter.

For example, an activity can test two landing pages: one that highlights women's summer shoes and one that highlights more general summer apparel. The activity determines the conditions that control when each page appears, and the metrics that determine which page is more successful. The activity starts and ends when specific conditions are met, such as specific dates, or approval of the activity and its later deactivation.

Plan carefully when designing an activity. Determine when the activity starts and how long it lasts, then list the offers and assign a target audience to each one.

### Activity types {#activity-types}

[!DNL Target] includes several activity types. The following table gives an overview of each type, with links to learn more. To help choose the best activity type, the [!DNL Target] team also created the [Adobe Target Activities Guide](/help/main/c-activities/target-activities-guide.md).

|Activity type|Description|
|---|---|
|[A/B Test](/help/main/c-activities/t-test-ab/test-ab.md)|Compares two or more versions of website content to see which version best improves conversions during a pre-specified test period.|
|[Auto-Allocate](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md)|Identifies a winner among two or more experiences and automatically reallocates more traffic to the winner to increase conversions, while the test continues to run and learn.|
|[Auto-Target](/help/main/c-activities/auto-target/auto-target-to-optimize.md)<br>![Target Premium](/help/main/assets/premium.png)|Uses advanced machine learning to identify multiple high-performing, marketer-defined experiences. Auto-Target activities serve the most tailored experience to each visitor, based on the individual customer profile and the behavior of previous visitors with similar profiles, in order to personalize content and drive conversions.|
|[Using Analytics Data](/help/main/c-activities/t-test-ab/t-test-create-ab/create-a4t.md) (A4T)|Configures an activity to use [!DNL Adobe Analytics] as the reporting source. This activity type requires that the [!DNL Adobe Experience Cloud] account is linked with both [!DNL Analytics] and [!DNL Target].|
|[Multivariate Test](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md)|Multivariate Testing (MVT) compares combinations of offers in elements on a page to determine which combination performs best for a specific audience, and identifies which element most affects the success of the activity.|
|[Experience Targeting](/help/main/c-activities/t-experience-target/experience-target.md)|Experience Targeting (XT) delivers content to a specific audience, based on a set of marketer-defined rules and criteria.|
|[Automated Personalization](/help/main/c-activities/t-automated-personalization/automated-personalization.md)<br>![Target Premium](/help/main/assets/premium.png)|Automated Personalization (AP) combines offers or messages and uses advanced machine learning to match different variations to each visitor, based on the individual customer profile, in order to personalize content and drive conversions.|
|[Recommendations](/help/main/c-recommendations/recommendations.md)<br>![Target Premium](/help/main/assets/premium.png)|Determines how a product is suggested to a website visitor, depending on the activities of that visitor on the site.<br>For example, to encourage people who purchase a backpack to consider buying hiking shoes and trekking poles, a recommendation can show items that are often purchased together, using the "People who bought this also bought that" algorithm. To encourage visitors to spend more time on a media site, a recommendation can suggest videos similar to the one being watched, using the "People who viewed this viewed that" algorithm.|

>[!NOTE]
>
>Recommendations can now be included inside A/B Test (including Auto-Allocate and Auto-Target) and Experience Targeting activities. See [Recommendations as an offer](/help/main/c-recommendations/recommendations-as-an-offer.md). This functionality requires a [Target Premium license](/help/main/c-intro/intro.md#premium).

## Locations {#locations}

Primarily, a location is a page on a website. A location can also be a place in a mobile app, an email, or any other place where an optimization runs.

Locations are essential to activities and experiences. Each location can do one, both, or neither of the following:

* Display and swap content for visitors.
* Log visitor behavior.

In [!DNL Target Standard], a location can be any element on a page, as long as each page to track contains a single line of code in the `<head>` section that enables [!DNL Target]. This line of code calls the JavaScript libraries needed to collect information and deliver targeted experiences to visitors.

Combining locations with audiences provides an almost endless number of options for targeting information. For example, a visitor who has never been to the site before can see a discount coupon for new customers, while the page can display offers that are more optimized for returning customers to visitors who have been to the site before.

Locations can also track the progress of a visitor through a website, and whether the visitor completes a specific success metric, such as adding an item to the shopping cart or completing a purchase.

## Experiences and page designs {#experiences}

An experience, sometimes called a recipe, defines the content that displays on a page and other page elements, such as links.

An experience determines which offer displays in a certain location when specific targeting conditions are met. For example, an experience can display an offer for two-day shipping at the top of the page to a return visitor, and a 10% discount in the same location to a first-time visitor.

An experience consists of the offers, image assets, or other HTML elements (such as links) that appear on the page to drive the visitor toward the desired result. [!DNL Target] combines locations, offers, and experiences to determine which content displays on a site during a specific test.

An experience can also be a different page design. For example, one experience can have one set of links across the top of the page while another experience has different links, or the same links in a different order. A test can also determine whether one image provides more lift than another, or whether an ad is more likely to be clicked near the top of a page or in a different location.

[!DNL Target] optimizes experiences for each visitor across digital touch points and tests different experiences to determine which is most successful. Careful targeting of experiences ensures that site visitors see the most relevant offers in the right locations on the page, which improves the chances of a successful visit.

## Offers {#offers}

An offer is the content displayed on webpages during campaigns or activities. When webpages are tested, the success of each experience is measured with different offers in the locations.

An offer can contain different types of content, including:

* Image
* Text
* HTML
* Link
* Button

For example, a webpage can display either of two offers, depending on whether the visitor has been to the site before.

## Audiences {#audiences}

Audiences define the target for an activity and are used anywhere targeting is available. They optimize targeted content for activity entrants who meet specific criteria.

[!DNL Target] audiences are a defined set of visitor criteria. Offers can be targeted to specific audiences (or segments), and only visitors who belong to that audience see the experience targeted to them. For example, an activity can target an audience made up of visitors who use a particular browser or operating system, visitors from one geographical region, or people who access the page from a certain search engine.

Audiences can be saved for reuse in multiple activities, or they can be created for a specific activity.

|Audience type|Description|
|---|---|
|Reusable audiences|Can be selected for any activity. Changing one of these audiences changes it for all activities that use it.|
|Custom segments|Also known as campaign-specific segments. Specific to a campaign in Target Classic. Created as a part of the campaign and cannot be reused in other campaigns.|
|Shared audiences|Can be shared across [!DNL Adobe Experience Cloud] solutions. See [Audiences](https://experienceleague.adobe.com/docs/core-services/interface/audiences/audience-library.html) for examples.|

For information about how the visitor profile tracks information about visitors to a site, see [Visitor profiles](/help/main/c-target/c-visitor-profile/visitor-profile.md).

## Training videos {#training-videos}

The following videos contain more information about the concepts discussed on this page.

+++ Activity types (9:03)

This video explains the activity types available in [!DNL Target Standard/Premium].

* Describe the types of activities included in [!DNL Adobe Target]
* Select the appropriate activity type to achieve your goals
* Describe the three-step guided workflow that applies to all activity types

>[!VIDEO](https://video.tv.adobe.com/v/17386)

+++

+++ Using audiences in Adobe Target (6:21)

This video explains how to use audiences in [!DNL Target Standard/Premium].

* Explain the term "Audience"
* Explain the two ways audiences are used for optimization
* Find audiences in the Audiences list
* Target an activity to an audience
* Use audiences for passive reporting in an activity

>[!VIDEO](https://video.tv.adobe.com/v/17398)

+++

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-key-concepts.md}}
