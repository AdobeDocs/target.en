---
keywords: form-based experience composer;form-based composer;refinements
description: Learn how to use the Adobe [!DNL Target] Form-Based Experience Composer for non-visual experience creation. Use this composer when the VEC is not available or not practical to use.
title: How Do I Use the Form-Based Experience Composer?
feature: Form-based Experience Composer
role: User
level: Intermediate
exl-id: d06a271b-f058-4c83-af75-da2a29774967
TQID: 'https://experienceleague.adobe.com/X67IwQIWaOUNZECFjyXCAFsxEr3-FunVIhlRugKsWm8'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c3941678-bb9e-4bea-bdba-ce89c7d01eba
    internal-label: Activity tools
subfeature_v2:
  - id: b39680ca-97f2-4fca-8fdd-bea7ed8010de
    internal-label: Form based Experience Composer
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
---
# Form-Based Experience Composer {#form-experience-composer}

>[!BEGINSHADEBOX]

**On this page:** Learn how to create experiences and offers for an activity with the [!DNL Adobe Target] **[!UICONTROL Form-Based Experience Composer]**.

>[!ENDSHADEBOX]

The **[!UICONTROL Form-Based Experience Composer]** is a non-visual interface for creating the experiences and offers of an activity. Use it for **[!UICONTROL A/B Test]**, **[!UICONTROL Experience Targeting]**, **[!UICONTROL Automated Personalization]** and **[!UICONTROL Recommendations]** activities when the **[!UICONTROL Visual Experience Composer]** (VEC) is not available or not practical, for example to deliver experiences and offers in emails, kiosks and voice assistants.

A **[!UICONTROL Recommendations]** activity does not contain experiences. Instead, select the criteria and the design. When several criteria or designs are selected, [!DNL Target] generates the experiences automatically.

## Open the composer

Start from the activity creation dialog box to open the **[!UICONTROL Form-Based Experience Composer]**.

1. Click **[!UICONTROL Create Activity]**, then select the activity type: **[!UICONTROL A/B Test]**, **[!UICONTROL Experience Targeting]**, **[!UICONTROL Automated Personalization]** or **[!UICONTROL Recommendations]**.

1. In the **[!UICONTROL Create Activity]** dialog box, select **[!UICONTROL Form]**.

    ![](assets/form_1.png)

