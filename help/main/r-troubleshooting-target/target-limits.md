---
keywords: character limit;mbox parameters;batch delivery api;profile parameters;limits;built in profiles;maximum;limit;constraint;character;best practice;orderid;orderTotal;mbox3rdPartyID;category;categoryID;troubleshooting
description: View a list of character limits and other limits that affect activities and other elements in [!DNL Adobe Target].
title: What are the various character, size, and other limits in [!DNL Adobe Target]?
feature: Troubleshooting
role: Admin, Developer
level: Intermediate
mini-toc-levels: 3
exl-id: b318ab16-1382-4f3a-8764-064adf384d6b
TQID: 'https://experienceleague.adobe.com/C9NXf7sgqNPwX-vH5VmU-GhJApj-tHzQcf7t7w-P8i4'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: b1d5cd6a-4ed3-43f6-9a52-2721acea1129
    internal-label: Troubleshooting
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
---

# Limits {#target-limits}

>[!BEGINSHADEBOX]

**On this page:** Find the character limits and other limits (offer size, audiences, profiles, values, parameters, and so on) that affect activities and other elements in [!DNL Adobe Target], grouped by area.

>[!ENDSHADEBOX]

Knowing the limits of [!DNL Adobe Target] helps you design activities, audiences, and implementations that perform as expected. In the tables, the **Type** column shows whether a limit is hard or recommended.

>[!NOTE]
>
>The limits listed on this page are hard limits unless they are specified as recommended.
>
>When a recommended limit is approached or exceeded, performance can slow. Slow interface load times can also be caused by a very complex activity, such as many audiences, targets, and experiences all in one activity.
>
>Review highly complex activities with [!DNL Adobe] Consulting and test them in a limited environment before releasing them to production.

## Activities and experiences

| Item | Limit | Type | Details |
|---|---|---|---|
| Activity names | 250 characters | Hard | |
| Active live activities per account | 10,000 | Recommended | |
| Active saved (and not ended) activities per account | 10,000 | Recommended | |
| Experience names | 50 characters | Hard | |
| Experiences per **[!UICONTROL Experience Targeting]** (XT), **[!UICONTROL A/B Test]**, **[!UICONTROL Multivariate Test]** (MVT), and **[!UICONTROL Auto-Target]** activity | 2,000 | Hard | |
| Experiences per Automated Personalization (AP) activity | 30,000 | Hard | |
| Modifications per experience | 50 | Hard | Applies to any activity. |
| Success metrics per activity | 200 | Hard | |

## Audiences, targeting, and reporting

| Item | Limit | Type | Details |
|---|---|---|---|
| Audience names | 255 characters | Hard | |
| Reusable audiences per account | 20,000 | Recommended | |
| Audiences per mbox, metric, or experience | 50 | Hard | |
| Reporting audiences/segments per activity | 50 | Hard | |
| Target condition values | 1,000 | Recommended | The number of line-separated values in the targeting text area, for example entering 1,000 zip codes into a zip code target. |

### Targeting rules {#targeting-rules}

| Item | Limit | Type |
|---|---|---|
| Characters per targeting rule value | 2,500 | Recommended |
| Unique values per audience across targeting rules | 50,000 | Recommended |
| Unique targeting rule values per activity | 100,000 | Recommended |

## Mboxes and parameters

| Item | Limit | Type |
|---|---|---|
| In-mbox profile names | 128 characters | Hard |
| mbox request URLs | 2,083 characters | Hard |
| mbox3rdPartyId parameter | 256 characters | Hard |

### mbox names {#mbox-names}

The limit for mbox names is 250 characters (hard limit).

For [!DNL Delivery API] (at.js 2.*x*), Batch mbox V2, and [!DNL Adobe Experience Platform Web SDK] (alloy.js) integrations, mbox names *can* contain alphanumeric characters (A-Z, a-z, 0-9) and any of the following characters:

