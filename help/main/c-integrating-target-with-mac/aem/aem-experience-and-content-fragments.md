---
keywords: aem;experience manager;adobe experience manager;integrate;integration;experience fragments;content fragments
description: Learn how to use [!DNL Adobe Experience Manager] experience and content fragments in [!DNL Adobe Target] activities.
title: Get started with AEM [!UICONTROL Experience Fragments] and [!UICONTROL Content Fragments]
feature: Integrations
role: User
level: Beginner, Intermediate
exl-id: 6f1a02da-8f59-4a8b-8e97-c20444ef53c8
TQID: https://experienceleague.adobe.com/OlgveSjoE0rh1orFsbEZVCSbjd3TKEk8fdBbbXtLxhA
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e6ff21d3-dec6-4298-8590-7c749fffaf78
    internal-label: Content and assets
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
---
# Get started with AEM [!UICONTROL Experience Fragments] and [!UICONTROL Content Fragments] {#aem-fragments}

>[!BEGINSHADEBOX]

**On this page:** Learn how [!DNL Adobe Experience Manager] (AEM) **[!UICONTROL Experience Fragments]** and **[!UICONTROL Content Fragments]** are used in [!DNL Target] activities, and where each fragment type is available.

>[!ENDSHADEBOX]

**[!UICONTROL Experience Fragments]** (XFs) and **[!UICONTROL Content Fragments]** (CFs) created in [!DNL Adobe Experience Manager] (AEM) can be used in [!DNL Target] activities to aid optimization and personalization.

## Overview {#overview}

Using **[!UICONTROL Experience Fragments]** and **[!UICONTROL Content Fragments]** created in [!DNL AEM] in [!DNL Target] activities combines the ease of use and power of [!DNL AEM] with the Artificial Intelligence (AI) and Machine Learning (ML) capabilities of [!DNL Target], to test and personalize experiences at scale.

[!DNL AEM] brings together all content and assets in a central location, which fuels the personalization strategy. [!DNL AEM] makes it possible to create content for desktops, tablets, and mobile devices in one location without writing code. There is no need to create pages for every device, because [!DNL AEM] automatically adjusts each experience for each device using the content.

[!DNL Target] delivers personalized experiences at scale based on a combination of rules-based and AI-driven machine learning approaches that incorporate behavioral, contextual, and offline variables.

**[!UICONTROL Experience Fragments]** and **[!UICONTROL Content Fragments]** link the content and experience creators and managers to the optimization and personalization professionals who drive business outcomes using [!DNL Target].

## Availability and requirements {#availability}

These features require an [!DNL Adobe Experience Manager] (AEM) customer account. The requirements and the composers differ for each fragment type.

| Fragment type | Requirements | Composers that can consume the fragment |
|---|---|---|
| **[!UICONTROL Experience Fragments]** | [Experience Fragment requirements](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md#requirements) | The [Visual Experience Composer](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC) and the [Form-Based Experience Composer](/help/main/c-experiences/form-experience-composer.md) |
| **[!UICONTROL Content Fragments]** | [Content Fragment requirements](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md#requirements) | The [Form-Based Experience Composer](/help/main/c-experiences/form-experience-composer.md) only |

The availability of **[!UICONTROL Experience Fragments]** and **[!UICONTROL Content Fragments]** depends on the activity type.

| Activity type | Available |
|---|---|
| [**[!UICONTROL A/B Test]**](/help/main/c-activities/t-test-ab/test-ab.md) | Yes |
| [**[!UICONTROL Auto-Allocate]**](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) | Yes |
| [**[!UICONTROL Auto-Target]**](/help/main/c-activities/auto-target/auto-target-to-optimize.md) | Yes |
| [**[!UICONTROL Automated Personalization]** (AP)](/help/main/c-activities/t-automated-personalization/automated-personalization.md) | Yes |
| [**[!UICONTROL Experience Targeting]** (XT)](/help/main/c-activities/t-experience-target/experience-target.md) | Yes |
| [**[!UICONTROL Multivariate Test]** (MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md) | No |
| [**[!UICONTROL Recommendations]**](/help/main/c-recommendations/recommendations.md) | No |

## Difference between Experience Fragments and Content Fragments {#difference}

[!DNL Adobe Experience Manager] **[!UICONTROL Experience Fragments]** and **[!UICONTROL Content Fragments]** might seem similar on the surface, but each fragment type plays key roles in different use cases.

For more information about how **[!UICONTROL Experience Fragments]** and **[!UICONTROL Content Fragments]** are similar and different, and when and how to use each, see [Understand [!UICONTROL Content Fragments] and [!UICONTROL Experience Fragments]](https://experienceleague.adobe.com/docs/experience-manager-learn/sites/content-fragments/understand-content-fragments-and-experience-fragments.html){target=_blank}.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-aem-experience-and-content-fragments.md}}
