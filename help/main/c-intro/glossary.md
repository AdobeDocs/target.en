---
description: Find the definitions of the terms used in Adobe [!DNL Target].
title: Glossary
feature: Overview
role: User
level: Beginner
exl-id: 7385844a-1472-409c-aca2-dd9f4bf95534
TQID: 'https://experienceleague.adobe.com/3NVue96KdaSn9GJq8xVn-3wijCZofXzQzV4NYn8uDPQ'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: b6f5758b-84f7-4943-8b05-1297a046943c
    internal-label: Experience target
  - id: e73b329c-f712-4a22-abe7-bfbf3be6d0f9
    internal-label: Multivariate test
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
  - id: f2d0aafb-18af-41a0-a32e-2788eafacc2b
    internal-label: Auto-allocate
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: e9001ce2-5245-4a8e-8601-dd958009072f
    internal-label: Web experience
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
---

# Glossary {#glossary}

>[!BEGINSHADEBOX]

**On this page:** Find the definitions of the terms used in [!DNL Adobe Target], listed alphabetically.

>[!ENDSHADEBOX]

This glossary defines the common terms used in [!DNL Target] activities, reporting, and implementation.

## A

* **A/B test:** Compares two or more versions of web site content to see which version best improves conversions during a pre-specified test period.
* **activities list:** A dashboard that displays a quick overview of activities.
* **activity:** Enables testing page designs and targeting content to specific audiences.
* **activity change log:** A record of who changed the activities and when the changes occurred.
* **activity collision:** Occurs when multiple activities are set up to deliver content to the same page. When a collision occurs, the page might not show the expected content.
* **activity URL:** The default URL used for an activity.
* **AdBox:** Useful for testing marketing from sites that do not have an mbox, such as affiliates.
* **at.js:** A [!DNL Target] implementation library designed for both typical web implementations and single-page applications. The [!DNL at.js] library replaces [!DNL mbox.js] for [!DNL Target] implementations.
* **audience:** A group of similar activity entrants who see a targeted activity, that is, a group of people with the same characteristics, such as a new visitor, a returning visitor, or visitors from the Midwest. The audience feature targets different content and experiences to specific audiences to optimize digital marketing by displaying the right messages to the right people at the right time. If a visitor is identified as part of a target audience, [!DNL Target] determines which experience to display, based on the criteria defined during activity creation.
* **Auto-Allocate:** Identifies a winner among two or more experiences and automatically reallocates more traffic to the winner to increase conversions while the test continues to run and learn.
* **Auto-Target:** Uses advanced machine learning to identify multiple high-performing, marketer-defined experiences. It serves the most tailored experience to each visitor, based on the individual customer profile and the behavior of previous visitors with similar profiles, to personalize content and drive conversions.
* **automated personalization:** Automated Personalization (AP) combines offers or messages and uses advanced machine learning to match different variations to each visitor, based on the individual customer profile, to personalize content and drive conversions.

## B

* **behavioral ads:** Tests and tracks visits to ads and other offsite content. Behavioral ads can also identify the same user on and off the site and deliver a consistent experience throughout the web experience of that user.

## C

* **campaign:** Same as *activity*.
* **capture score:** An engagement metric that calculates an aggregated score based on the value assigned to the pages visited on the site, from the point the visitor first sees the first display mbox of the activity.
* **catalog:** The entire set of products or content that are eligible to be recommended.
* **category affinity:** Automatically captures the categories a user visits and calculates the affinity of the user for each category so that it can be targeted and segmented on. This ensures that content is targeted to the visitors who are most likely to act on that information.
* **collection:** A subset of products or content that are eligible to be recommended.
* **combination:** The content variations created when multiple content options are tested in multiple locations in a multivariate test. For example, when three locations each have three content options, there are 27 possible combinations (3x3x3). A visitor to the site sees one combination, also referred to as an experience.
* **content:** The text or image comprising a test variation within a location. In a multivariate test, a number of content options within multiple locations are compared. In MVT methodology, the content is sometimes referred to as a *level*.
* **conversion mbox:** Logs the results of a test or activity, such as registrations, orders, or sales. Typically, a conversion mbox displays nothing and only listens. Common locations for the conversion mbox are a registration completion page, an order thank you page, or a click-through. A global mbox can also be used to calculate conversion metrics.
* **criteria:** Rules that determine which products or content to recommend. Criteria can be based on popular trends, the current and past behaviors of a visitor, or similar products and content.

## D

