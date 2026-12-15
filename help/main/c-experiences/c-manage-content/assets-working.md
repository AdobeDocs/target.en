---
keywords: content library;assets;annotate;copy;delete asset;download asset;edit content;share card;view content properties
description: Learn which tasks are available on code offers, image offers and folders in the [!UICONTROL Offers] library of [!DNL Adobe Target].
title: Work with content in the library
feature: Experiences and Offers
role: User
level: Intermediate
exl-id: 2668ba68-29c8-4c3f-bebc-ba62760a8a61
TQID: 'https://experienceleague.adobe.com/xETbt9jN1zca-gyeKLFVxPvcYEQVBJn-N1zoimiDJko'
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
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
---

# Work with content in the library {#work-with-offers}

>[!BEGINSHADEBOX]

**On this page:** Learn which tasks are available on code offers, image offers and folders in the **[!UICONTROL Offers]** library of [!DNL Adobe Target].

>[!ENDSHADEBOX]

Code offers, image offers and their folders are managed in the **[!UICONTROL Offers]** library of [!DNL Adobe Target]. The available tasks include annotating, copying, deleting, downloading, editing, sharing, and viewing properties.

## Access the Offers library

The library gives access to every code offer and image offer, so that they can be organized and maintained.

1. Click **[!UICONTROL Offers]** > **[!UICONTROL Code Offers]** or **[!UICONTROL Image Offers]**.

   For information about searching the **[!UICONTROL Offers]** library, see [Search and filter content](/help/main/c-experiences/c-manage-content/filter-and-search-content.md).

1. (Conditional) For image offers, to toggle between the **[!UICONTROL Card View]** and the **[!UICONTROL List View]**, click the **[!UICONTROL Card View]** icon ( ![Card view icon](/help/main/assets/icons/ViewCard.svg) ) or the **[!UICONTROL List View]** icon ( ![List view icon](/help/main/assets/icons/ViewList.svg) ) in the upper right corner of the library.

