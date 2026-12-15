---
keywords: experience;json;aem;adobe experience manager;export to adobe target;content fragments;fragments;CF;cf;headless;personalization;experimentation
description: Learn how to use [!DNL Adobe Experience Manager] [!UICONTROL Content Fragments] in [!DNL Adobe Target] activities.
title: AEM [!UICONTROL Content Fragments]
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
# AEM [!UICONTROL Content Fragments] {#aem-content-fragments}

>[!BEGINSHADEBOX]

**On this page:** Learn how to set up [!DNL Adobe Experience Manager] (AEM) **[!UICONTROL Content Fragments]** and how to use them in [!DNL Target] activities.

>[!ENDSHADEBOX]

**[!UICONTROL Content Fragments]** (CFs) created in [!DNL Adobe Experience Manager] (AEM) can be used in [!DNL Target] activities to aid headless personalization and experimentation.

For the activity types and the composers that support **[!UICONTROL Experience Fragments]** and **[!UICONTROL Content Fragments]**, and to learn more about the two fragment types, see [AEM Experience Fragments and Content Fragments overview](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md#availability).

## Requirements {#requirements}

This feature requires an [!DNL Adobe Experience Manager as a Cloud Service] customer account, so [[!DNL AEM] as a Cloud Service](https://experienceleague.adobe.com/docs/experience-manager-cloud-service.html){target=_blank} must be used. The account representative can help ensure that the requirements to use this feature are met.

Contact [Adobe Target Customer Care](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C) to enable the integration and to obtain the authentication details.

## Set up [!UICONTROL Content Fragments] in [!DNL AEM] {#section_745C8EFE29F547A2958FDBF61A5ADF7B}

To export **[!UICONTROL Content Fragments]** to use in [!DNL Target] activities, some preliminary steps must be performed in [!DNL AEM]. The following documentation describes them:

| Task | Documentation |
|---|---|
| Exporting **[!UICONTROL Content Fragments]** to [!DNL Target] | [Exporting Content Fragments to Adobe Target](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/integrations/content-fragments-target.html){target=_blank} |
| Designing, creating, curating, and publishing **[!UICONTROL Content Fragments]** | [[!UICONTROL Content Fragments]](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/authoring/fundamentals/content-fragments.html?lang=en){target=_blank} and [Working with Content Fragments](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/administering/content-fragments/content-fragments.html){target=_blank} |

## Use [!UICONTROL Content Fragments] in [!DNL Target] activities {#section_17CE4BE6B2B74CCEBAE0C68DEB84ABB9}

After the preceding tasks are performed, the **[!UICONTROL Content Fragment]** displays on the **[!UICONTROL Offers]** page in [!DNL Target].

### Import behavior {#import-behavior}

The following points describe how **[!UICONTROL Content Fragments]** are imported into [!DNL Target]:

* [!DNL Target] currently looks for **[!UICONTROL Content Fragments]** to import every ten minutes. The imported **[!UICONTROL Content Fragment]** should be available in [!DNL Target] within ten minutes, but this time frame should shorten going forward.
* The **[!UICONTROL Content Fragment]** is imported into [!DNL Target] as a JSON offer. The "primary" version of the **[!UICONTROL Content Fragment]** remains in [!DNL AEM]. The **[!UICONTROL Content Fragment]** cannot be edited in [!DNL Target].
* **[!UICONTROL Content Fragments]** cannot be created using [!DNL Adobe I/O]. Create **[!UICONTROL Content Fragments]** using AEM, as explained above.
* If the **[!UICONTROL Content Fragment]** is updated in AEM, it must be published and exported to [!DNL Target] again so that [!DNL Target] can use the latest changes.

### View the Content Fragments in Target {#view-fragments}

The list of offers can be filtered and searched by **[!UICONTROL HTML XFs]**, **[!UICONTROL JSON XFs]** and **[!UICONTROL Content Fragments]** to distinguish between the different offer types that are exported to [!DNL Target].

![Filter by Content Fragment types: HTML or JSON in the Target UI](/help/main/c-integrating-target-with-mac/aem/assets/fragment-types.png)

To see additional information about a **[!UICONTROL Content Fragment]**, hover over it in the list, then click the **[!UICONTROL View]** icon ![Info icon](/help/main/assets/icons/InfoOutline.svg). The information includes the **[!UICONTROL Name]**, **[!UICONTROL Type]**, **[!UICONTROL Offer ID]**, **[!UICONTROL Offer path]** and the last modifications. Click **[!UICONTROL View Full Details]** to see the activities that reference this offer.

### Consume Content Fragments in activities {#consume-fragments}

**[!UICONTROL Content Fragments]** can be consumed in [!DNL Target] activities using the [Form-Based Experience Composer](/help/main/c-experiences/form-experience-composer.md) only. They *cannot* be consumed in [!DNL Target] activities using the **[!UICONTROL Visual Experience Composer]** (VEC), because **[!UICONTROL Content Fragments]** are exported as JSON in [!DNL Target] and cannot be used in activities created using the [VEC](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md).

>[!TIP]
>
>Use Artificial Intelligence, Machine Learning, and recommendations with **[!UICONTROL Content Fragments]**:
>
>* To fully use the [!DNL Target] AI and ML functionality, select [Auto-Allocate](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) or [Auto-Target](/help/main/c-activities/auto-target/auto-target-to-optimize.md) while creating an **[!UICONTROL A/B Test]** activity.
>
>* **[!UICONTROL Content Fragments]** are not supported in [!DNL Recommendations] activities. However, to use **[!UICONTROL Content Fragments]** for recommendations, create an **[!UICONTROL A/B Test]** activity (including **[!UICONTROL Auto-Allocate]** and **[!UICONTROL Auto-Target]**) or an **[!UICONTROL Experience Targeting]** (XT) activity and [include recommendations as an offer](/help/main/c-recommendations/recommendations-as-an-offer.md).

The following steps insert a **[!UICONTROL Content Fragment]** into an experience in the **[!UICONTROL Form-Based Experience Composer]**.

1. In [!DNL Target], while creating or editing an experience in the [Form-Based Experience Composer](/help/main/c-experiences/form-experience-composer.md#form-experience-composer), select the location on the page where the [!DNL AEM] content is to be inserted, then select **[!UICONTROL Change Content Fragment]** to display the **[!UICONTROL Change a Content Fragment]** list.

   The **[!UICONTROL Content Fragment]** list displays the content created in [!DNL AEM] that is now natively available from within [!DNL Target].

1. Select the desired **[!UICONTROL Content Fragment]**, then click **[!UICONTROL Save]**.

1. Finish configuring the activity.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-content-fragments-aem.md}}
