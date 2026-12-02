---
keywords: redirect offer;create redirect offer;add html offer;Pass all URL parameters in redirect
description: Learn how to create redirect offers that send visitors to a different page, and how to apply them in activities.
title: Create redirect offers
feature: Experiences and Offers
role: User
level: Intermediate
exl-id: b7b960cb-5057-455b-8fab-86dd37343a04
TQID: 'https://experienceleague.adobe.com/-kFkgCCbzb34aNAxW-Q1CqmyK9rETL0qVMQeEP9JtrY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: ef98a6e0-f26c-4870-9bd4-e6b72e9cc699
    internal-label: Experiences and offers
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
---
# Create redirect offers {#create-redirect-offers}

>[!BEGINSHADEBOX]

**On this page:** Learn how to create redirect offers that send visitors to a different page, and how to apply them in activities.

>[!ENDSHADEBOX]

>[!IMPORTANT]
>
>Consult the implementation consultant before launching tests that use redirect offers.

A redirect offer sends visitors to a different page instead of changing pieces of content within a page. It suits the comparison of two completely different pages, where an A/B test compares page A with page B. The **[!UICONTROL A/B Test]** activity has two experiences: one points to the default page A, and the other uses a redirect offer to send the visitor to page B.

The redirect offer runs JavaScript code that redirects the browser. The code uses the `window.location.replace();` method, so the page that the visitor is redirected from is not stored in the browser history. Visitors can therefore still use the back button of the browser. To pass the referrer value of the landing page, use an HTML offer instead of a redirect offer.

