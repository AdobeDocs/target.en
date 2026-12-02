---
keywords: experience;json;aem;adobe experience manager;export to adobe target;experience fragments;fragments;XF
description: Learn how to use [!DNL Adobe Experience Manager] [!UICONTROL Experience Fragments] in [!DNL Adobe Target] activities.
title: AEM [!UICONTROL Experience Fragments]
feature: Integrations
role: User, Admin
level: Intermediate
exl-id: 400d0cde-e435-4cac-9bf0-64a6cad98995
TQID: https://experienceleague.adobe.com/-W1ELJx0ajes6BPEVIiS8q6ebmRLTTgIrxvGMUEWEaM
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
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
---
# AEM [!UICONTROL Experience Fragments] {#aem-experience-fragments}

>[!BEGINSHADEBOX]

**On this page:** Learn how to set up [!DNL Adobe Experience Manager] (AEM) **[!UICONTROL Experience Fragments]** and how to use them in [!DNL Target] activities.

>[!ENDSHADEBOX]

**[!UICONTROL Experience Fragments]** (XFs) created in [!DNL Adobe Experience Manager] (AEM) can be used in [!DNL Target] activities to aid optimization and personalization.

For the activity types and the composers that support **[!UICONTROL Experience Fragments]** and **[!UICONTROL Content Fragments]**, and to learn more about the two fragment types, see [AEM Experience Fragments and Content Fragments overview](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md#availability).

## Requirements {#requirements}

This feature requires an [!DNL Adobe Experience Manager] (AEM) customer account. The **[!UICONTROL Experience Fragments]** functionality must be provisioned within [!DNL Target], and [!DNL AEM] as a Cloud Service or [!DNL AEM] 6.5 (or later) must be used. The account representative can help ensure that the following requirements are met to use this feature:

| Product | Requirement |
|---|---|
| [!DNL Adobe Experience Manager] | [!DNL Adobe Experience Manager] as a Cloud Service or [!DNL Adobe Experience Manager] 6.5 |
| [!DNL Adobe Target] | [!DNL Adobe Target Standard] or [!DNL Adobe Target Premium] account |

Contact [Adobe Target Customer Care](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C) to enable the integration and to obtain the authentication details.

## Set up [!UICONTROL Experience Fragments] in [!DNL AEM] {#section_745C8EFE29F547A2958FDBF61A5ADF7B}

To use [!DNL AEM] **[!UICONTROL Experience Fragments]** in [!DNL Target], the following steps must be performed.

### Step 1: Integrate [!DNL AEM] with [!DNL Target]

The integration is described in the following documentation:

| Version | Documentation |
|---|---|
| [!DNL AEM] as a Cloud Service | [Integrating with Adobe Target](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/sites/integrations/integrating-adobe-target){target=_blank} |
| Adobe Developer | [Integration with Adobe Target using Adobe I/O](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/integration-target-ims-adobe-io.html){target=_blank} |
| [!DNL AEM] 6.5 | [Opting into Adobe Analytics and Adobe Target](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/opt-in.html?lang=en){target=_blank} |

### Step 2: Create the Experience Fragment

**[!UICONTROL Experience Fragments]** are created in [!DNL AEM]. For more information, see the following documentation:

| Version | Documentation |
|---|---|
| [!DNL AEM] as a Cloud Service | [[!UICONTROL Experience Fragments]](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/sites/authoring/fundamentals/experience-fragments.html?lang=en){target=_blank} |
| [!DNL AEM] 6.5 | [[!UICONTROL Experience Fragments]](https://experienceleague.adobe.com/docs/experience-manager-65/authoring/authoring/experience-fragments.html?lang=en){target=_blank} |

### Step 3: Configure [!DNL AEM] to share the [!UICONTROL Experience Fragment] with [!DNL Target]

The following steps assume that someone in the organization has created the [!DNL Adobe Target] configuration.

1. From within [!DNL AEM], select the desired **[!UICONTROL Experience Fragment]** or its containing folder, then click **[!UICONTROL Properties]**.

1. Click the **[!UICONTROL Cloud Services]** tab, then from the **[!UICONTROL Cloud Service Configuration]** drop-down list, select **[!UICONTROL Adobe Target]**.

1. Click **[!UICONTROL Save & Close]**.

### Step 4: Publish the [!UICONTROL Experience Fragment] and export it into [!DNL Target]

Step-by-step instructions depend on the [!DNL AEM] version:

| Version | Documentation |
|---|---|
| [!DNL AEM] as a Cloud Service | [Exporting [!UICONTROL Experience Fragments] to Adobe Target](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/sites/integrations/experience-fragments-target?lang=en){target=_blank} |
| [!DNL AEM] 6.5 | [Exporting an Experience Fragment to Target](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/experience-fragments-target.html?lang=en){target=_blank} |

## Use [!UICONTROL Experience Fragments] in [!DNL Target] activities {#section_17CE4BE6B2B74CCEBAE0C68DEB84ABB9}

After the preceding tasks are performed, the **[!UICONTROL Experience Fragment]** displays on the **[!UICONTROL Offers]** page in [!DNL Target].

### Import behavior {#import-behavior}

The following points describe how **[!UICONTROL Experience Fragments]** are imported into [!DNL Target]:

* [!DNL Target] currently looks for **[!UICONTROL Experience Fragments]** to import every ten minutes. The imported **[!UICONTROL Experience Fragment]** should be available in [!DNL Target] within ten minutes, but this time frame should shorten going forward.
* The **[!UICONTROL Experience Fragment]** is imported into [!DNL Target] as an HTML or JSON offer. The "primary" version of the **[!UICONTROL Experience Fragment]** remains in [!DNL AEM]. The **[!UICONTROL Experience Fragment]** cannot be edited in [!DNL Target].
* **[!UICONTROL Experience Fragments]** cannot be created using [!DNL Adobe Developer]. Create **[!UICONTROL Experience Fragments]** using AEM, as explained above.
* If the **[!UICONTROL Experience Fragment]** is updated in AEM, it must be published and exported to [!DNL Target] again so that [!DNL Target] can use the latest changes.

### View the Experience Fragments in Target {#view-fragments}

The list of offers can be filtered and searched by **[!UICONTROL HTML XFs]** and **[!UICONTROL JSON XFs]** to distinguish between the **[!UICONTROL Experience Fragment]** types that are exported to [!DNL Target].

![Filter by Experience Fragment types: HTML or JSON in the Target UI](/help/main/c-integrating-target-with-mac/aem/assets/fragment-types.png)

To see additional information about an **[!UICONTROL Experience Fragment]**, hover over it in the list, then click the **[!UICONTROL View]** icon ![Info icon](/help/main/assets/icons/InfoOutline.svg). The information includes the **[!UICONTROL Name]**, **[!UICONTROL Type]**, **[!UICONTROL Offer ID]**, **[!UICONTROL Offer path]** and the last modifications. Click **[!UICONTROL View Full Details]** to see the activities that reference this offer.

![Experience Fragment information pop-up](/help/main/c-integrating-target-with-mac/aem/assets/xf-info-popup.png)

### Consume Experience Fragments in activities {#consume-fragments}

**[!UICONTROL Experience Fragments]** can be consumed in [!DNL Target] activities using the [Visual Experience Composer](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md) (VEC) and the [Form-Based Experience Composer](/help/main/c-experiences/form-experience-composer.md).

>[!TIP]
>
>Use Artificial Intelligence, Machine Learning, and recommendations with **[!UICONTROL Experience Fragments]**:
>
>* To fully use the [!DNL Target] AI and ML functionality, select [Auto-Allocate](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) or [Auto-Target](/help/main/c-activities/auto-target/auto-target-to-optimize.md) while creating an activity.
>
>* **[!UICONTROL Experience Fragments]** are not supported in [!DNL Recommendations] activities. However, to use **[!UICONTROL Experience Fragments]** for recommendations, create an **[!UICONTROL A/B Test]** activity (including **[!UICONTROL Auto-Allocate]** and **[!UICONTROL Auto-Target]**) or an **[!UICONTROL Experience Targeting]** (XT) activity and [include recommendations as an offer](/help/main/c-recommendations/recommendations-as-an-offer.md).

#### Consume Experience Fragments using the VEC {#consume-vec}

1. In [!DNL Target], while creating or editing an experience in the [Visual Experience Composer](/help/main/c-experiences/experiences.md#experiences-overview), click the location on the page where the [!DNL AEM] content is to be inserted, then click **[!UICONTROL Replace Content]** > **[!UICONTROL Experience Fragment]** to display the **[!UICONTROL Experience Fragment]** dialog box.

   The **[!UICONTROL Experience Fragment]** dialog box displays the content created in [!DNL AEM] that is now natively available from within [!DNL Target].

   >[!NOTE]
   >
   >The **[!UICONTROL Replace Content]** option is not available for images. To use this option with an image, click the container element that contains the desired image.

   ![experience_fragment_list image](/help/main/c-integrating-target-with-mac/aem/assets/experience_fragment_list.png)

1. Select the desired **[!UICONTROL Experience Fragment]**, then click **[!UICONTROL Add]**.

1. Finish configuring the activity. The configuration depends on the activity type:

   | Activity type | Documentation |
   |---|---|
   | **[!UICONTROL A/B Test]** | [Create an A/B Test](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md) |
   | **[!UICONTROL Auto-Allocate]** | [Auto-Allocate](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md#auto-allocate-overview) |
   | **[!UICONTROL Auto-Target]** | [Auto-Target](/help/main/c-activities/auto-target/auto-target-to-optimize.md) |
   | **[!UICONTROL Automated Personalization]** (AP) | [Creating an Automated Personalization Activity](/help/main/c-activities/t-automated-personalization/create-ap-activity.md#create-ap-activity) |
   | **[!UICONTROL Experience Targeting]** (XT) | [Create an Experience Targeting Activity](/help/main/c-activities/t-experience-target/t-xt-create/xt-create.md#create-xt-activity) |
   | **Recommendations** in an **[!UICONTROL A/B Test]** or **[!UICONTROL XT]** activity | [Recommendations as an offer](/help/main/c-recommendations/recommendations-as-an-offer.md) |

>[!NOTE]
>
>**[!UICONTROL Experience Fragments]** exported as JSON in [!DNL Target] cannot be used in activities created using the VEC. Only HTML **[!UICONTROL Experience Fragments]** are supported in VEC-based activities. To use JSON **[!UICONTROL Experience Fragments]**, use them in activities created using the [Form-Based Experience Composer](/help/main/c-experiences/form-experience-composer.md).

#### Consume Experience Fragments using the Form-Based Experience Composer {#consume-fbec}

1. In [!DNL Target], while creating or editing an experience in the [Form-Based Experience Composer](/help/main/c-experiences/form-experience-composer.md#form-experience-composer), select the location on the page where the [!DNL AEM] content is to be inserted, click the **[!UICONTROL More Details]** icon ( ![More Details icon](/help/main/assets/icons/MoreSmall.svg) ), then select **[!UICONTROL Change Experience Fragment]** to display the **[!UICONTROL Change Experience Fragment]** dialog box.

   ![experience_fragment_list image](/help/main/c-integrating-target-with-mac/aem/assets/experience_fragment_list.png)

   The **[!UICONTROL Experience Fragment]** dialog box displays the content created in [!DNL AEM] that is now natively available from within [!DNL Target].

1. Select the desired **[!UICONTROL Experience Fragment]**, then click **[!UICONTROL Add]**.

1. Finish configuring the activity.

## Remove clientlibs and extraneous HTML from [!UICONTROL Experience Fragments] exported to [!DNL Target] {#remove-clientlibs}

When **[!UICONTROL Experience Fragment]** offers are used with [!DNL Target] on a page delivered by AEM, the targeted page already contains the necessary Client Libraries. Extraneous HTML elements in the offer are also not necessary.

Sometimes entire HTML pages wrap the **[!UICONTROL Experience Fragment]** and cause problems. Ensure that the **[!UICONTROL Experience Fragment]** is a small piece of HTML and not a full HTML page with HTML, HEAD, BODY, and so forth.

For more information, see [AEM 6.5: Removing clientlibs from [!UICONTROL Experience Fragments] exported to Target](https://www.linkedin.com/pulse/aem-65-removing-clientlibs-from-experience-fragments-exported-haser/){target=_blank}.

## Training video: Using AEM [!UICONTROL Experience Fragments] with [!DNL Adobe Target] {#training-video}

The following video shows how to set up and use **[!UICONTROL Experience Fragments]**:

>[!VIDEO](https://video.tv.adobe.com/v/22383)

>[!NOTE]
>
>The [!DNL AEM] deeplink feature discussed at 4:54 has been removed.

For more detailed information, see [Using [!UICONTROL Experience Fragments] with Adobe Target](https://experienceleague.adobe.com/docs/experience-manager-learn/sites/personalization/experience-fragment-target-offer-feature-video-use.html).

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-aem-experience-fragments-aem.md}}
