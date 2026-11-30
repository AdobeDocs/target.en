---
keywords: content;assets;manage content;offers;manage assets;enter selection mode;selection mode
description: Learn how to manage code and image offers by using the Offers library in Adobe Target.
title: How Do I Manage Code and Image Offers?
feature: Experiences and Offers
role: User
level: Beginner
exl-id: d8c24656-64d6-4a4b-a5f2-bcde57180007
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
---
# Offers

Use the [!UICONTROL Offers] library in [!DNL Adobe Target] to manage your code offer and image offer content.

1. Click **[!UICONTROL Offers]** to open the library.

   The library contains the offers that have been set up via [!DNL Target Standard/Premium], [!DNL Target Classic], [!DNL Adobe Experience Manager] (AEM), [!DNL Adobe Mobile Services] (AMS), and APIs. Offers created in [!DNL Target Classic] or other solutions are editable in [!DNL Target Standard/Premium].

   The [!UICONTROL Offers] page has two tabs along the right side: [!UICONTROL Code Offers] and [!UICONTROL Image Offers] that let you view offers by type.

   ![Offers page showing the Code Offers and Image Offers tabs](/help/main/c-experiences/c-manage-content/assets/offers-page.png)

1. (Optional) Click the **[!UICONTROL Type]** drop-down list to filter offers by type (HTML Offer, [Experience Fragments](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md), [Redirect Offer](/help/main/c-experiences/c-manage-content/offer-redirect.md), [Remote Offer](/help/main/c-experiences/c-manage-content/about-remote-offers.md), [JSON Offers](/help/main/c-experiences/c-manage-content/create-json-offer.md), and [Folders](/help/main/c-experiences/c-manage-content/create-content-folder.md)).

   ![offers_filter image](assets/offers_filter.png)

1. (Optional) Click the **[!UICONTROL Source]** drop-down list to filter offers by source (Adobe Target, Adobe Target Classic, and Adobe Experience Manager).

1. (Optional) Perform additional tasks by hovering over the desired offer or folder on the [!UICONTROL Code Offers] tab, then by clicking the desired icon.

   ![Code Offers options](assets/offer-picker-large.png)

   Options include:

   * View (For more information, see [Viewing offer definitions](#section_6B059DD121434E6292CAB393507D010E) below.)
   * Edit
   * Copy
   * Move (For example, to move one or more items into a folder, click the **[!UICONTROL Move]** icon for the desired item, click the desired folder, then click **[!UICONTROL Drop]**.)
   * Delete

   Depending on your permissions, you might not see icons for all options. For example, a user with [!UICONTROL Observer] permissions does not have the rights to use the [!UICONTROL Copy] option.

   For detailed information about the tasks you can perform on offers and folders, see [Work with content in the Asset library](/help/main/c-experiences/c-manage-content/assets-working.md).

1. (Optional) Perform additional tasks by hovering over the desired image offer or folder on the [!UICONTROL Image Offers] tab, then by clicking the desired icon.

   ![Image Offers options](/help/main/c-experiences/c-manage-content/assets/image-offers-icons.png)

   Options include:

   * Select
   * Download
   * View Properties
   * Edit
   * Annotate
   * Copy

   For detailed information about the tasks you can perform on offers and folders, see [Work with content in the Asset library](/help/main/c-experiences/c-manage-content/assets-working.md).

   >[!NOTE]
   >
   >Image offers are not part of the [Enterprise User Permissions](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) model.


## Viewing offer definitions {#section_6B059DD121434E6292CAB393507D010E}

You can view offer definition details on a pop-up card in the [!UICONTROL Offers] library without opening the offer.

For example, the following offer definition card for an HTML offer is accessed by clicking the information icon:

![offer-card-html image](assets/offer-card-html-new.png)

The following information is available:

* Name 
* Offer ID 
* Type  
* Last Modified

Click the [!UICONTROL View Full Details] link to view the offer content and the activities that reference a code offer. This way you can avoid impact to other activities while editing offers. Information includes [!UICONTROL Live Activities] and [!UICONTROL Inactive Activities]. 

The available information on each card varies depending on the offer type: HTML Offer, [Experience Fragments](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md), [Redirect Offer](/help/main/c-experiences/c-manage-content/offer-redirect.md), [Remote Offer](/help/main/c-experiences/c-manage-content/about-remote-offers.md), or [JSON Offers](/help/main/c-experiences/c-manage-content/create-json-offer.md).

The offer-details functionality does not apply to image offers.

<!--

## Training video: The Content Repository ![Overview badge](/help/main/assets/overview.png)

This video includes information about managing offers.

* Connection between the [Experience Cloud Asset Library](https://experienceleague.adobe.com/docs/core-services/interface/assets/creative-cloud.html) and the Target Content Library 
* Custom HTML Offers 
* Custom HTML Offer in the [!UICONTROL Visual Experience Composer]

>[!VIDEO](https://video.tv.adobe.com/v/17387)

-->
