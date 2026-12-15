---
keywords: site pages;target site pages;targeting;current page;target current page;previous page;target previous page;landing page;target landing page;http header
description: Learn how to target visitors using [!DNL Adobe Target] who are on a specific page on your site.
title: Can I Target Visitors Based on Site Pages?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 4c770b7b-775f-4483-aced-43f18a9a68c1
TQID: https://experienceleague.adobe.com/ROMKabnbH3yE-W61IQk9CtNpKMg7zA6-qdxu272EVOI
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
---
# Site Pages {#site-pages}

>[!BEGINSHADEBOX]

**On this page:** Learn how to target visitors in an audience based on the page they view, the page they came from, the page they landed on, or the HTTP header of the request.

>[!ENDSHADEBOX]

The [!UICONTROL Site Pages] category of the audience builder targets visitors using [!DNL Adobe Target] who access a specific page on a site.

## Create an audience that targets site pages {#create}

Create the audience to target visitors based on the pages they visit or on the information in the HTTP header of their request.

1. In the [!DNL Target] interface, click **[!UICONTROL Audiences]** > **[!UICONTROL Create Audience]**.

1. Name the audience and add an optional description.

1. Drag and drop **[!UICONTROL Site Pages]** into the audience builder pane.

   ![Site Pages audience](assets/target_site_pages.png)