* **DAM:** Digital Asset Manager. The library containing items to be used as content in [!DNL Target].
* **default content:** Displays if the visitor does not meet the requirements of the test, or if default content is used as a control in the test.
* **design:** Template-enabled HTML that displays the recommended items on the web page. A design defines the appearance of the recommendations in a Recommendations activity.
* **duration:** The length of time that an activity runs, from the start date and time to the end date and time.
* **dynamic content:** Content that can be part of any type of test or activity. No additional programming is required, and the session of the visitor on the domain is preserved.
* **dynamic mbox:** Enables Rich Internet Applications (RIAs) to manipulate HTML after the page has already loaded, by using technologies such as DHTML and AJAX.
* **dynamic offer:** Uses dynamic page technology to pass values to the offer.

## E

* **engagement:** The measurement of the interest of a visitor in a site, measured by time on site, clicks, conversions, and other engagement metrics.
* **Enhanced Experience Composer:** An extension of the **[!UICONTROL Visual Experience Composer]** that helps edit an experience for an iframe-busting site or for pages that do not yet include the [!DNL Target] implementation. When a page does not open in the **[!UICONTROL Visual Experience Composer]**, try the **[!UICONTROL Enhanced Experience Composer]**.
* **enterprise user permissions:** A means of formally administering enterprise-wide user access to [!DNL Target]. Add users to [!DNL Target], assign permissions based on their roles, and create workspaces for teams based on different departments, global locations, channels, and other logical groupings. Users can be assigned the roles of Observer, Editor, or Approver.
* **entity attributes:** Custom parameters used to pass product or content information to Recommendations.
* **entrant:** A visitor who meets the criteria to enter an activity.
* **environment:** Hosts are bundled into environments for ease of management. The preset host groups are Production, Staging, and Development. New host groups can be added, and the existing host groups can be renamed.
* **experience:** An offer, image, text, button, video, combination of these elements on a page, an entire web page, or a set of pages that perhaps form a purchase funnel or some other logical sequence of pages. It can also be the response of a voice assistant, a customer service script, or even a personalized flavor from a drink machine. Experiences are tested or personalized in [!DNL Target] activities.
* **Experience Targeting:** Experience Targeting (XT) delivers content to a specific audience based on a set of marketer-defined rules and criteria.

## F

* **feed:** Provides methods to get product or content information into the recommendations.
* **flow diagram:** The visual representation of an activity in [!DNL Target Standard].
* **Form-Based Experience Composer:** A non-visual experience and offer creation interface that is useful for creating experiences in A/B tests, Experience Targeting, Automated Personalization, and Recommendations activities when the Visual Experience Composer is not available or practical to use. For example, the form-based composer can create experiences and offers for delivery in emails, kiosks, and voice assistants.

## G

* **geo location parameter:** Allows targeting activities and experiences based on the geography of the visitors. Also known as *geo targeting parameter*.
* **goal:** The conversion or result that signals a successful activity. It is best practice never to run a test without having a goal to improve in some specific way.

## H

* **host:** Any web server (or web domain) from which content is served during any stage of a project.
* **host group:** See *environment*. Host groups are called "environments" in [!DNL Target Standard] and [!DNL Target Premium].

## I

* **in-mbox profile parameter:** A visitor-specific parameter passed from the mbox to the cookie of the visitor. Returning visitor is an example of an in-mbox profile parameter.

## L

* **landing page activity:** Uses targeting to display different landing page content for different visits. Otherwise, the landing page shows the same content for each visit. A landing page activity compares different versions of the page to show which version produces more successful results. In [!DNL Target Standard], replaced by *Experience Targeting*.
* **location:** A specific content area on a page, often contained by a single DOM element. In MVT methodology, a location is sometimes referred to as a *factor*. A full-factorial multivariate test compares all possible combinations of offers in the locations.

## M

* **mbox:** "Marketing box," the location on a web page where content is displayed and visitor behavior is recorded. Some mboxes do not display anything. They might track the progress of a visitor through the web site, or whether the visitor completes a specific success metric, such as adding an item to the shopping cart or completing a purchase. One such type of mbox is a *conversion mbox*.
* **mbox.js:** A [!DNL Target] JavaScript implementation library that has been deprecated.
* **mbox parameter:** Passed in the page, not the URL. Parameters pass data from a database, track sales data, or run Adobe Recommendations. Also known as *page parameter*.
* **multivariate test:** Multivariate Testing (MVT) compares combinations of offers in elements on a page to determine which combination performs the best for a specific audience, and identifies which element most affects the success of the activity.

## N

