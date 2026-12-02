---
keywords: remote offer;cached content;dynamic content;url type
description: Learn how to create remote offers that deliver content hosted outside of [!DNL Target], and how to choose between cached and dynamic remote offers.
title: Create remote offers
feature: Experiences and Offers
role: User, Developer
level: Intermediate
exl-id: 6a5283ee-c1fb-49f7-8e7f-c23ccde26ade
TQID: 'https://experienceleague.adobe.com/maKcis5ROOKMcc3-axxGv1qJIQzC6o-Qc-Cjl8clQ1I'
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
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
---
# Create remote offers {#create-remote-offers}

>[!BEGINSHADEBOX]

**On this page:** Learn how to create remote offers that deliver content hosted outside of [!DNL Target], and how to choose between cached and dynamic remote offers.

>[!ENDSHADEBOX]

A remote offer holds content that is hosted outside of [!DNL Adobe Target]. [!DNL Target] references this content and delivers it to websites. The content can reside in a content management system (CMS) or in another system, for ease of use or for security reasons.

Examples of remote offers include:

* Different versions of cross-sells
* Dynamic shopping cart messages
* Forms
* Calculators
* Interest rate updates
* Emails
* Kiosks
* Voice assistants

>[!NOTE]
>
>Remote offers can be created on the **[!UICONTROL Offers]** > **[!UICONTROL Code Offers]** page or in the [Form-Based Experience Composer](/help/main/c-experiences/form-experience-composer.md). They cannot be created or applied in the **[!UICONTROL Visual Experience Composer]** (VEC), because content is injected in the [!DNL Target] request locations, which are most likely not appropriate for a global [!DNL Target] request.

## Best practices for using remote offers {#section_7718512D08E14121B6F6B8C38134F4BC}

The following best practices apply to remote offers in activities.

* Remote offers are supported in:

  * A/B activities
  * Experience Targeting (XT) activities
  * Form-based workflows