```
- , . _ / = ` : ; & ! @ # $ % ^ & * ( ) _ + | ? ~ [ ] { }
```

For at.js 1.*x* integrations, mbox names *cannot* contain any of the following characters:

```
' " %22 %27 < > %3C %3E 
```

### In-mbox profile attribute value {#in-mbox}

The limit for in-mbox profile attribute values is 256 characters (hard limit).

Values with more than 256 characters are truncated when using at.js 1.*x*. When using at.js 2.*x* or the [!DNL Adobe Experience Platform Web SDK], sending values with more than 256 characters returns an error message. Values are not automatically truncated.

### mbox parameters {#mbox-parameters}

The following limits apply to mbox parameters (hard limits).

+++ For standard mbox calls

| Parameter type | Limit |
|---|---|
| mbox parameters | 500 per mbox |
| Profile parameters | 500 per mbox |
| Other parameters (URL, referring URL, and so on) | 50 per mbox for each other parameter type |

These limits apply unless the request is shortened due to web browser limitations.

+++

+++ For the Batch Delivery API

For the Batch Delivery API, the following limits apply:

| Request | Limit |
|---|---|
| Batch Delivery API | 50 mboxes per batch request |
| Batch Delivery API in the Mobile Services SDK | 50 mbox parameters, 50 profile parameters, and 50 for each other parameter type |

The limits of the Mobile Services SDK are limitations of the API itself, so it is not possible to send a request that contains more than these numbers. If a request exceeds these limits, the API returns the following error message:

"The number of mboxParameters cannot exceed 50."
+++

+++ For the **Batch mbox v2** and **Delivery API** endpoints

The following limits are set for the **Batch mbox v2** and **Delivery API** endpoints (the limits are identical for both):

| Parameter | Limit |
|---|---|
| mbox parameters | 100 |
| mbox parameter name | Maximum length of 128 |
| mbox parameter value | Cannot be null. Limit of 5000. |
| Profile parameters | 50 |
| Profile parameter name | Maximum length of 128 |
| Profile parameter value | Cannot be null. Maximum length of 256. |

+++

### sessionID

The session ID can be any printable string except a space, question mark ( ? ), curly braces ( { } ), or a forward slash ( / ). The length must be between 1 and 128 characters.

## Content delivery and API calls

### Target API calls

The limit is 50 calls per minute for the Admin, Reporting, and bulk profile update APIs (hard limit). This limit does not apply to the Delivery and single profile update APIs.

If you make more than 50 API calls per minute, [!DNL Target] returns a "503 HTTP status" error message.

### Content delivery {#content-delivery}

| Item | Limit | Type |
|---|---|---|
| Concurrent [!DNL Target] content delivery requests per user session | 100 | Hard |
| mboxes per [!DNL Target] content delivery batch mbox request | 50 | Hard |
| HTTP POST body size for [!DNL Target] content delivery requests | 60 MB | Hard |
| Notifications per [!DNL Target] delivery batch request | 50 | Recommended |

#### Concurrent requests

If more than 100 concurrent [!DNL Target] content delivery requests are sent for a given user session, all subsequent requests for that user session are blocked. Two or more requests are considered to be concurrent if they are all sent to the [!DNL Target] server before the response is received for any of them. [!DNL Target] processes concurrent requests for the same session sequentially.

The error behavior depends on the integration:

| Integration | Error behavior |
|---|---|
| Delivery API and Batch Mbox v2 | Error code: HTTP 420 Too Many Requests<br>Error message: "Too many requests with same session ID" |
| Legacy mbox API | Default content with comment "Too many requests with same session ID" |
| at.js | Default content displayed |

#### Batch mbox requests

Exceeding 50 mboxes per [!DNL Target] content delivery batch mbox request results in a response error code `HTTP 400` with error message `size must be between 0 and 50`.

Batch mbox requests are processed sequentially, increasing the overall response time with each iteration. The more mboxes on the batch request, the more response latency can be expected, and therefore the more potential for timeouts. If experience rendering is blocked on these high latency batch requests, the latency could result in a degraded user experience as users wait for experiences to render.

#### Request body size

Exceeding 60 MB on the HTTP POST body size of a [!DNL Target] content delivery request results in a response error code `HTTP 413 Request Entity Too Large`.

#### Batch notifications

Exceeding 50 notifications per [!DNL Target] delivery batch request likely results in increased response latency and timeouts.

Batch notification requests are processed sequentially, increasing the overall response time with each iteration. The more notifications on the batch request, the more response latency can be expected, and therefore the more potential for timeouts. Some additional latency on batch notification requests might be acceptable for some customers, but be aware that timeouts and any subsequent retries could cause even more latency.

## Offers

| Item | Limit | Type | Details |
|---|---|---|---|
| Offer names | 250 characters | Hard | |
| Number of offers | 150,000 total offers | Hard | Activity sync errors occur if the limit of 150,000 offers is exceeded. |

### Offer size {#offer-size}

The following size limits apply to offers (hard limits):

* 1024 KB for HTML offers.
* 1024 KB (for each experience) for visual offers from the UI.
* 1024 KB from the API.

If you are using a global mbox, the limit is for the whole set of content returned for the page. Limiting offer size improves page load times. If the limit is exceeded, the following message appears:

"The content for the experience is too large to deliver. Please modify the experience to affect less page code."

## Profiles and scripts

| Item | Limit | Type | Details |
|---|---|---|---|
| Active profile scripts (those that are enabled) | 300 | Recommended | |
| Total profile scripts per account | 2,000 | Recommended | |
| Script profile input box in the [!DNL Target] UI | 2,000 characters | Recommended | The limit depends on the size of the encoded string, which could be much longer than the raw string. If the string is too large, it fails before it gets to [!DNL Adobe Target]. |
| Script profile names | 50 characters | Hard | |
| Script profile values | 2,048 characters | Hard | See the following section. |

Profile scripts can execute a limited number of instructions. For more information on limiting profile script complexity, see [Best practices](/help/main/c-target/c-visitor-profile/profile-parameters.md#best).

### Script profile values

For performance reasons, a return value that is no longer than 256 characters is recommended.

* For a string return value, if the size of the return value exceeds 2,048 characters, the script is disabled by the system.
* For an array return value, if the size of the concatenated values of the array exceeds 2,048 characters, the script is disabled by the system.

## Recommendations

| Item | Limit | Type | Details |
|---|---|---|---|
| categoryId parameter | 256 characters | Hard | |
| orderId parameter | 120 characters | Recommended | |
| orderTotal parameter | 120 characters | Recommended | |
| productPurchasedId parameter | 50 characters per comma-separated value and 250 characters in total | Hard | Individual values longer than 50 characters are truncated by the system. Total lengths above 250 characters result in a 400 error. |

### Number of entities

| Item | Limit | Type | Details |
|---|---|---|---|
| Entities referenced in a design, either hardcoded or through loops | 99 | Maximum | |
| Catalog size for best performance | Fewer than one million items per environment and fewer than ten million items across all environments | Recommended | |
| Catalog size | Ten million items per environment and 100 million items across all environments | Maximum | If you have between one million and ten million items per environment, performance of the **[!UICONTROL Catalog Search]** UI is impacted. [!DNL Target Recommendations], however, continues to produce and deliver recommendations. |

### Entity custom attributes

The maximum number of custom entity attributes is 100. The maximum length depends on the type of attribute and on the language.

| Attribute type | Limit |
|---|---|
| Single-value | 15,000 characters for one-byte and two-byte UTF-8 encoded languages such as English and other Latin-script alphabets<br>10,000 characters for three-byte UTF-8 encoded languages such as Chinese, Japanese, and Korean |
| Multi-value | 500 values, with 100 characters per value |

The total number of characters across all values of a multi-value attribute must conform to the limits for the maximum length of single-value entity custom attributes.

### entity.id

| Implementation | Limit |
|---|---|
| Implementations that require capturing purchase information | 50 characters |
| Implementations that require view-based algorithms only | 1,000 characters |

The limit of 50 characters is enforced because the `productPurchasedId` mbox parameter captures the entity.ids, which limits the character count to 50.

View-based algorithms include view/view, most viewed, recently viewed, and so on.

### excludedIds {#excludedid}

The limit is 5 KB for POST requests and 2,083 characters minus the length of the URL for GET requests.

For GET requests, although the limit on the back end is 5 KB, Microsoft Internet Explorer limits the URL to 2,083 characters, so the realistic limit is 2,083 characters minus the current length of the URL.

## Customer attributes and properties

| Item | Limit | Type | Details |
|---|---|---|---|
| Customer attribute names | 250 characters | Hard | Through feed or API. |
| Customer attribute alias ID | 50 characters | Hard | |
| Maximum file size for each customer attribute upload using the HTTP method | 100 MB | Hard | |
| Maximum file size for each customer attribute upload using the FTP method | 4 GB | Hard | |
| Customer attributes allowed to subscribe | 5 for [!DNL Target Standard] and 200 for [!DNL Target Premium] | Hard | |
| Properties | 5,000 | Recommended | |

{{$include /help/_includes/do-not-localize/r-troubleshooting-target/ai-augmented-target-limits.md}}