1. (Conditional) For [!DNL Target Premium] customers, select a [workspace](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) from the **[!UICONTROL Choose Workspace]** drop-down list.

   The **[!UICONTROL Choose Workspace]** option is a [[!DNL Target Premium]](/help/main/c-intro/intro.md#premium) feature and might not display with a [!DNL Target Standard] license.

1. Select a property.

1. Click **[!UICONTROL Create]**.

   The composer opens. The screen differs for a **[!UICONTROL Recommendations]** activity, because that activity type has no experiences.

## Configure the activity

Each activity needs a name, at least one location and the audiences that qualify for it.

1. Click the **[!UICONTROL Rename]** icon ( ![Rename icon](/help/main/assets/icons/MoreSmallListVert.svg) ), click **[!UICONTROL Rename]**, enter a name for the activity, then click **[!UICONTROL Save]**.

   {{activity-name-rules}}

1. From the **[!UICONTROL Select Location]** dropdown, select a location from the list of available locations.

   A location that is not listed can also be entered, for example when the mbox has not yet been created or viewed on a page. Enter the location name carefully: if the spelling or capitalization differs from the mbox call, the activity does not deliver. A manually entered location is saved to the list of locations of that activity, so it can be selected again from the **[!UICONTROL Select Location]** drop-down list.

   >[!NOTE]
   >
   >A manually entered location is saved only in the context of the activity. It is created when a content delivery call is made. After that, it becomes available in other activities, in audiences and in other drop-down lists of locations.

    ![](assets/form_2.png)

1. Click **[!UICONTROL Add Audience Refinements]**, select one or more [audiences](/help/main/c-target/target.md#concept_A782F8481A5041EBA75103CB26376522), then click **[!UICONTROL Done]**.

   In the **[!UICONTROL Form-Based Experience Composer]**, full audience functionality has replaced refinements. Refinements of existing activities were migrated to [activity-only audiences](/help/main/c-target/creating-activity-only-audience.md#concept_A6BADCF530ED4AE1852E677FEBE68483).

## Add content to a location {#add-content}

From the advanced menu ( ![Advanced menu icon](/help/main/assets/icons/MoreSmallList.svg) ) of the **[!UICONTROL Content]** section, select the type of content to deliver in the location, then specify that content. The available options depend on the activity type.

![](assets/form_3.png)

### Select existing content

Use these options to deliver content that already exists in [!DNL Target].

* **[!UICONTROL Change HTML Offer]**: select an existing HTML offer.
* **[!UICONTROL Change JSON Offer]**: select an existing JSON offer.
* **[!UICONTROL Change Image Offer]**: select an image that is saved in the [!DNL Target] content library. To add a link to the image (click-through, destination, landing page and so on):

  1. Click **[!UICONTROL Change Image Offer]**.
  1. Select the image, then click **[!UICONTROL Edit Links]**.
  1. Enter the URL or select the page of the site, then click **[!UICONTROL Update]**.

* **[!UICONTROL Change Experience Fragment]**: select an Experience Fragment. See [Experience Fragments](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md).
* **[!UICONTROL Change Content Fragment]**: select a Content Fragment. See [Content Fragments](/help/main/c-integrating-target-with-mac/aem/content-fragments-aem.md).
* **[!UICONTROL Change Redirect Offer]**: select an existing redirect offer. See [Create redirect offers](/help/main/c-experiences/c-manage-content/offer-redirect.md).
* **[!UICONTROL Change Remote Offer]**: select an existing remote offer. See [Create remote offers](/help/main/c-experiences/c-manage-content/about-remote-offers.md).

### Create new content

Use these options to create a new code offer for the location.

**Create an HTML offer:**

1. From the advanced menu ( ![Advanced menu icon](/help/main/assets/icons/MoreSmallList.svg) ) of the **[!UICONTROL Content]** section, click **[!UICONTROL Create HTML Offer]**.
1. Enter an offer name.
1. Enter or paste the HTML code in the **[!UICONTROL Code]** box.
1. Click **[!UICONTROL Save]**.

**Create a JSON offer:**

1. From the advanced menu ( ![Advanced menu icon](/help/main/assets/icons/MoreSmallList.svg) ) of the **[!UICONTROL Content]** section, click **[!UICONTROL Create JSON Offer]**.

1. Enter an offer name.

1. Enter or paste the JSON code in the **[!UICONTROL Code]** box.

1. Click **[!UICONTROL Save]**.

### Add a recommendation or an offer decision

* **[!UICONTROL Add Recommendation]**: available for **[!UICONTROL Recommendations]** activities. Select the page type, then follow the steps of the interface. The selected criteria card also includes a direct link to edit those criteria. See [Create a Recommendations activity](/help/main/c-recommendations/t-create-recs-activity/create-recs-activity.md#create-recs-activity).
* **[!UICONTROL Add Offer Decision]**: available on the **[!UICONTROL Targeting]** page of the three-step guided workflow, for manual **[!UICONTROL A/B Test]** and **[!UICONTROL Experience Targeting]** (XT) activities only. Adds an offer created in [!DNL Adobe Journey Optimizer] to the activity, to deliver the best dynamic offer and experience with offer decisioning. See [Use offer decisions](/help/main/c-integrating-target-with-mac/ajo/offer-decision.md).

## Complete the activity

After the content is defined, add more locations if needed and continue with the activity workflow.

1. (Optional, for **[!UICONTROL A/B Test]**, **[!UICONTROL Automated Personalization]** and **[!UICONTROL Experience Targeting]** activities) To deliver content in additional locations, click **[!UICONTROL Add Location]**, then configure the location and the content.

1. Click **[!UICONTROL Next]**, then complete the remaining steps for the activity type:

   * [Create an A/B Test](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)
   * [Create an Experience Targeting activity](/help/main/c-activities/t-experience-target/t-xt-create/xt-create.md#create-xt-activity)
   * [Create a Recommendations activity](/help/main/c-recommendations/t-create-recs-activity/create-recs-activity.md#create-recs-activity)

## Training video: Form-based Composer ![Tutorial badge](/help/main/assets/tutorial.png)

This video demonstrates the following topics:

* Create an activity with the **[!UICONTROL Form-Based Experience Composer]**.
* Understand when to use the **[!UICONTROL Form-Based Experience Composer]** instead of the **[!UICONTROL Visual Experience Composer]**.
* Use refinements to target a location.

>[!VIDEO](https://video.tv.adobe.com/v/17390)

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-form-experience-composer.md}}
