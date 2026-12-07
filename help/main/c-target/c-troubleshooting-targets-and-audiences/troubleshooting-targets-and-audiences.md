---
keywords: troubleshooting;frequently asked questions;FAQ;FAQs;targets;audiences
description: View frequently asked questions (FAQs) about experience targeting and audiences used in Adobe [!DNL Target] activities.
title: Where Can I Find Questions and Answers about Targets and Audiences?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: f829bd4a-852a-4eb1-85d1-89e74c14b37e
TQID: https://experienceleague.adobe.com/WI8A9wqYpjiCCUABg5cBxJ92WwFLYN7qM-0DeYkrxOk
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
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
---
# Targets and audiences FAQ {#targets-audiences-faq}

>[!BEGINSHADEBOX]

**On this page:** Find answers to frequently asked questions about experience targeting and audiences in [!DNL Adobe Target].

>[!ENDSHADEBOX]

The following questions are frequently asked about experience targeting and audiences, and about how [!DNL Target] evaluates the values used to target them.

## Evaluate URLs and values {#evaluate}

+++ How does [!DNL Target] evaluate URLs in targeting?

[!DNL Target] evaluates URLs differently depending on whether audience URL targeting is used while creating an activity or URL targeting is used while creating an audience.

Consider the following URL:

`http://www.example.com/path1/path2/path3?queryStringParam1=test123&queryStringParam2=test7`

**Audience URL targeting**

To apply audience URL targeting, while creating an activity, on the **[!UICONTROL Experiences]** page (step one of the three-step guided workflow), click the **[!UICONTROL Configure]** icon ( ![Configure icon](/help/main/assets/icons/Setting.svg) ), click **[!UICONTROL Page Delivery]**, then specify the desired URL.

![Page Delivery URL](/help/main/c-target/c-troubleshooting-targets-and-audiences/assets/activity-url.png)

Audience URL targeting looks for an exact URL match. If the URL matches, [!DNL Target] does not consider further logic. In the above URL, if the activity is set to fire on `www.example.com`, the URL matches for the following URLs because audience URL targeting is query agnostic:

* `www.example.com?query=something`
* `www.example.com?query=anything`
* `www.example.com?query=nothing&qa=true&stuff=random&product=shoes&height=superTall`

Beyond audience targeting on the URL, specific values that can be in the query can also be specified.

Audience URL targeting and URL targeting added via **[!UICONTROL Template Rules]** evaluate as URL targeting (see URL targeting below).

**URL targeting**

To apply URL targeting, while creating an audience, drag **[!UICONTROL Site Pages]** and drop it into the **[!UICONTROL Create Audiences]** pane, click **[!UICONTROL Site Pages]**, select an option from the first drop-down list (**[!UICONTROL Current Page]**, **[!UICONTROL Previous Page]** or **[!UICONTROL Landing Page]**), select **[!UICONTROL URL]** from the second drop-down list, specify an evaluator, then specify the desired URL.

![Site Pages > Current Page > URL](/help/main/c-target/c-troubleshooting-targets-and-audiences/assets/site-url.png)

URL targeting transforms the URL into a set of rules to evaluate:

* URL = `example.com/path1/path2/path3?queryStringParam1=test123&queryStringParam2=test7`
* Domain = `example.com`
* Path = `path1/path2/path3`
* Query = `queryStringParam1=test123&queryStringParam2=test7`

+++

+++ When creating complex URL strings, does [!DNL Target] evaluate the entire URL?

If the same parameter name is used more than once in a URL string, HTTP considers the first parameter name and ignores subsequent parameters with the same name.

For example, in the following URL string:

`https://www.adobe.com/SearchResults.aspx?sc=BM&fi=1&fr=1&ps=0&av=0&Category=C0010438&Category=C000047`

the first instance of the `Category` parameter is evaluated and the second `Category` parameter is ignored.

Best practice is to have multiple values associated with a single category, as shown below:

`https://www.adobe.com/SearchResults.aspx?sc=BM&fi=1&fr=1&ps=0&av=0&Category=C0010438,C000047`

