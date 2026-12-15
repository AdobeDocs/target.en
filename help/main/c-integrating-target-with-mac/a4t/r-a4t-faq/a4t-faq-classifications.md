---
keywords: faq;frequently asked questions;analytics for target;a4T;classifications;classification;classifications importer;post-tnt-action;event codes
description: Find answers to questions about classifications and using [!UICONTROL Analytics for Target] (A4T).
title: Classifications - A4T FAQ
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: 875f6c1c-1bda-40a9-96f2-d58c00d91d20
TQID: 'https://experienceleague.adobe.com/-BIklVbPaO9QGmnjN0eQdbLFXGA7c2sR-3s6OUli8BM'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
---
# Classifications - A4T FAQ {#a4t-faq-classifications}

>[!BEGINSHADEBOX]

**On this page:** Learn how to match the `post_tnt_action` value to an activity name by using the classifications of [!DNL Analytics] for [!DNL Target] (A4T).

>[!ENDSHADEBOX]

After the **[!UICONTROL Classifications Importer]** is used to download classifications, the `post_tnt_action` value can be matched with an activity name. This page explains how, and describes the format of the TNT string.

## Download the classifications

The classifications for the A4T/TNT string can be downloaded from the Admin Tools [Classification Importer](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/c-working-with-saint.html). The variable is called "TNT" in the export list. The downloaded data includes the friendly names for activities, experiences and so forth.

This lookup file is useful for customers who receive the clickstream data feed of [!DNL Adobe]. The file provides friendly names for the `post_tnt` and `post_tnt_action` columns.

## TNT string format {#tnt-string-format}

The format of the TNT string depends on the activity type.

| Activity type | Format |
|---|---|
| Standard **[!UICONTROL A/B Test]** and **[!UICONTROL Experience Targeting]** (XT) | `activityID:experienceID:targettype\|event` |
| **[!UICONTROL Auto-Allocate]** and **[!UICONTROL Auto-Target]** | `activityId:experienceId:targettype:algorithmId\|event` |

The `targettype` and `algorithmId` values are internal identifiers used by **[!UICONTROL Auto-Allocate]** and **[!UICONTROL Auto-Target]** activities.

The `event` value is one of the following:

| Event | Meaning |
|---|---|
| 0 | An experience entrance. |
| 1 | An experience visit. |
| 2 | An activity impression. |
| 3-32766 | An [!DNL Analytics] success metric ID. |
| 32767 | An activity conversion. |
| -1 or 65535 | The user is removed from the activity or experience. This situation often happens when the visitor converts. The visitor is released from the experience and is now available to qualify for any other experience. |

## Import the classification file

The classification file can be imported on a frequent basis from the UI by using a [browser import](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/browser-import.html?lang=en) or an [FTP import](https://experienceleague.adobe.com/docs/analytics/components/classifications/classifications-importer/import-file.html?lang=en). Engineering Services can also be engaged to obtain the file as a lookup table along with a clickstream data feed.

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-classifications.md}}
