---
keywords: content;assets;manage content;offers;manage assets;enter selection mode;selection mode
description: Learn how to manage code and image offers in the [!UICONTROL Offers] library of [!DNL Adobe Target].
title: Get started with offers
feature: Experiences and Offers
role: User
level: Beginner
exl-id: d8c24656-64d6-4a4b-a5f2-bcde57180007
TQID: 'https://experienceleague.adobe.com/A8ZLHW-FrWHGPJR7P-mhl2pO6SPoDc--LWpFEjtQzBY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
---
# Get started with offers {#manage-offers}

>[!BEGINSHADEBOX]

**On this page:** Learn how to manage code and image offers in the **[!UICONTROL Offers]** library of [!DNL Adobe Target]: browse, filter and search offers, and perform quick actions on them.

>[!ENDSHADEBOX]

To display the **[!UICONTROL Offers]** library, click the **[!UICONTROL Offers]** tab at the top of the [!DNL Target] UI.

![Offers page](assets/offers-page-new.png)

The **[!UICONTROL Offers]** library contains the offers set up through [!DNL Target Standard/Premium], [!DNL Target Classic], [!DNL Adobe Experience Manager] (AEM), [!DNL Adobe Mobile Services] (AMS) and APIs. Offers created in [!DNL Target Classic] or other solutions are editable in [!DNL Target Standard/Premium]. Offers created through the [!DNL Adobe Target] API or the [!DNL Adobe Target] MCP server can also be edited in the [!DNL Target] UI.

The library gives an overview of all code and image offers, with the following elements, which are numbered in the screenshot:

