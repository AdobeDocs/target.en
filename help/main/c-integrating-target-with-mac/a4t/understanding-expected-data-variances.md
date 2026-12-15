---
keywords: data variances;analytics;differences;variance;a4t;analytics for target;analytics as the reporting source;discrepancies;discrepancy
description: Learn about the expected data variances between Adobe [!DNL Target] and Analytics when not using Analytics for [!DNL Target] (A4T), which eliminates data variance altogether.
title: Expected data variances between Target and Analytics
feature: Analytics for Target (A4T)
role: User
level: Intermediate
exl-id: 9e63f309-8ec1-4ed5-a1f9-6c3098a7b8f6
TQID: 'https://experienceleague.adobe.com/ElzOVANCbFvKaQX5D9-gyhWTjAA1rRU1BZZj-tkpdQg'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
---
# Expected data variances between [!DNL Target] and [!DNL Analytics] {#expected-data-variances}

>[!BEGINSHADEBOX]

**On this page:** Learn about the data variances that are expected between [!DNL Adobe Target] and [!DNL Adobe Analytics] when [!DNL Analytics] is used and is not used as the reporting source (A4T).

>[!ENDSHADEBOX]

Data variances between [!DNL Target] and [!DNL Analytics] are expected when Analytics is *not* used as the reporting source. A4T significantly reduces data variance.

## Expected data variance when using A4T {#expected-using-a4t}

With A4T, both [!DNL Analytics] and [!DNL Target] reporting of activities use [!DNL Analytics] data exclusively, so there is little variance between the solutions in [!DNL Target] activity reports. In some circumstances, however, customers compare [!DNL Target] data to [!DNL Analytics] data outside the scope of the A4T integration and, thus, experience the variance issues described in this section.

A4T allows for the possibility that a [!DNL Target] hit (top of page) occurs, but no [!DNL Analytics] hit (bottom of page) occurs. For example, a visitor loads the page, but closes the browser before the [!DNL Analytics] call is triggered. In these cases, A4T excludes the [!DNL Target] hit from the data. Allowing [!DNL Target] hits (again, top of page) to count as [!DNL Analytics] hits in the absence of an actual [!DNL Analytics] call creates inconsistencies with the data set in [!DNL Analytics] (visitor inflation, and so forth).

If a redirect test is set up in [!DNL Target] to split traffic 50/50 (or 25/25/25/25, and so forth), user behavior might not be divided evenly. An uneven split means that one group of users failed to execute an [!DNL Analytics] call on the landing page more often than the other groups did. This failure to execute the [!DNL Analytics] call for one group caused the [!DNL Target] hit for that user to be excluded, creating the unevenness.

Adobe hopes to address this issue in the future as Adobe teams work toward A4T on the Adobe Experience Platform. Adobe teams are determining how to handle these different events occurring at different times on the page.

## Expected data variance when not using A4T {#expected-not-using-a4t}

When [!DNL Analytics] is not used as the reporting source, the expected variance depends on how the two systems count.

| Variance | Meaning |
|---|---|
| 15-20% | Normal, even with similar data sets. |
| 35-50% | Possible with systems that count differently. |
| Higher | Sometimes, variances can be even higher. |

Although actual data can vary significantly, trends are usually consistent. As long as the differences and trends remain consistent, the data remains valuable and useful. If the differences and trends are inconsistent, it could mean that something is set up incorrectly. In this case, contact the account representative for assistance.

[!DNL Analytics] uses a system based on visits and transactions, but [!DNL Target] uses visitor-based metrics. Whenever a visitor opens a page, it counts as a visit in [!DNL Analytics], but [!DNL Target] does not count the visit until the conditions set in the activity are met.

Reports in [!DNL Target] show performance based on the conversion mbox selected when the activity is defined. However, this conversion mbox data is not sent to [!DNL Analytics], which has its own conversion variables as defined by the [!DNL Analytics] tagging implementation. Where identical data is expected (for example, if the order confirmation page of a retailer contains both a conversion mbox and an [!DNL Analytics] purchase event), data can differ due to the placement of these tags. In general, trends in the reports of the two products are similar.

Expected data variances can be caused by both technical and business variances.

### Examples of technical variances {#section_C3B50ED2E2F9416FAC91437CF1A87369}

The following can cause data variances based on technical differences:

* [!DNL Target] visitors must allow cookies and JavaScript.
* 1st- and 3rd-party cookies are processed differently. As a result, data from these cookie types does not match.
* Relative location of tags on pages and "leakage" caused by visitors who exit the page before it fully loads.
* Time zone considerations.
* Differences in which devices can be counted.

### Examples of business variances {#section_2E1EB5E15BB64A1A80E4CDB1A5062AEE}

The following can cause data variances based on business differences:

* Differences between visitor and visit metrics.
* Targeting on activities excludes some visitors.
* A single mbox on multiple pages, counting visitors on each of those pages.
* Activity priorities can include some visitors and exclude others on a page.
* Visitors who have converted once can be counted again when they reenter the activity.
* [!DNL Analytics] counts all conversions for all visits and visitors, but [!DNL Target] counts conversions only for those visits and visitors that are included in the activity.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-understanding-expected-data-variances.md}}