The available actions are described in [Code Offers options](#code-offers-options) and [Image Offers options](#image-offers-options).

## [!UICONTROL Code Offers] options {#code-offers-options}

On the **[!UICONTROL Code Offers]** page, the actions on an offer or a folder are available through the **[!UICONTROL Quick Info]** icon ( ![Quick Info icon](/help/main/assets/icons/InfoOutline.svg) ) or the **[!UICONTROL More Actions]** icon ( ![More Actions icon](/help/main/assets/icons/MoreSmallList.svg) ) next to the item.

* **Information**: The **[!UICONTROL Quick Info]** icon displays the information of the offer, and its **[!UICONTROL View Full Details]** link displays the offer attributes and the activity usage. See [Quick Info](/help/main/c-experiences/c-manage-content/manage-content.md#section_6B059DD121434E6292CAB393507D010E).
* **[!UICONTROL Edit]**: Click the **[!UICONTROL More Actions]** icon > **[!UICONTROL Edit]** to edit the folder or the offer.
* **[!UICONTROL Copy]**: Click the **[!UICONTROL More Actions]** icon > **[!UICONTROL Copy]** to copy the offer. A copy that is then edited becomes a similar new offer.
* **[!UICONTROL Delete]**: Click the **[!UICONTROL More Actions]** icon > **[!UICONTROL Delete]** to delete the offer or the folder. See [Considerations when deleting items](#delete).
* **[!UICONTROL Move]**: Click the **[!UICONTROL More Actions]** icon > **[!UICONTROL Move]**, navigate to the destination of the offer or folder, then click **[!UICONTROL Move]**. For example, moving one or more folders into another folder creates subfolders.

## Use Coworker from the Code Offers library {#coworker}

If you have access to [!DNL Coworker] with your organization, the **[!UICONTROL Code Offers]** page provides an **[!UICONTROL Ask Coworker]** menu next to each offer. The menu is not available in the offer picker of an activity, on the **[!UICONTROL Image Offers]** page, or for [!DNL Visual] and [!DNL Offer Decisions] offers.

![Coworker menu for Offers list](assets/offers_coworker.png){zoomable="yes"}

Choose one of the following items to open [!DNL Coworker] with a question about that offer:

* **[!UICONTROL Check this offer for errors]**: Have [!DNL Coworker] explain what the offer shows visitors and check it for broken HTML or invalid JSON, missing links, and personalization tokens that do not resolve. This item is available for HTML and JSON offers, including AEM offers.
* **[!UICONTROL Write A/B test variants]**: Have [!DNL Coworker] write three variants of the offer for an A/B test, each with a hypothesis. This item is available for HTML and JSON offers, except AEM offers.
* **[!UICONTROL Personalize for my audiences]**: Have [!DNL Coworker] suggest the three of your audiences that fit the offer best and write a version of the offer for each. This item is available for HTML and JSON offers, except AEM offers.
* **[!UICONTROL Copy to another workspace]**: Have [!DNL Coworker] copy the offer to another workspace where you can edit. This item is available only if you can edit the offer and another workspace, and not for AEM offers.
* **[!UICONTROL Check where this offer is used]**: Have [!DNL Coworker] list the activities and experiences that use the offer, and flag the live activities that a change to the offer would affect.
* **[!UICONTROL Ask Coworker about this offer]**: Open [!DNL Coworker] with the offer as context, then ask your own question.

For more information about the available skills, see [Coworker skills for Adobe Target](/help/main/c-intro/coworker-skills.md).

## [!UICONTROL Image Offers] options {#image-offers-options}

On the **[!UICONTROL Image Offers]** page, an offer or a folder is selected by clicking its thumbnail on the left side of the **[!UICONTROL Title]** column. The action is then selected for that item.

* **Folders**: The following actions apply to one or more selected folders:

  * **[!UICONTROL Download]**: Downloads the folder and its contents.
  * **[!UICONTROL Copy]**: Copies the folder and its contents.
  * **[!UICONTROL Move]**: Click the **[!UICONTROL Move]** icon, keep the name of the folder or rename it, click **[!UICONTROL Select Destination]** to select the destination of the folder, then click **[!UICONTROL Move]**.
  * **[!UICONTROL Delete]**: Deletes the folder. See [Considerations when deleting items](#delete).

* **Offers**: The following actions apply to one or more selected image offers:

  * **[!UICONTROL Share]**: Shares the image offer with people or groups in the organization.
  * **[!UICONTROL Download]**: Downloads the image offer, or the folder and its contents.
  * **[!UICONTROL View Properties]**: Displays the properties of the item. The **[!UICONTROL Basic]** tab and the **[!UICONTROL Advanced]** tab together show all the available information. The properties can be edited and completed with metadata, publication status, and license data.
  * **[!UICONTROL Edit]**: Edits the folder or the offer.
  * **[!UICONTROL Annotate]**: Adds a note to the asset. Click the asset, select the area to annotate, then type the note.
  * **[!UICONTROL Copy]**: Copies the offer. A copy that is then edited becomes a similar new offer.
  * **[!UICONTROL Move]**: Click the **[!UICONTROL Move]** icon, navigate to the destination of the offer or folder, then click **[!UICONTROL Move]**. For example, moving one or more folders into another folder creates subfolders.
  * **[!UICONTROL Delete]**: Deletes the offer. See [Considerations when deleting items](#delete).

## Considerations when deleting items {#delete}

The following points apply when offers and folders are deleted. For the steps, see [Delete image offers or folders](/help/main/c-experiences/c-manage-content/assets-upload.md#delete-image-offers).

* An entire folder can be deleted, with any number of assets and subfolders inside. This feature is available in the [!DNL Target] UI and in the [!DNL Adobe Experience Cloud Assets] UI.
* When a folder with a large number of images is deleted, the background process can take several minutes before the UI refreshes and shows the final state. The time depends on the number of images, not on their size: a good estimate is ten minutes for 2,000 images. Other work can continue in the meantime, and the final state can be checked later to verify the deletion.
* Non-empty folders in the **[!UICONTROL Image Offers]** library can be deleted. When no image in the folder is referenced in an activity, the entire folder and its contents are deleted. When some images in the folder are referenced in an activity, all the unreferenced images are deleted, and the referenced images and the folders that contain them are retained.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-assets-working.md}}