1. Click the **[!UICONTROL Select]** drop-down list, select one of the options described in [Site page options](#site-page-options), then configure the rule as desired.

   The available options and evaluators in the subsequent drop-down lists of the rule vary depending on the selected option. The following illustration shows the available options if **[!UICONTROL Current Page]** is chosen:

   ![Current Page](assets/current-page.png)

1. (Optional) Set up additional rules for the audience.

1. Click **[!UICONTROL Done]**.

## Site page options {#site-page-options}

The following options are available in the initial drop-down list when **[!UICONTROL Select]** is chosen.

| Option | Targets | Options in the second drop-down list |
| --- | --- | --- |
| **[!UICONTROL Current Page]** | The page the user is viewing. | **[!UICONTROL URL]**, **[!UICONTROL Domain]**, **[!UICONTROL Query]**, **[!UICONTROL Subdomain]**, **[!UICONTROL Top-Level Domain]**, **[!UICONTROL Path]**, **[!UICONTROL Hash (#) fragment]** |
| **[!UICONTROL Previous Page]** | The page the user was viewing before clicking to the current page. | **[!UICONTROL URL]**, **[!UICONTROL Domain]**, **[!UICONTROL Query]**, **[!UICONTROL Subdomain]**, **[!UICONTROL Top-Level Domain]**, **[!UICONTROL Path]** |
| **[!UICONTROL Landing Page]** | The first page the visitor sees when accessing the site. | **[!UICONTROL URL]**, **[!UICONTROL Domain]**, **[!UICONTROL Query]**, **[!UICONTROL Subdomain]**, **[!UICONTROL Top-Level Domain]**, **[!UICONTROL Path]**, **[!UICONTROL Hash (#) fragment]** |
| **[!UICONTROL HTTP Header]** | The information in the HTTP header of the [!DNL Target] request. | The HTTP headers listed in [HTTP Header](#http-header) |

For more information about how [!DNL Target] evaluates URLs, see [Targets and audiences FAQ](/help/main/c-target/c-troubleshooting-targets-and-audiences/troubleshooting-targets-and-audiences.md).

### Previous Page {#previous-page}

The user must click from the previous page to the current page for the page to be tracked. The previous page is not tracked if the user types a new URL in the browser. The actual content of this page depends on the design of the site. For example, if the current page displays information about a specific product, the previous page might be a category page where the visitor selects the specific item (for example, a page displaying several cameras of a certain type), or it might be the home page that leads to the final page.

### Landing Page {#landing-page}

The landing page is the first page the visitor sees when accessing the site. For example, if the visitor clicks a link on Google that leads to a category page, then the category page is the landing page. If the link leads to the home page, then the home page is the landing page. The landing page is remembered for the session of the visitor, so targeting deeper in the site can be based on the landing page of the visitor in this session.

>[!NOTE]
>
>The `landing.url` object is reset on a subdomain change or direct URL replacement.

### HTTP Header {#http-header}

This option evaluates the information in the HTTP header of the [!DNL Target] request. For example, if the HTTP header contains language information, a rule that contains the `Accept-Language: es` condition targets visitors who access the page in Spanish.

+++ Available HTTP headers

**[!UICONTROL Accept]**, **[!UICONTROL Accept-Charset]**, **[!UICONTROL Accept-Encoding]**, **[!UICONTROL Accept-Language]**, **[!UICONTROL Authorization]**, **[!UICONTROL Cache-Control]**, **[!UICONTROL Connection]**, **[!UICONTROL Content-Length]**, **[!UICONTROL Content-MDS]**, **[!UICONTROL Content-Type]**, **[!UICONTROL Date]**, **[!UICONTROL Expect]**, **[!UICONTROL From]**, **[!UICONTROL Host]**, **[!UICONTROL If-Match]**, **[!UICONTROL If-Modified-Since]**, **[!UICONTROL If-None-Match]**, **[!UICONTROL If-Range]**, **[!UICONTROL If-Unmodified-Since]**, **[!UICONTROL Max-Forwards]**, **[!UICONTROL Pragma]**, **[!UICONTROL Proxy-Authorization]**, **[!UICONTROL Range]**, **[!UICONTROL Referrer]**, **[!UICONTROL TE]**, **[!UICONTROL Upgrade]**, **[!UICONTROL User-Agent]**, **[!UICONTROL Via]** and **[!UICONTROL Warning]**

+++

### Domain and Query {#domain-query}

If **[!UICONTROL Current Page]**, **[!UICONTROL Previous Page]** or **[!UICONTROL Landing Page]** is chosen, the **[!UICONTROL Domain]** and **[!UICONTROL Query]** options are available. Consider the following when choosing these options:

* **Domain:** The full domain of the page. When specifying a domain, best practice is to use "contains." For example, "Domain equals facebook.com" does not accept `m.facebook.com` or `www.facebook.com`. "Domain contains facebook.com" accepts any variant of facebook.com.
* **Query:** The content of the URL after the first question mark (?).

  `foo.html?e0a72cb2a2c7`

### User-defined query parameters and headers {#user-defined}

Site pages audiences can also be created using a "user-defined query parameter" or a "user-defined header." Use a:

* Query parameter if the rule selected by the user is **[!UICONTROL Current Page]**, **[!UICONTROL Landing Page]** or **[!UICONTROL Previous Page]**
* Header if the rule selected by the user is an HTTP header

## Troubleshooting {#ts}

* For landing page audiences to function properly, requests must have the `mboxReferrer` parameter set (for the Delivery API, the `context.address.referringUrl` parameter) that the at.js JavaScript library takes from the page using the `document.referrer` attribute. This `HTMLDocument` attribute returns the URI of the page the user has navigated from. The value of this attribute is an empty string when the user navigates to the page directly (not through a link, but, for example, via a bookmark).

  If this behavior does not match the requirements, consider performing one of the following actions:

  * Pass [mbox parameters](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/global-mbox/pass-parameters-to-global-mbox.html){target=_blank} to [!DNL Target] to be used for targeting purposes.
  * Use an [A/B Test activity](/help/main/c-activities/t-test-ab/test-ab.md) instead of a landing page activity. A/B Test activities do not switch experiences for the same visitor.
  * Use a [visitor profile](/help/main/c-target/c-audiences/c-target-rules/visitor-profile.md) instead.

* When using "starts/ends with" evaluators on strings containing commas, these strings are evaluated as an array of values, in which each value separated by a comma is evaluated. For example, the value `Accept-Language: en,zh;q=0.9,en-IN;q=0.8,zh-CN;q=0.7` for a header qualifies for conditions like:

  * starts with zh,
  * starts with en,
  * ends with 0.7,
  * ends with 0.8.

## Training video {#training-video}

+++ Creating audiences

This video includes information about using audience categories:

* Create audiences
* Define audience categories

>[!VIDEO](https://video.tv.adobe.com/v/17392)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-site-pages.md}}
