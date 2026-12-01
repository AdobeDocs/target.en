---
keywords: faq;frequently asked questions;analytics for target;a4t;provisioning;provisioning;adobe Experience Cloud
description: Find answers to questions that are frequently asked about provisioning Analytics for [!DNL Target] (A4T), which enables Analytics reporting for [!DNL Target] activities.
title: Initial provisioning - A4T FAQ
feature: Analytics for Target (A4T)
role: Admin, Developer
level: Intermediate
exl-id: 4b098444-3e5b-45e3-b635-1857c2c8d183
TQID: 'https://experienceleague.adobe.com/O2NhhiytLUaXarno3zH4DHi4EechHxUCMr8QifbEltw'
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
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
---
# Initial provisioning - A4T FAQ {#a4t-faq-initial-provisioning}

>[!BEGINSHADEBOX]

**On this page:** Learn how to set up a multi-page A4T activity, how to check that A4T is enabled, and how to resolve provisioning issues.

>[!ENDSHADEBOX]

This page answers frequently asked questions about provisioning [!DNL Adobe Analytics] as the reporting source for [!DNL Adobe Target] (A4T).

+++ Set up a multi-page A4T activity

A basic multi-page A4T use case is implemented as follows:

* Implement the JavaScript libraries for both [!DNL Target] and [!DNL Analytics] on the activity landing URL or page. Implementing both solutions stitches the [!DNL Target] data with the [!DNL Analytics] data for each visitor. This data remains in [!DNL Analytics] until it expires, with the default expiration set to 90 days.

* For the remaining pages of the site, where only the [!DNL Analytics] metrics are to be tracked, implement [!DNL Analytics]. It is not necessary to implement [!DNL Target] on those pages. The [!DNL Analytics] metrics captured across those pages are automatically stitched to the [!DNL Target] activity that the visitor initially qualified for, based on the [!DNL Target] information attached to that visitor from the landing page.

+++

+++ Check whether A4T is enabled on a Target account {#section_4437D284448F4313BF953D4B6EDBACA6}

Before a report suite can be selected when an [!DNL Analytics] activity is defined, both an [!DNL Analytics] user account and a [!DNL Target] user account are required. The user accounts must be configured as described in [Permissions for A4T](/help/main/c-integrating-target-with-mac/a4t/account-reqs.md#a4t-permissions).

After the user is a member of one or more [!DNL Experience Cloud] groups that have access to [!DNL Analytics] and [!DNL Target], and has access to all report suites, the option to create an A/B test that uses [!DNL Analytics] should appear under **[!UICONTROL Create Activity]**.

If provisioning issues occur, check whether A4T is provisioned correctly.

+++

+++ Report suites do not load, Analytics options or A4T reports are missing, or Target reports are empty

The following issues have the same root cause:

* The report suites do not load.
* The [!DNL Analytics] options do not appear in [!DNL Target].
* The A4T reports do not appear in [!DNL Analytics].
* The reports in [!DNL Target] are empty.

Check the following when any of these issues occurs:

* Make sure that the [!DNL Analytics] and [!DNL Target] accounts are linked in the [!DNL Experience Cloud].
* Some customers use multiple [!DNL Analytics] company logins in the same [!DNL Experience Cloud] company. With multiple logins, make sure that the last [!DNL Analytics] company logged in to is the one that is tied to the [!DNL Target] account for the integration.
* After several hours of being logged in to the [!DNL Experience Cloud], the [!DNL Analytics] session can sometimes expire. Log out and log back in to try again.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-initial-provisioning.md}}