>[!NOTE]
>
>* Redirect offers can be created on the **[!UICONTROL Offers]** > **[!UICONTROL Code Offers]** page or in the [Form-Based Experience Composer](/help/main/c-experiences/form-experience-composer.md). They cannot be created or applied in the **[!UICONTROL Visual Experience Composer]** (VEC), because content is injected in the [!DNL Target] request locations, which are most likely not appropriate for a global [!DNL Target] request.
>
>* Redirect offers cannot be used in AJAX mboxes (`mboxUpdate`).
>
>* Redirect offers in activities that use [**[!UICONTROL Analytics as the reporting source]**](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T) require an implementation that meets minimum requirements, and further important information applies. See [Redirect Offers - A4T FAQ](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md).
>
>* To set up an experience that redirects, see [Redirect to a URL](/help/main/c-experiences/c-visual-experience-composer/redirect-offer.md#redirect-to-url).


## Redirect URL and options {#redirect-url-and-options}

The URL and the options of a redirect offer define where visitors are sent and which information is passed to the destination page. Both creation procedures on this page use them.

The redirect URL must be an absolute URL.

>[!NOTE]
>
>A redirect offer causes an infinite loop if the redirect URL also qualifies the visitor for the same activity. To prevent the loop, add a query parameter to the redirect URL (for example, `?redirect=true`), then check in the activity audience or in the template rule that this parameter is not present. The visitor then does not re-qualify for the activity after the redirect.

The following options customize a redirect offer:

* **[!UICONTROL Include all URL parameters]:** Propagates all the URL parameters present on the previous page to the redirected page.

  For example, a redirect from a men's page to a men's shirts category page can keep the dynamic parameters of the URL, which track whether visitors reached the site via email, banner ad, search ad, or organically. With this option enabled, the redirect offer on the page `https://www.mycompany.com/mens.html?emailId=123` automatically becomes `https://www.mycompany.com/mensShirts.html?emailId=123` when only `https://www.mycompany.com/mensShirts.html` was entered in the URL box.

* **[!UICONTROL Pass mbox session ID]:** Includes the `sessionId` automatically in the redirect. This option is required to redirect to a different domain, but only when testing clicks from an email or clicks from one domain to another. The `sessionId` matches the cookie of the visitor, so the visitor continues to be tracked and the proper content is shown.

  With the first-party and third-party cookie setup, the mbox session ID does not need to be passed when crossing domains. The ID persists on the third-party cookie, so it is not necessary in the URL.

## Create a redirect offer from the [!UICONTROL Code Offers] page {#create-from-code-offers}

A redirect offer created on the **[!UICONTROL Code Offers]** page sends visitors to a different page, for example to compare two completely different pages in an A/B test.

1. Click **[!UICONTROL Offers]**, then select the **[!UICONTROL Code Offers]** tab.

1. Click **[!UICONTROL Create Offer]** > **[!UICONTROL Redirect Offer]**.

    ![Code Offers tab of the Offers page with the Create Offer menu open and Redirect Offer highlighted](assets/offer_redirect_1.png)

1. Enter a descriptive name for the offer.

   A descriptive name helps users locate the offer quickly in the **[!UICONTROL Assets]** library.

1. (Conditional) For a [[!DNL Target Premium] account](/help/main/c-intro/intro.md#premium), select the [workspace](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md#section_B82EB409B67C4D9D9D20CE30E48DB1DC).

1. Enter the absolute URL of the content or destination to redirect to.

1. Select the options to customize the redirect offer. See [Redirect URL and options](#redirect-url-and-options).

    ![Create Redirect Offer dialog with the Name, Workspace and Redirect URL fields, and the Include all URL parameters and Pass mbox session ID toggles highlighted](assets/offer_redirect_2.png)

1. Click **[!UICONTROL Create]**.

## Create a redirect offer in the [!UICONTROL Form-Based Experience Composer] {#create-from-form-composer}

A redirect offer can also be created while an activity is built in the [Form-Based Experience Composer](/help/main/c-experiences/form-experience-composer.md), to send the visitors of a location in that activity to a different page.

1. While creating the activity, select the location to display the **[!UICONTROL Content]** section.

1. Click the **[!UICONTROL Content]** drop-down list, click the **[!UICONTROL More Actions]** icon ( ![More Actions icon](/help/main/assets/icons/MoreSmallList.svg) ), then click **[!UICONTROL Change Redirect Offer]**.

    ![Content menu of a location in the Form-Based Experience Composer with Change Redirect Offer highlighted](assets/offer_redirect_3.png)

1. Click **[!UICONTROL Create Offer]** > **[!UICONTROL Redirect Offer]**.

    ![Change Redirect Offer dialog with the Create Offer menu open and Redirect Offer highlighted](assets/offer_redirect_4.png)

1. Enter a descriptive name for the offer.

   A descriptive name helps users locate the offer quickly in the **[!UICONTROL Assets]** library.

1. Enter the absolute URL of the content or destination to redirect to.

1. Select the options to customize the redirect offer. See [Redirect URL and options](#redirect-url-and-options).

    ![Create Redirect Offer dialog with the Name, Workspace and Redirect URL fields, and the Include all URL parameters and Pass mbox session ID toggles highlighted](assets/offer_redirect_2.png)

1. Click **[!UICONTROL Create]**.

## Use redirect offers in activities {#use-redirect-offers}

Redirect offers are applied with the [[!UICONTROL Form-Based Experience Composer]](/help/main/c-experiences/form-experience-composer.md), a non-visual interface for creating experiences and offers. The composer is useful in **[!UICONTROL A/B Tests]**, **[!UICONTROL Experience Targeting]** (XT), **[!UICONTROL Automated Personalization]** (AP), and **[!UICONTROL Recommendations]** activities when the **[!UICONTROL Visual Experience Composer]** is not available or practical, for example to create experiences that use redirect offers. Redirect offers cannot currently be applied in the **[!UICONTROL Visual Experience Composer]** (VEC).

1. Create or edit an activity in the **[!UICONTROL Form-Based Experience Composer]**.

   See [Form-Based Experience Composer](/help/main/c-experiences/form-experience-composer.md) for detailed step-by-step instructions.

1. Specify the location and add any audience refinements that are necessary.

1. Click the **[!UICONTROL Content]** drop-down list, click the **[!UICONTROL More Actions]** icon ( ![More Actions icon](/help/main/assets/icons/MoreSmallList.svg) ), then click **[!UICONTROL Change Redirect Offer]**.

    ![Content menu of a location in the Form-Based Experience Composer with Change Redirect Offer highlighted](assets/offer_redirect_3.png)

1. Select the redirect offer in the **[!UICONTROL Change Redirect Offer]** dialog box, then click **[!UICONTROL Add]**.

    ![Change Redirect Offer dialog with one redirect offer selected and the Add button](assets/offer_redirect_5.png)

1. Finish configuring the activity.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-offer-redirect.md}}
