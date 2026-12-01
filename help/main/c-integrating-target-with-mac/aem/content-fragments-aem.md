---
keywords: experience;json;aem;adobe experience manager;export to adobe target;content fragments;fragments;CF;cf;headless;personalization;experimentation
description: Learn how to use [!DNL Adobe Experience Manager] [!UICONTROL Content Fragments] in [!DNL Adobe Target] activities.
title: How Do I Use [!DNL Adobe Experience Manager] (AEM) [!UICONTROL Content Fragments]?
feature: Integrations
role: User, Admin
level: Intermediate
exl-id: 2057d9fe-c0f9-41d5-82e1-529db9ef7ca5
TQID: https://experienceleague.adobe.com/tb500kFSZoR3czs10Gs3EIOWEX2ybnd7tSWwDmWSMWQ
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
---
# AEM [!UICONTROL Content Fragments]

Use [!UICONTROL Content Fragments] (CFs) created in [!DNL Adobe Experience Manager] (AEM) in [!DNL Target] activities to aid headless personalization and experimentation.

## Considerations

Consider the following as you work with AEM [!UICONTROL Content Fragments] in [!DNL Target]:

* This feature requires that you are an [!DNL Adobe Experience Manager as a Cloud Service] customer. For more information, see [Requirements](#requirements) below.
* [!UICONTROL Experience Fragments] and [!UICONTROL Content Fragments] are available for the following activity types: 

  * [[!UICONTROL A/B Test]](/help/main/c-activities/t-test-ab/test-ab.md)
  * [[!UICONTROL Auto-Allocate]](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
  * [[!UICONTROL Auto-Target]](/help/main/c-activities/auto-target/auto-target-to-optimize.md)
  * [[!UICONTROL Automated Personalization] (AP)](/help/main/c-activities/t-automated-personalization/automated-personalization.md)
  * [[!UICONTROL Experience Targeting] (XT)](/help/main/c-activities/t-experience-target/experience-target.md)
  
* [!UICONTROL Experience Fragments] and [!UICONTROL Content Fragments] are not available for the following activity types:
  
  * [[!UICONTROL Multivariate Test] (MVT)](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md)
  * [[!UICONTROL Recommendations]](/help/main/c-recommendations/recommendations.md)

* You can consume [!UICONTROL Content Fragments] in [!DNL Target] activities using the [Form-Based Experience Composer](/help/main/c-experiences/form-experience-composer.md) only. You *cannot* consume [!UICONTROL Content Fragments] in [!DNL Target] activities using the [!UICONTROL Visual Experience Composer] (VEC).

To learn more about AEM [!UICONTROL Content Fragments] and [!UICONTROL Experience Fragments], see [AEM [!UICONTROL Experience Fragments] and [!UICONTROL Content Fragments] overview](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md).

## Requirements {#requirements}

You must be using [[!DNL AEM] as a Cloud Service](https://experienceleague.adobe.com/docs/experience-manager-cloud-service.html){target=_blank}. Your account representative can help ensure that you meet the requirements to use this feature:

Contact [Adobe Target Customer Care](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C) to enable the integration and to provide you with authentication details.

## Configuring and working with [!UICONTROL Content Fragments] in [!DNL AEM] {#section_745C8EFE29F547A2958FDBF61A5ADF7B}

To export [!UICONTROL Content Fragments] to use in [!DNL Target] activities, you must perform some preliminary steps in AEM. For more information, see [Exporting Content Fragments to Adobe Target](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/integrations/content-fragments-target.html){target=_blank} in the *Experience Manager as a Cloud Service documentation*. 

For information about designing, creating, curating, and publishing [!UICONTROL Content Fragments], see [[!UICONTROL Content Fragments]](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/authoring/fundamentals/content-fragments.html?lang=en){target=_blank} and [Working with Content Fragments](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/administering/content-fragments/content-fragments.html){target=_blank} in the [Experience Manager as a Cloud Service documentation](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/home.html){target=_blank}.

## Using [!UICONTROL Content Fragments] in [!DNL Target] activities {#section_17CE4BE6B2B74CCEBAE0C68DEB84ABB9}

After performing the preceding tasks, the [!UICONTROL Content Fragment] displays on the [!UICONTROL Offers] page in [!DNL Target].

[!DNL Target] currently looks for [!UICONTROL Content Fragments] to import every ten minutes. The imported [!UICONTROL Content Fragment] should be available in [!DNL Target] within ten minutes, but this time frame should shorten going forward.

The [!UICONTROL Content Fragment] is imported into [!DNL Target] as a JSON offer. The [!UICONTROL Content Fragment] "primary" version remains in [!DNL AEM]. You cannot edit the [!UICONTROL Content Fragment] in [!DNL Target].

You can filter and search by [!UICONTROL HTML XFs], [!UICONTROL JSON XFs], and [!UICONTROL Content Fragments] to help you distinguish between different offers types that are exported to [!DNL Target].

![Filter by Content Fragment types: HTML or JSON in the Target UI](/help/main/c-integrating-target-with-mac/aem/assets/fragment-types.png)

You can hover over an [!UICONTROL Experience Fragment] in the list, then click the [!UICONTROL View] icon ![Info icon](/help/main/assets/icons/InfoOutline.svg) to see additional information about the [!UICONTROL Content Fragment], including its [!UICONTROL Name], [!UICONTROL Type], [!UICONTROL Offer ID], [!UICONTROL Offer path], and last modifications information. Click [!UICONTROL [!UICONTROL View Full Details]] to see the activities that reference this offer.

You can consume [!UICONTROL Content Fragments] in [!DNL Target] activities using the [Form-Based Experience Composer](/help/main/c-experiences/form-experience-composer.md) only. You *cannot* consume [!UICONTROL Content Fragments] in [!DNL Target] activities using the [Visual Experience Composer](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC). [!UICONTROL Content Fragments] are exported as JSON in [!DNL Target] and cannot be used in activities created using the VEC.

>[!TIP]
>
>Use Artificial Intelligence, Machine Learning, and recommendations with [!UICONTROL Content Fragments]:
>
>* To fully use the [!DNL Target] AI and ML functionality, you can select [Auto-Allocate](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) or [Auto-Target](/help/main/c-activities/auto-target/auto-target-to-optimize.md) while creating an [!UICONTROL A/B Test] activity.
>
>* [!UICONTROL Content Fragments] are not supported in [!DNL Recommendations] activities. However, to use [!UICONTROL Content Fragments] for recommendations you can create an [!UICONTROL A/B Test] activity (including [!UICONTROL Auto-Allocate] and [!UICONTROL Auto-Target]) or an [!UICONTROL Experience Targeting] (XT) activity and [include recommendations as an offer](/help/main/c-recommendations/recommendations-as-an-offer.md). 

**To consume [!UICONTROL Content Fragments] using the [!UICONTROL Form-based Experience Composer]:**

1. In [!DNL Target], while creating or editing an experience in the [Form-Based Experience Composer](/help/main/c-experiences/form-experience-composer.md#form-experience-composer), select the location on the page where you want to insert [!DNL AEM] content, then select **[!UICONTROL Change Content Fragment]** to display the [!UICONTROL Choose a Content Fragment] list.

   ![content_fragment_list image](/help/main/c-integrating-target-with-mac/aem/assets/choose-content-fragment.png)

   The [!UICONTROL Content Fragment] list displays the content created in [!DNL AEM] that is now natively available from within [!DNL Target]. 

1. Select the desired [!UICONTROL Content Fragment], then click **[!UICONTROL Save]**. 
1. Finish configuring the activity.

## Additional information

* [!DNL Target] currently looks for [!UICONTROL Content Fragments] to import every ten minutes. The imported [!UICONTROL Content Fragment] should be available in [!DNL Target] within ten minutes, but this time frame should shorten going forward.
* The [!UICONTROL Content Fragment] is imported into [!DNL Target] as a JSON offer. The [!UICONTROL Content Fragment] "primary" version remains in [!DNL AEM]. You cannot edit the [!UICONTROL Content Fragment] in [!DNL Target].
* You cannot create [!UICONTROL Content Fragments] using [!DNL Adobe I/O]. Create [!UICONTROL Content Fragments] using AEM, as explained above.
* If you update your [!UICONTROL Content Fragment] in AEM, the [!UICONTROL Content Fragment] must be published and exported to [!DNL Target] again so [!DNL Target] can use the latest changes.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-content-fragments-aem.md}}