* **New Visitor:** A visitor is included in the New Visitors segment if one of the following conditions is met:

  * It is the first time the visitor visits the site.
  * It is the first time the visitor visits the site since clearing cookies.
  * It is the first time the visitor visits the site since the [visitor profile lifetime](/help/main/c-target/c-visitor-profile/visitor-profile-lifetime.md) expired.

  For more information, see [How are the New Visitors and Returning Visitors metrics counted?](/help/main/c-reports/reporting-frequently-asked-questions.md#methodology) Contrast with *Returning Visitor*.

## O

* **objective:** An activity field that describes what the activity is meant to teach.
* **offer:** The content displayed within an mbox during activities and tests. An experience determines which offer displays when particular conditions are met.
* **opt-out link:** Enables visitors to opt out of all tracking and content delivery.

## P

* **page count:** An engagement metric that measures the number of pages seen in a visit, from the point the visitor first sees the first display mbox of the activity.
* **page view:** A single view of a mobile or browser application, email, or web page of an internet site, including application screen views, application screen states, mobile web pages, and social network pages. Page views occur each time a web page is loaded or refreshed, an application is loaded, targeted content renders or is generated, or an email is opened or viewed.
* **priority:** Used when multiple activities are assigned to the same location with the same audience. When two or more activities are assigned to the location, the activity with the highest priority displays.

## R

* **recipe:** Deprecated term defining the content that displays in a location. See *experience*.
* **redirector:** Redirects a visitor to a different web page. A redirector is used similarly to an mbox in tests to track clicks from display ads to the site, vary display ad destinations, and similar tasks.
* **referring URL parameter:** Passes values to the mbox of the destination page as referring URL parameters and values. These can be used to target on the origin of the visitor, for example.
* **remote offer:** Hosts content outside of [!DNL Target] that [!DNL Target] references and delivers to the websites of users. This content might be in a content management or other system, either for ease of use or for security reasons.
* **reports:** Provide information about the progress and results of activities that helps make decisions based on data. Report data can help decide when to end a test, show which experience or offer is the winner, and provide the insights needed to determine next actions.
* **Returning Visitor:** A visitor is included in the Returning Visitors segment if the visitor previously visited the site, left for at least 30 minutes, and returned to the site again with the same cookies. As long as a visitor returns within the profile lifetime, the visitor is a returning visitor.

  For more information, see [How are the New Visitors and Returning Visitors metrics counted?](/help/main/c-reports/reporting-frequently-asked-questions.md#methodology) Contrast with *New Visitor*.
* **role:** A group of users with a specific set of privileges.

## S

* **script profile parameter:** Similar to an in-mbox profile parameter, but defined with JavaScript that runs on the [!DNL Target] backend, rather than in the browser.
* **segment:** A specified set of criteria used for targeting an activity. Only visitors who meet the criteria see the content of an activity targeted to that segment. Some segments are reusable across multiple activities and others are specific to an activity.
* **segment filter:** A report filter used to display reports related to a specific segment.
* **single-page application:** A single-page application (SPA) is a web application or web site that fits on a single web page to provide a more fluid user experience, similar to a desktop application.
* **success metrics:** The parameters used to measure the success of an activity. Success metrics include key business measures that determine the success of a given experience or offer in a [!DNL Target] activity. For example, they can show whether a new offer, or adding an item to a shopping cart, increases revenue per visitor. Success metrics can be useful for discovering issues with registration, ordering, or purchase funnels, and also with visitor or customer engagement.

## T

* **test:** An activity that compares two or more experiences against the specified success metrics, so that the experience most likely to provide the desired results can be chosen.
* **time on site:** An engagement type that represents the time spent in the visit (in seconds), from the point the visitor sees the first display mbox of the activity to the load of the final page in a session with an mbox.

## U

* **URL parameters:** All referring page and page URL variables are automatically passed to an mbox whenever any visitor views the page with the mbox. These URL variables are then available through display targeting or segment filters in reports.

## V

* **visit:** Sometimes called a session. A visit ends after 30 minutes of inactivity, meaning at least 30 minutes have passed between server requests to [!DNL Target].
* **visitor:** Any person who accesses the site. A visitor is evaluated against the activity criteria to determine whether the visitor is included in an activity. See *entrant*.
* **Visual Experience Composer:** In [!DNL Target Standard], a WYSIWYG user interface for creating and testing personalized experiences and offers in the context of the site. Experiences and offers for [!DNL Target] activities are created by dragging and dropping, swapping, and modifying the layout and content of a web page (or offer).

## W

* **winning experience:** The best performing experience in a test.

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-glossary.md}}
