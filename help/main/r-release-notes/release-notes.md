---
keywords: release notes;new features;releases;updates;update;release;enhancement;enhancements;fixes;bug fixes;updates;current updates
description: Learn about the new features, enhancements, and fixes included in the current release of [!DNL Adobe Target], including SDKs, APIs, and JavaScript libraries.
landing-page-description: Learn about the new features, enhancements, and fixes included in the current release of [!DNL Adobe Target].
short-description: Learn about the new features, enhancements, and fixes included in the current release of [!DNL Target].
title: What Is Included in the Current Release?
feature: Release Notes
exl-id: 3ffead4f-113c-4153-b0b1-fc2aff710063
TQID: 'https://experienceleague.adobe.com/-Unx6cVsw3wch2LJgPtvBYPe-10rdpiJ4v9F7tMSP08'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: c5abb976-5170-45d6-bcac-66d15d10a4d4
    internal-label: Release notes
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# [!DNL Target] release notes (current)

Explore the latest features, enhancements, and fixes in [!DNL Adobe Target]. These release notes also cover updates to [!DNL Target] APIs, SDKs, the [!DNL Adobe Experience Platform Web SDK], at.js, and other platform components when applicable.

>[!BEGINSHADEBOX]

**Latest release: [!DNL Target Standard/Premium] 26.10.2 (October 15, 2026)**

<!-- Hero image placeholder: add a banner or product screenshot here, for example ![Target latest release](assets/do-not-localize/rn-hero.png) -->

[!DNL Target] is now supported in the [!DNL Safari] browser, and this release resolves issues in activities, recommendations, and reports.

[!BADGE New]{type=Positive} 1 new capability&nbsp;&nbsp;&nbsp;[!BADGE Fix]{type=Informative} 3 fixes

[See the highlights](#highlights) | [Browse by release](#browse-by-release) | [Time-sensitive updates](#time-sensitive)

>[!ENDSHADEBOX]

## Time-sensitive updates you need to know {#time-sensitive}

>[!IMPORTANT]
>
>**[!DNL Target] UI version toggle deprecation.** For time-sensitive updates related to [!DNL Adobe Target] and your implementation, [!DNL Adobe] provides detailed release notes and documentation through [!UICONTROL Experience League]. For more information about this change, see [[!DNL Target] UI update FAQs](/help/main/c-intro/updated-ui-faq.md).

## Highlights {#highlights}

New capabilities and enhancements from the latest releases.

<table>
<thead>
<tr>
<th>[!BADGE New]{type=Positive} <strong>Safari support added to Adobe Target</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<!-- Image placeholder: add a screenshot or GIF of the Safari overlay in the VEC here, for example <p><img src="assets/do-not-localize/safari-support.gif"></p> -->
<p>Use [!DNL Target] in the [!DNL Safari] browser. Visual Experience Composer and [!DNL Enhanced Experience Composer] still require [!DNL Chrome], and an overlay in the [!DNL VEC] now guides users to switch.</p>
<p>For more information, refer to the <a href="../c-experiences/c-visual-experience-composer/visual-experience-composer.md#browser-requirements">browser requirements</a>.</p>
<p>Release 26.10.2 | October 15, 2026</p>
</td>
</tr>
</tbody>
</table>

## Browse by release {#browse-by-release}

The issue numbers in parentheses, such as (TGT-12345), are for internal [!DNL Adobe] use. Select **See details** to read the full description of a change.

>[!BEGINTABS]

>[!TAB 26.10.2 - October 15, 2026]

[!BADGE New]{type=Positive} **Visual Experience Composer (VEC):** Safari support added to [!DNL Adobe Target]

+++See details

[!DNL Target] is now supported in the [!DNL Safari] browser. Note that Visual Experience Composer and [!DNL Enhanced Experience Composer] are not supported in [!DNL Safari]. As a result, an overlay now appears in the [!DNL VEC] to notify users that they must switch to [!DNL Chrome] to use the editor. (TGT-55853)

[Learn more](../c-experiences/c-visual-experience-composer/visual-experience-composer.md#browser-requirements)

+++

[!BADGE Fix]{type=Informative} **Activities:** Incorrect goal settings displayed in the Activity Overview

+++See details

Fixed an issue where the goal settings shown in the **[!UICONTROL Overview]** page of an activity were incorrect. For example, `https://` was added to the page URL, and the **[!UICONTROL URL contains]** condition was not shown, even though the actual goal configuration was correct. (TGT-56326)

+++

[!BADGE Fix]{type=Informative} **Recommendations:** Backup recommendations displayed after a promotion is updated in a live activity

+++See details

Fixed an issue where editing a promotion in a live [!DNL Recommendations] activity caused [!DNL Target] to create new promotions and recommendation units even though nothing changed in their definition. (TGT-56369)

+++

[!BADGE Fix]{type=Informative} **Reports:** Reporting presets deleted after two weeks

+++See details

Fixed an issue where the reporting presets that users saved for an activity were deleted automatically after approximately two weeks. (TGT-56374)

+++

>[!TAB 26.10.1 - October 13, 2026]

[!BADGE Fix]{type=Informative} **Analytics for Target:** A4T reporting fails with a "Something went Wrong" error

+++See details

Fixed an issue where [!DNL A4T] activities using a newly added report suite displayed a "Something went Wrong" error in the [!DNL Target] report instead of results. Clicking **[!UICONTROL View in Analytics]** also displayed an "Incompatible report suite" message with missing [!DNL Analytics for Target] classification information. (TGT-56389)

+++

[!BADGE Fix]{type=Informative} **Visual Experience Composer (VEC):** Raw HTML displayed instead of the offer name for Experience Fragments delivered through an mbox

+++See details

Fixed an issue where the **[!UICONTROL Modifications]** panel displayed raw HTML/code instead of the offer name when an [!DNL Experience Fragment] was delivered through an mbox. (TGT-56241)

+++

>[!TAB Earlier releases]

Looking for an older release? See [Release notes for previous releases](/help/main/r-release-notes/release-notes-for-previous-releases.md) for earlier versions of [!DNL Target Standard] and [!DNL Target Premium].

>[!ENDTABS]

## Keep exploring {#keep-exploring}

|Resource|Details|
|---|---|
|[Release notes: Adobe Target Platform Experience Web SDK](https://experienceleague.adobe.com/docs/experience-platform/edge/release-notes.html?lang=en)|Details about changes in each version of the Platform Web SDK.|
|[at.js version details](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html){target=_blank}|Details about changes in each version of the [!DNL Adobe Target] at.js JavaScript library.|
|[Documentation Changes](/help/main/r-release-notes/doc-change.md)|Detailed information about updates to this guide that are not included in these release notes.|
|[Release notes for previous releases](/help/main/r-release-notes/release-notes-for-previous-releases.md)|Information about new features and enhancements in previous releases of Target Standard and Target Premium.|
|[Adobe Experience Cloud Release Notes](https://experienceleague.adobe.com/docs/release-notes/experience-cloud/current.html){target=_blank}|The latest release notes for the Adobe Experience Cloud solutions.|

## Prerelease information {#prerelease}

The following resources let you see what is coming in the next [!DNL Target] release.

|Resource|Details|
|---|---|
|[Adobe Priority Product Update](https://www.adobe.com/subscription/priority-product-update.html){target=_blank}|Receive advance notifications about upcoming product enhancements to [!DNL Target] and other [!DNL Adobe Experience Cloud] solutions.|
|[Target Release Notes - Prerelease](/help/main/r-release-notes/target-release-notes.md){target=_blank}|Information about the current month's [!DNL Target] releases, including prerelease information.|