* Remote offers are not supported in:

  * [Premium features](/help/main/c-intro/intro.md#premium): Automated Personalization (AP), Auto-Target, and Recommendations
  * Multivariate Testing (MVT), which relies on the VEC, and the VEC does not support remote offers

* When the offer resides in the same domain as the [!DNL Target] requests, the **[!UICONTROL Onsite Cached]** option allows relative URLs for the offer location. When the activity moves from the staging servers to production, the content then remains accessible without a manual change of the URL.

* For a test that involves data generated dynamically by the server, the **[!UICONTROL Onsite Dynamic]** option might be the right choice.
* To test only the appearance of existing remote offer content, use the **[!UICONTROL Visual Experience Composer]** to change the look and feel of the content returned from the content management system.
* The [remote offer selection matrix](#reference_B23BEDD29DDD47709A7651AFD27E776B) helps choose the type of offer best suited to a specific case. For questions, consult the account representative.

## [!UICONTROL Onsite Cached] and [!UICONTROL Onsite Dynamic] URLs {#url-type}

The URL type of a remote offer determines whether the content is served from [!DNL Target] or from the system that hosts it.

### [!UICONTROL Onsite Cached] URL {#onsite-cached}

The content of a cached remote offer is served from [!DNL Target].

Every two hours, [!DNL Target] fetches the content at the remote URL and stores it inside [!DNL Target]. When visitors load a site with an experience that includes the remote offer, [!DNL Target] delivers the offer.

Cached remote offers provide enhanced security: a user logged in to [!DNL Target] cannot change the content. Changing the content requires logging in to the content management system or other system and changing it there.

A cached remote offer accepts an absolute or a relative URL.

### [!UICONTROL Onsite Dynamic] URL {#onsite-dynamic}

A dynamic remote offer is served from the content management system or other system rather than from [!DNL Target].

Instead of content that is cached periodically and delivered by [!DNL Target] whenever visitors load the site, a dynamic remote offer calls the system that hosts the content. Specific information can be passed in that call, so the returned offer can be dynamic, or different, for each user. For example, when a user logs in to a credit card website with an experience that includes a dynamic remote offer, parameters with the account information of the user can be passed into the URL. The website can then provide user-specific information, such as the account balance.

To add one or more [!DNL Target] requests or request parameters, click **[!UICONTROL Add Parameter]**.

### How dynamic remote offers work {#concept_CC2A969420B34364A9FA78C1CE251818}

Dynamic remote offers use the dynamic page technology of the site to pass values to the offer.

The offer runs after the page is rendered. An invisible iFrame gathers the data, copies it out of the frame, and inserts it on the page with the passed values.

![Diagram of the five steps of a dynamic remote offer between the browser of the visitor, the website and Target](assets/remote_offer_howitworks_2.png)

1. The browser of the visitor requests a page from the server.
1. The browser renders the page, including the mboxes.
1. The `mboxCreate` call includes the parameters necessary to render the dynamic content.
1. [!DNL Target] returns a URL with the location of the dynamic content and its parameters, and sets an iFrame in the mbox area.
1. The browser requests the URL and renders the content in the page.

### Remote offer selection matrix {#reference_B23BEDD29DDD47709A7651AFD27E776B}

The remote offer selection matrix helps decide which type of remote offer to choose: **[!UICONTROL Onsite Cached]** or **[!UICONTROL Onsite Dynamic]**.

| Feature | Onsite Cached | Onsite Dynamic |
|--- |--- |--- |
|Updates each time a visitor makes a request|No|Yes|
|Content updates|Cached every two hours|Updated immediately upon each request|
|Load time|Faster|Slower due to request processing|
|Can see JavaScript on page|Yes|No, but can pass via URL|
|Offers can include JavaScript|Yes|Yes|
|Offer URL|Absolute or relative|Relative|
|Requesting computer|Adobe servers|The computer of the visitor, which carries the cookies of the visitor|

## Create a remote offer from the [!UICONTROL Code Offers] page {#create-from-code-offers}

A remote offer created on the **[!UICONTROL Code Offers]** page references content hosted in a CMS or in another system, so that [!DNL Target] can deliver this content in activities.

1. Click **[!UICONTROL Offers]**, then select the **[!UICONTROL Code Offers]** tab.
1. Click **[!UICONTROL Create Offer]** > **[!UICONTROL Remote Offer]**.

    ![Change Redirect Offer dialog with one redirect offer selected and the Add button](assets/remote_offer_2.png)

1. In the **[!UICONTROL Create Remote Offer]** dialog, enter a descriptive name for the offer.

   A descriptive name helps users locate the offer quickly in the **[!UICONTROL Offers]** library.

1. (Conditional) For a [[!DNL Target Premium] account](/help/main/c-intro/intro.md#premium), select the [workspace](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#section_B82EB409B67C4D9D9D20CE30E48DB1DC).

1. Select the URL type, **[!UICONTROL Onsite Cached]** or **[!UICONTROL Onsite Dynamic]**. See [Onsite Cached and Onsite Dynamic URLs](#url-type).

    ![Change Redirect Offer dialog with one redirect offer selected and the Add button](assets/remote_offer_1.png)

1. Enter the remote URL of the offer.

1. Click **[!UICONTROL Create]**.

## Create a remote offer in the [!UICONTROL Form-Based Experience Composer] {#create-from-form-composer}

A remote offer can also be created while an activity is built in the [Form-Based Experience Composer](/help/main/c-experiences/form-experience-composer.md), to use the hosted content directly in a location of that activity.

1. While creating the activity, select the location to display the **[!UICONTROL Content]** section.

1. Click the **[!UICONTROL Content]** drop-down list, click the **[!UICONTROL More Actions]** icon ( ![More Actions icon](/help/main/assets/icons/MoreSmallList.svg) ), then click **[!UICONTROL Change Remote Offer]**.

    ![Change Redirect Offer dialog with one redirect offer selected and the Add button](assets/remote_offer_3.png)

1. Click **[!UICONTROL Create Offer]** > **[!UICONTROL Remote Offer]**.

    ![Change Redirect Offer dialog with one redirect offer selected and the Add button](assets/remote_offer_4.png)

1. Enter a descriptive name for the offer.

   A descriptive name helps users locate the offer quickly in the **[!UICONTROL Assets]** library.

1. (Conditional) For a [[!DNL Target Premium] account](/help/main/c-intro/intro.md#premium), select the [workspace](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#section_B82EB409B67C4D9D9D20CE30E48DB1DC).

1. Select the URL type, **[!UICONTROL Onsite Cached]** or **[!UICONTROL Onsite Dynamic]**. See [Onsite Cached and Onsite Dynamic URLs](#url-type).

    ![Change Redirect Offer dialog with one redirect offer selected and the Add button](assets/remote_offer_1.png)

1. Enter the remote URL of the offer.

1. Click **[!UICONTROL Create]**.

## Use remote offers in activities {#use-remote-offers}

Remote offers are applied with the [[!UICONTROL Form-Based Experience Composer]](/help/main/c-experiences/form-experience-composer.md), a non-visual interface for creating experiences and offers. The composer is useful in **[!UICONTROL A/B Tests]**, **[!UICONTROL Experience Targeting]** (XT), **[!UICONTROL Automated Personalization]** (AP), and **[!UICONTROL Recommendations]** activities when the **[!UICONTROL Visual Experience Composer]** is not available or practical, for example to create experiences that use remote offers. Remote offers cannot currently be applied in the **[!UICONTROL Visual Experience Composer]** (VEC).

1. Create or edit an activity in the **[!UICONTROL Form-Based Experience Composer]**.

   See [Form-Based Experience Composer](/help/main/c-experiences/form-experience-composer.md) for detailed step-by-step instructions.

1. Specify the location and add any audience refinements that are necessary.

1. Click the **[!UICONTROL Content]** drop-down list, click the **[!UICONTROL More Actions]** icon ( ![More Actions icon](/help/main/assets/icons/MoreSmallList.svg) ), then click **[!UICONTROL Change Remote Offer]**.

    ![Change Redirect Offer dialog with one redirect offer selected and the Add button](assets/remote_offer_3.png)

1. Select the remote offer in the **[!UICONTROL Change Remote Offer]** dialog box, then click **[!UICONTROL Add]**.

1. Finish configuring the activity.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-about-remote-offers.md}}