+++

+++ How does [!DNL Target] compare strings that represent numbers?

Strings that represent numbers (floating point numbers are supported as well) are compared as numbers. If the left and the right part of the equals expressions can be parsed to a number, the two parts are compared as numbers, not as strings.

For example:

|Value|Targeting Criteria|Result|
| --- | --- | --- |
|1.0|equals 1|true|
|1|equalsIgnoreCase 1.0|true|
|1.230|equals 1|true|
|1.500|equals 1.5|true|
|1.200|is less than 2|true|
|2|is greater than 3.0|false|
|045|equals 45|true|

Numbers written in scientific notation are always compared as strings. For example, "4e-2" only equals "4e-2". It does *not* equal "0.04".

+++

## Audiences and profiles {#audiences-profiles}

+++ When building audiences, why are pre-built audiences under [!DNL Target] Library found under other categories?

The pre-built audiences in the Target Library category are legacy audiences and exist in other categories. As an example, the legacy Target Library > New Visitors audience has an updated counterpart: Visitor Profile > New Visitor.

Best practice is to use the newer audiences, because they have improved performance. Some customers might be using legacy, pre-built audiences, so they have not been removed from the [!DNL Target] interface.

+++

+++ Why do names for the same audience in [!DNL Target], Adobe Audience Manager (AAM) and the Audience Library in core services differ?

Audience names in [!DNL Target] are unique. In [!DNL AAM] and the [!DNL Audience Library], however, the same name can be used for multiple audiences (if they are in different folders). When [!DNL Target] encounters an audience name that corresponds to an [!DNL AAM] or [!DNL Audience Library] audience, [!DNL Target] appends "#&lt;number&gt;" to the name.

For example, the following audiences might be seen: "PC Users" (in [!DNL AAM]) and "PC Users #1" (in [!DNL Target]).

+++

+++ Why can I not rename an audience?

Some [!DNL Target] audiences are predefined, such as "New Visitors" and "Returning Visitors." These predefined audiences cannot be renamed by users.

+++

+++ Why are all profile parameters not showing in the [!DNL Target] user interface?

[!DNL Target] has a limit of 50 unique profile attributes per mbox call. If more than 50 profile attributes must be passed to [!DNL Target], pass them using the **[!UICONTROL Profile Update]** API method. For more information, see [Profile Update](https://developers.adobetarget.com/api/#authentication-tokens).

+++

+++ Why are changes made to audiences created via API not reflected in the [!DNL Target] UI?

Unlike offers and profile scripts, changes made by API to audiences created via [!DNL Target Standard] are not currently synced back to the [!DNL Target] UI.

+++

## Experiences and traffic {#experiences-traffic}

+++ How do I know how traffic will be split between audiences?

By default, traffic is split evenly between experiences. However, percentage targets can be specified for each experience. In this case, a random number is generated and that number is used to choose the experience to display. The resulting percentages might not exactly match the specified targets, but more traffic means that the experiences are split closer to the target goals.

+++

+++ Which experience displays if a user qualifies for an activity that contains multiple experiences with multiple qualifying audiences?

The user qualifies for the first experience/audience that displays on the **[!UICONTROL Target]** page of the activity.

For example, assume that the experience/audience lists Windows as Experience A, iOS as Experience B, and California as Experience C. A user from California using a Windows device qualifies for both Experience A (Windows audience) and Experience C (California audience). This user is shown Experience A because it displays in the list above Experience C on the **[!UICONTROL Target]** page.

+++

+++ Why are visitors seeing experiences for an AP activity that they should not see?

Automated Personalization activities are evaluated once per session. If there were active sessions that have qualified for a particular experience and new offers have since been added to it, users see the new content along with the previously shown offers. Users who previously qualified for those experiences still see them for the duration of the session. To evaluate this at every single page visit, change to the Experience Targeting (XT) activity type.

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-troubleshooting-targets-and-audiences-troubleshooting-targets-and-audiences.md}}
