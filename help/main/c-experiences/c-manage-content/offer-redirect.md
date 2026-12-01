---
keywords: redirect offer;create redirect offer;add html offer;Pass all URL parameters in redirect
description: Learn how to create redirect offers to seamlessly guide browsers to new pages.
title: How Do I Create Redirect Offers?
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
# Create redirect offers

Learn how to create redirect offers to seamlessly guide browsers to new pages. 

You might have two completely different pages to test instead of just changing pieces of content within a page. In this case, your A/B test compares page A vs. page B. Set up an [!UICONTROL A/B Test] activity with two experiences: one pointing to the default page A, and the other redirecting to page B. The offer is configured to redirect the visitor to a different page.

>[!NOTE]
>
> * Redirect offers can be created on the [!UICONTROL Offers] > [!UICONTROL Code Offers] page or in the [Forms-Based Experience Composer](/help/main/c-experiences/form-experience-composer.md). You cannot create or apply redirect offers in the [!UICONTROL Visual Experience Composer] (VEC). Content is injected in the [!DNL Target] request locations, so these locations are most likely not appropriate for a global [!DNL Target] request.
>
>* You cannot use redirect offers in AJAX mboxes (`mboxUpdate`).
>
>* For redirect offers in activities using [[!UICONTROL Analytics as the reporting source]](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T), your implementation must meet certain minimum requirements. In addition, there is important information that you need to know. See [Redirect Offers - A4T FAQ](/help/main/c-integrating-target-with-mac/a4t/r-a4t-faq/a4t-faq-redirect-offers.md#concept_21BF213F10E1414A9DCD4A98AF207905).
>
>* For information about setting up an experience that redirects, see [Redirect to a URL](/help/main/c-experiences/c-visual-experience-composer/redirect-offer.md#redirect-to-url).

The redirect offer executes JavaScript code to redirect the browser. It uses the `window.location.replace();` method, so the page the visitor is redirected from is not stored in the browser history. This process allows visitors to use the back button in their browsers.

>[!NOTE]
>
>If you want to pass the referrer value of the landing page, use an HTML offer rather than a redirect offer.

## Create a redirect offer from the [!UICONTROL Code Offers] page

1. Click **[!UICONTROL Offers]**, then select the **[!UICONTROL Code Offers]** tab.
1. Click **[!UICONTROL Create Offer]** > **[!UICONTROL Redirect Offer]**.
1. Provide a descriptive name for the offer.

   A descriptive name helps you and others quickly find the offer in the [!UICONTROL Assets] library.

1. (Conditional) If you have a [Target Premium account](/help/main/c-intro/intro.md#premium), select the desired [workspace](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md##section_B82EB409B67C4D9D9D20CE30E48DB1DC).

1. Specify the URL for the unique content or destination that you want to redirect to. This URL must be an absolute URL.

   >[!NOTE]
   >
   >Redirect offers result in an infinite loop if the redirect URL also qualifies the user for the same activity. To prevent this, add a query parameter to the redirect URL (for example, `?redirect=true`). Then, in the activity audience or in the template rule, check that this query parameter is not present. This ensures that the user does not re-qualify for the activity after being redirected.

1. Select the desired options to customize your redirect offer:

   * **[!UICONTROL Include all URL parameters]:** Enable this option if you want all the URL parameters present on the previous page to be propagated to the redirected page.

      For example, you want to redirect people directly from a men's page to a men's shirts category page. You also want the dynamic parameters in the URL to be passed because this method is how you track if people reached your site via email, banner ad, search ad, or organically. By enabling this option, your redirect offer on page `https://www.mycompany.com/mens.html?emailId=123` automatically becomes `https://www.mycompany.com/mensShirts.html?emailId=123` when all you entered in the URL box was `https://www.mycompany.com/mensShirts.html`. 

   * **[!UICONTROL Pass mbox session ID]:** Required to redirect to a different domain. Slide the toggle to enable this option if you want the `sessionId` to be automatically included in the redirect. This option is required only when you are testing clicks from an email or clicks from one domain to another. The `sessionId` matches the visitor's cookie so the visitor can continue to be tracked and the proper content is shown.

      If you use the 1st- & 3rd-party cookie setup, you do not need to pass the mbox session ID when crossing domains. It is persistent on the 3rd-party cookie, so it is not necessary in the URL.

1. Click **[!UICONTROL Create]**.

>[!IMPORTANT]
>
>Ask your implementation consultant before launching these tests.

## Create a redirect offer using the [!UICONTROL Form-Based Experience Composer]

1. While creating an activity using the [Form-Based Experience Composer](/help/main/c-experiences/form-experience-composer.md), select the location to display the **[!UICONTROL Content]** section.
1. Click the **[!UICONTROL Content]** drop-down list, click the **[!UICONTROL List]** icon ( ![List](/help/main/assets/icons/MoreSmallList.svg) ), then click **[!UICONTROL Change Redirect Offer]**.
1. Click **[!UICONTROL Create Offer]** > **[!UICONTROL Redirect Offer]**.
1. Provide a descriptive name for the offer.

   A descriptive name helps you and others quickly find the offer in the [!UICONTROL Assets] library.

1. Specify the URL for the unique content or destination that you want to redirect to. This URL must be an absolute URL.

   >[!NOTE]
   >
   >Redirect offers result in an infinite loop if the redirect URL also qualifies the user for the same activity. To prevent this, add a query parameter to the redirect URL (for example, `?redirect=true`). Then, in the activity audience or in the template rule, check that this query parameter is not present. This ensures that the user does not re-qualify for the activity after being redirected.

1. Select the desired options to customize your redirect offer:

   * **[!UICONTROL Include all URL parameters]:** Slide the toggle to enable this option if you want all the URL parameters present on the previous page to be propagated to the redirected page.

      For example, you want to redirect people directly from a men's page to a men's shirts category page. You also want the dynamic parameters in the URL to be passed because this method is how you track if people reached your site via email, banner ad, search ad, or organically. By enabling this option, your redirect offer on page `https://www.mycompany.com/mens.html?emailId=123` automatically becomes `https://www.mycompany.com/mensShirts.html?emailId=123` when all you entered in the URL box was `https://www.mycompany.com/mensShirts.html`. 

   * **[!UICONTROL Pass mbox session ID]:** Required to redirect to a different domain. Slide the toggle to enable this option if you want the `sessionId` to be automatically included in the redirect. This option is required only when you are testing clicks from an email or clicks from one domain to another. The `sessionId` matches the visitor's cookie so the visitor can continue to be tracked and the proper content is shown.

      If you use the 1st- & 3rd-party cookie setup, you do not need to pass the mbox session ID when crossing domains. It is persistent on the 3rd-party cookie, so it is not necessary in the URL.

1. Click **[!UICONTROL Create]**.

>[!IMPORTANT]
>
>Ask your implementation consultant before launching these tests.

## Use redirect offers in activities

Apply redirect offers using the [[!UICONTROL Form-Based Experience Composer]](/help/main/c-experiences/form-experience-composer.md). You cannot currently apply redirect offers using the [!UICONTROL Visual Experience Composer] (VEC).

The [!DNL Adobe Target] [!UICONTROL Form-Based Experience Composer] is a non-visual experience and offer creation interface that is useful in creating experiences for use in [!UICONTROL A/B Tests], [!UICONTROL Experience Targeting] (XT), [!UICONTROL Automated Personalization] (AP), and [!UICONTROL Recommendations] activities when the [!UICONTROL Visual Experience Composer] is not available or practical for use. For example, you might use the [!UICONTROL Form-Based Experience Composer] to create experiences that use redirect offers.

1. Create or edit an activity in the [!UICONTROL Form-Based Experience Composer].

   See [Form-Based Experience Composer](/help/main/c-experiences/form-experience-composer.md) for detailed step-by-step instructions.

1. Specify the desired location and add any audience refinements as necessary.

1. Click the **[!UICONTROL Content]** drop-down list, click the **[!UICONTROL List]** icon ( ![List](/help/main/assets/icons/MoreSmallList.svg) ), then click **[!UICONTROL Change Redirect Offer]**.
1. Select the desired redirect offer from the [!UICONTROL Select Redirect Offer] dialog box, then click **[!UICONTROL Add]**.
1. Finish configuring the activity. 

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-manage-content-offer-redirect.md}}