1. **Left-navigation rail**: Switches between the display of **[!UICONTROL Code Offers]** and **[!UICONTROL Image Offers]**.
1. **[!UICONTROL Show Folders] / [!UICONTROL Hide Folders]** icon ( ![Show Filters/Hide Filters icon](/help/main/assets/icons/RailLeft.svg) ): Toggles the display of the offers folder structure. For more information, see [Create offer folders](/help/main/c-experiences/c-manage-content/create-content-folder.md).
1. **[!UICONTROL Show filters]** icon ( ![Show Filters icon](/help/main/assets/icons/Filter.svg) ): Filters offers by **[!UICONTROL Type]**, **[!UICONTROL Source]** and **[!UICONTROL AEM Type]**. For more information, see [Filter the Offers library](#filters).
1. **Search fields**: The **[!UICONTROL Search in]** fields find an offer quickly or reduce the number of offers displayed in the library. The search covers **[!UICONTROL Offer Name]**, **[!UICONTROL AEM Paths]** and **[!UICONTROL AEM Tags]**. Search options are session-persistent.
1. **[!UICONTROL Create Folder]**: Creates folders to hold code offers, image offers and other folders, which builds a sub-folder structure. For more information, see [Create offer folders](/help/main/c-experiences/c-manage-content/create-content-folder.md).
1. **[!UICONTROL Create Offer]**: Creates an offer. For more information about each offer type, see:

    * HTML Offer
    * [JSON Offer](/help/main/c-experiences/c-manage-content/create-json-offer.md)
    * [Redirect Offer](/help/main/c-experiences/c-manage-content/offer-redirect.md)
    * [Remote Offer](/help/main/c-experiences/c-manage-content/about-remote-offers.md)

1. **Bulk operations checkboxes** ( ![Bulk Operations icon](/help/main/assets/icons/Rectangle.svg) ): Select all offers or specific offers to perform bulk operations on them. The available actions depend on the permissions and on the offer status. For more information, see [Perform quick actions](#quick-actions).
1. **[!UICONTROL Name]**: The name of each offer. Click the table header to sort the list alphabetically in ascending or descending order by name. Two icons sit next to each name:

    * The **[!UICONTROL Quick Info]** icon ( ![Quick Info icon](/help/main/assets/icons/InfoOutline.svg) ) displays more information about the offer in a pop-up card.
    * The **[!UICONTROL More Actions]** icon ( ![More Actions icon](/help/main/assets/icons/MoreSmallList.svg) ) opens a menu of quick actions: **[!UICONTROL Edit]**, **[!UICONTROL Copy]**, **[!UICONTROL Delete]** and **[!UICONTROL Move]**, depending on the permissions and on the offer status.

    For more information, see [Perform quick actions](#quick-actions).

1. **[!UICONTROL Type]**: The offer type: **[!UICONTROL HTML Offers]**, [[!UICONTROL Redirect Offers]](/help/main/c-experiences/c-manage-content/offer-redirect.md), [[!UICONTROL Remote Offers]](/help/main/c-experiences/c-manage-content/about-remote-offers.md) and [[!UICONTROL JSON Offers]](/help/main/c-experiences/c-manage-content/create-json-offer.md).
1. **[!UICONTROL Source]**: The place where the offer was created: [!DNL Adobe Target], [!DNL Adobe Target Classic] or [!DNL Adobe Experience Manager].
1. **[!UICONTROL Last updated]**: The date and time of the last modification of the offer, and the person who made it. Click the table header to sort the list in ascending or descending order by date.

## Filter the Offers library {#filters}

The **[!UICONTROL Show filters]** icon ( ![Show Filters icon on the Offers page](/help/main/assets/icons/Filter.svg) ) filters offers by the following categories:

* **[!UICONTROL Type]**: **[!UICONTROL HTML Offer]**, [[!UICONTROL Redirect Offer]](/help/main/c-experiences/c-manage-content/offer-redirect.md), [[!UICONTROL Remote Offer]](/help/main/c-experiences/c-manage-content/about-remote-offers.md) and [[!UICONTROL JSON Offer]](/help/main/c-experiences/c-manage-content/create-json-offer.md).
* **[!UICONTROL Source]**: [!DNL Adobe Target], [!DNL Adobe Target Classic] and [!DNL Adobe Experience Manager].
* **AEM Type**: [Content Fragments](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md) and [Experience Fragments](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md). For more information about the fragment types, see [AEM Experience Fragments and Content Fragments overview](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md).

Filters are session-persistent.

## Perform quick actions {#quick-actions}

Quick actions are available through the icons next to each offer.

### Quick Info {#section_6B059DD121434E6292CAB393507D010E}

The **[!UICONTROL Quick Info]** icon ( ![Quick Info icon](/help/main/assets/icons/InfoOutline.svg) ) next to an offer name displays the definition of the offer in a pop-up card, without opening the offer. The card shows the following information, and the available options depend on the offer type (**[!UICONTROL HTML Offer]**, [[!UICONTROL JSON Offer]](/help/main/c-experiences/c-manage-content/create-json-offer.md), [[!UICONTROL Redirect Offer]](/help/main/c-experiences/c-manage-content/offer-redirect.md) or [[!UICONTROL Remote Offer]](/help/main/c-experiences/c-manage-content/about-remote-offers.md)):

* **[!UICONTROL Name]**
* **[!UICONTROL Offer ID]**
* **[!UICONTROL Type]**
* **[!UICONTROL Last Modified]**

The **[!UICONTROL View Full Details]** link of the card displays the attributes of a code offer and the activities that reference it, including the **[!UICONTROL Live Activities]** and **[!UICONTROL Inactive Activities]**. This information helps avoid an impact on other activities when an offer is edited. It does not apply to image offers.

### More Actions

The actions available for **[!UICONTROL Code Offers]** and for **[!UICONTROL Image Offers]** differ slightly.

#### [!UICONTROL Code Offer] options

The **[!UICONTROL More actions]** icon ( ![More Actions icon](/help/main/assets/icons/MoreSmallList.svg) ) next to an offer name opens a menu of quick actions. The following actions are available, depending on the permissions and on the offer status:

* **[!UICONTROL Edit]**
* **[!UICONTROL Copy]**
* **[!UICONTROL Delete]**
* **[!UICONTROL Move]**: To move one or more items into a folder, click **[!UICONTROL Move]** next to the item, click the folder, then click **[!UICONTROL Move]**.

The permissions determine which options display. For example, a user with **[!UICONTROL Observer]** permissions does not have the rights to use the **[!UICONTROL Copy]** option.

For detailed information about the tasks available for offers and folders, see [Work with content in the library](/help/main/c-experiences/c-manage-content/assets-working.md).

#### [!UICONTROL Image Offer] options

On the **[!UICONTROL Image Offers]** tab, hover over the image offer or folder, then click the icon of the task. The following options are available:

* **[!UICONTROL Select]**
* **[!UICONTROL Download]**
* **[!UICONTROL View Properties]**
* **[!UICONTROL More Actions]**
* **[!UICONTROL Edit]**
* **[!UICONTROL Annotate]**
* **[!UICONTROL Copy]**

For detailed information about the tasks available for offers and folders, see [Work with content in the library](/help/main/c-experiences/c-manage-content/assets-working.md).

>[!NOTE]
>
>Image offers are not part of the [Enterprise User Permissions](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) model.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-manage-content.md}}
