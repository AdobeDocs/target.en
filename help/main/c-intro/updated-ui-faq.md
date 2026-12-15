---
keywords: target user interface;user interface;ui;frequently asked questions;faq
description: Questions and answers about the updated [!DNL Target]t user interface.
title: Where Can I find FAQs about the updated [!DNL Target] UI?
feature: Overview
hide: true
hidefromtoc: true
role: User, Admin, Developer
level: Intermediate
exl-id: 75db4791-ca51-472d-99dd-583f7a74b222
TQID: 'https://experienceleague.adobe.com/yMMNq7GL-lvpzJL9nw9mPm8QHmp0A0hgDK3spB1Z2r0'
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
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
---
# [!DNL Target] UI update FAQs

New in 2025, the [!DNL Adobe Target] redesigned user interface offers a cleaner, more intuitive experience for all users. This FAQ covers key updates to the [!DNL Target] UI and **[!UICONTROL Visual Experience Composer]** (VEC), including navigation changes, feature placements, and the removal of the temporary UI toggle. Whether you are a marketer, developer, or admin, it is your guide to a smooth transition and smarter workflows.

## Has the timeline for the deprecation of the Target UI version toggle been updated?

+++See details
The [!DNL Target] team is offering a temporary feature that lets you switch between the updated [!DNL Target] UI and the legacy version using a toggle button. This option is available only during the final phase of the UI rollout.

![Target UI version toggle](/help/main/r-release-notes/assets/toggle.png)

Once the rollout is complete, the toggle will be removed, and all users transition permanently to the updated UI. [!DNL Adobe] recommends planning ahead, as this feature will be phased out soon.

### Deprecation timeline

Due to recent issues identified, primarily related to complex customer customizations, the [!DNL Target] team has adjusted the deprecation timeline:

* **June 17, 2025**: All IMS Organizations have been enabled for the updated [!DNL Target] UI, either for specific users or organization-wide, to begin testing the new experience.

* **June 30, 2025**: The [updated [!DNL Target] UI](/help/main/c-intro/understand-the-target-ui.md) became the default experience for all IMS Orgs that have enabled the UI version toggle.

  * Customers who currently see the legacy UI, by default, now see the updated UI upon login.
  * The UI version toggle remains available through the end of July, allowing users to switch back if needed.

  >[!IMPORTANT]
  >
  > [!DNL Adobe] strongly recommends using the updated [!DNL Target] UI. Switch back to the legacy UI only if a blocker issue occurs, due to [limitations of the toggle switch behavior](#limitations).

* **July 15 to July 30, 2025**: The UI version toggle will be permanently disabled in phases. Affected IMS Orgs are no longer able to revert to the legacy UI.
  
  * Exceptions are reviewed on a case-by-case basis.
  * Delays to the toggle deprecation are granted only briefly (a few days) while blocker issues are resolved.

Contact [Adobe Customer Care](/help/main/cmp-resources-and-contact-information.md#/help/main/cmp-resources-and-contact-information.md) with any concerns or if you anticipate issues during this transition.

### Limitations of the UI toggle behavior {#limitations}

The following information describes the limitations that you should be aware of when choosing to use the version toggle:

* **Visibility of new activities**: Activities created in the updated UI will not be visible if you switch back to the legacy UI.
* **Editing existing activities**: Changes made to existing activities (originally created in the legacy UI) while using the updated UI are published to your website. However, these updates are not visible in the legacy UI if you switch back; only the last updates made from the legacy UI appear there.
* **Consistency of activity details**: The most recent changes, regardless of which UI you use, are reflected on your live website. However, the legacy UI only shows the latest changes made from within that version. This situation might cause confusion if activities edited in the updated UI look different than what you see in the legacy UI.

### More resources to learn about the updated UI

* [[!DNL Target] UI update FAQs](/help/main/c-intro/updated-ui-faq.md): This FAQ addresses common questions about the new [!DNL Target] UI and **[!UICONTROL Visual Experience Composer]** (VEC), including navigation changes, feature locations, and the deprecation of the temporary UI version toggle. Whether you are a marketer, developer, or admin, this FAQ helps you transition smoothly and make the most of the updated UI.
* [[!DNL Target Standard/Premium] 25.2.1 (February 17, 2025) release notes](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-2): Provides a summary of the key UI changes in [!DNL Target] for **[!UICONTROL Activities]**, **[!UICONTROL Recommendations]**, and the **[!UICONTROL Visual Experience Composer]** (VEC).
* [[!DNL Target Standard/Premium] 25.1.1 (January 9, 2025) release notes](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-1): Provides a summary of the key UI changes in [!DNL Target] for the **[!UICONTROL Offers Library]**.
* [Understand the [!DNL Target] UI](/help/main/c-intro/understand-the-target-ui.md): Provides a brief overview to help you get familiarized with [!DNL Target] and provides links for more in-depth information and step-by-step instructions.
* [[!UICONTROL Visual Experience Composer] changes](/help/main/c-experiences/c-visual-experience-composer/vec-changes.md): The [!DNL Adobe Target Standard/Premium] 25.2.1 release (February 17, 2015) introduces an updated **[!UICONTROL Visual Experience Composer]** (VEC). This article explains the differences between the legacy and updated versions of the VEC.
* [[!UICONTROL Visual Experience Composer] options](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md): This article explains the updated VEC UI and its options.

+++

## Where can I find more information about the updated [!DNL Target] UI?

+++Details
The following resources provide information to learn more about the updated [!DNL Target] UI:

* [[!DNL Target Standard/Premium] 25.1.1 (January 9, 2025) release notes](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-1): Provides a summary of the key UI changes in [!DNL Target] for the **[!UICONTROL Offers Library]**.

* [Understand the [!DNL Target] UI](/help/main/c-intro/understand-the-target-ui.md): Provides a brief overview to help you get familiarized with [!DNL Target] and provides links for more in-depth information and step-by-step instructions.

* [[!UICONTROL Visual Experience Composer] changes](/help/main/c-experiences/c-visual-experience-composer/vec-changes.md): The [!DNL Adobe Target Standard/Premium] 25.2.1 release (February 17, 2015) introduces an updated **[!UICONTROL Visual Experience Composer]** (VEC). This article explains the differences between the legacy and updated versions of the VEC.

* [[!UICONTROL Visual Experience Composer] options](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md): This article explains the updated VEC UI and its options.

+++

## Is the updated UI available to all current [!DNL Target] customers, [!UICONTROL Standard] and [!UICONTROL Premium]? 

+++Details
The updated UI is available to all [!DNL Target] customers, **[!UICONTROL Standard]** and **[!UICONTROL Premium]**. No upgraded license or SKU is required.

For more information about the rollout and deprecation of the temporary UI version toggle, see [Time-sensitive updates you need to know](/help/main/r-release-notes/release-notes.md#time-sensitive).

+++

## Will the current list of bugs be fixed before the legacy UI is deprecated?

+++Details
The [!DNL Target] team is actively addressing issues related to the new UI rollout. Updates and ongoing improvements are detailed in the release notes.

For more information about the rollout and deprecation of the temporary UI version toggle, see [Time-sensitive updates you need to know](/help/main/r-release-notes/release-notes.md#time-sensitive).

+++

## Can customers apply for the UI version toggle to remain for their accounts if they prefer to stay with the legacy UI?

+++Details
The UI version toggle is a temporary feature that lets you switch between the updated [!DNL Target] UI and the legacy version using a toggle button. This option is available only during the final phase of the UI rollout. Once the rollout is complete, the toggle will be removed, and all users will transition permanently to the updated UI. 

There are several limitations with using the UI version toggle, including visibility of new activities, editing of existing activities, and the consistency of activity details.

For more information, see [Time-sensitive updates you need to know](/help/main/r-release-notes/release-notes.md#time-sensitive).

+++

## Can [!DNL Adobe] delay our migration to the updated UI until the full rollout is complete?

+++Details
[!DNL Target] does not offer the option to delay or customize the timing of the UI migrations. Customers are transitioned in phases, and the rollout schedule is managed by [!DNL Adobe]. For the latest updates, refer to the release notes.

There are several limitations with using the UI version toggle, including visibility of new activities, editing of existing activities, and the consistency of activity details.

For more information, see [Time-sensitive updates you need to know](/help/main/r-release-notes/release-notes.md#time-sensitive).

+++

## How does the updated VEC handle the rearrange, resize, move, hide, and remove options and how do these options differ from the legacy VEC? {#options}

+++Details
**[!UICONTROL Rearrange]**: In the legacy VEC, the rearrange option used an overlay to let users reposition an element within its sibling group. Movement was limited to changing the order among sibling elements.

  In the updated VEC, this functionality is streamlined through move forward and move backward actions. These controls adjust an element's position in the layout—both horizontally and vertically—by shifting it forward or backward in the stacking order.

**Resize**: The **[!UICONTROL Resize]** feature is located in the **[!UICONTROL Properties]** panel under the **[!UICONTROL Size]** section. Users can adjust an element's width and height directly. Advanced settings include:

  * Min/Max Width & Height controls
  * Overflow behavior settings.
  * Object Fit options for media elements

  These tools provide precise control over element dimensions and layout behavior.

**Move**: The **[!UICONTROL Move]** option is found in the **[!UICONTROL Properties]** panel under the **[!UICONTROL Position]** section. This option enables users to:

  * Set the element's position (for example, absolute, relative, fixed)
  * Define the z-index for layering
  * Choose a positioning type

  The updated **[!UICONTROL Properties]** rail also supports custom inline styles, offering flexibility when preset options do not meet layout needs.

**[!UICONTROL Hide]**: The **[!UICONTROL Hide]** feature is located in the **[!UICONTROL Properties]** panel. After selecting an element, click **[!UICONTROL Hide Element]** to remove it from view without deleting it. This is useful for managing visibility during design or preview.

**[!UICONTROL Remove]**: The **[!UICONTROL Remove]** feature is accessible via the **[!UICONTROL Properties]** panel. After selecting an element, click Remove Element to delete it from the page. This action permanently removes the element from the layout.

+++

## Can I collapse the [!UICONTROL Components], [!UICONTROL Modifications], and [!UICONTROL Properties] rails so that I can enlarge the [!UICONTROL Design] panel? {#collapse}

+++Details

Yes, you can collapse these rails to let you expand the **[!UICONTROL Design]** canvas to make editing easier. Here's how:

>[!NOTE]
>
>The **[!UICONTROL Show Components]** icon ( ![Show Components icon](/help/main/assets/icons/Add.svg) ) and the **[!UICONTROL Show Modifications]** icon ( ![Show Modifications rail](/help/main/assets/icons/History.svg) ) act as toggles to show the appropriate options.

**Collapse the [!UICONTROL Components] rail**

To collapse the **[!UICONTROL Components]** rail and enlarge the **[!UICONTROL Design]** canvas, while the **[!UICONTROL Components]** rail is open, click the ( ![Show Components icon](/help/main/assets/icons/Add.svg) ) icon.

**Collapse the [!UICONTROL Modifications] rail**

To collapse the **[!UICONTROL Modifications]** rail and enlarge the **[!UICONTROL Design]** canvas, while the **[!UICONTROL Modifications]** rail is open, click the **[!UICONTROL Show Modifications]** icon ( ![Show Modifications rail](/help/main/assets/icons/History.svg) ) icon.

**Collapse the [!UICONTROL Properties] rail**

To collapse the **[!UICONTROL Properties]** rail and enlarge the **[!UICONTROL Design]** canvas, click the **[!UICONTROL Show/Hide Properties]** icon ( ![Properties icon](/help/main/assets/icons/Propertie.svg) ) to the right of the rail to collapse or display the **[!UICONTROL Properties]** rail.

+++

## Are the [!UICONTROL Save as Draft] and [!UICONTROL Syncing] states still available?

+++Details
With the latest updates to the user interface, the **[!UICONTROL Save as Draft]** and **[!UICONTROL Syncing]** states are no longer available. For more information, see Statuses under [Apply filters to the Activities list](/help/main/c-activities/activities.md#filters).

+++

## How can I tell if an activity was created or edited in the legacy UI or in the updated UI?

+++Details
Activities created or edited in the updated UI follow the same guided, three-step workflow and might include UI-specific metadata or formatting not present in legacy-created activities. Although there is no visible tag or label in the interface, differences in layout, structure, or available options (such as enhanced targeting or preview features) can indicate which UI was used. For detailed identification, check the activity's change history or consult your implementation logs.

+++

## What are the differences between creating offers in the legacy versus the updated UI? Are additional attributes required?

+++Details
The **[!UICONTROL Offer Library]** UI requires consistent attribute definitions for all offers. When creating an activity-only (ad-hoc) offer, users must also specify an offer name. This information appears in the **[!UICONTROL Form-based Experience Composer]**, making it easier to identify offers without reviewing the code or content.

+++

## What happened to the offer preview links in the updated UI?

+++Details
**[!UICONTROL Experience Fragment]** preview links are available in the **[!UICONTROL Quick Info]** popover, displayed when clicking the information icon ( ![Info icon](/help/main/assets/icons/InfoOutline.svg) ) corresponding to the selected fragment.

+++

## I have to disable the [!UICONTROL Enhanced Experience Composer] when editing existing activities with the updated UI. Has [!DNL Adobe] observed similar behavior with other customers?

+++Details
Yes. When using the [!DNL Adobe Experience Cloud] [!DNL Visual Editing Helper extension], you might need to disable the **[!UICONTROL Enhanced Experience Composer]** (EEC) . 

For more information, see [Visual Editing Helper extension](/help/main/c-experiences/c-visual-experience-composer/r-troubleshoot-composer/visual-editing-helper-extension.md).

+++

## Can you point me the details of the new IPs for allowlisting? 

+++Details
For more information about IP addresses that you can allowlist, see the following articles:

* **Enhanced Experience Composer (EEC)**: See [The EEC will not load an internal QA URL that is not accessible on public IP](/help/main/c-experiences/c-visual-experience-composer/r-troubleshoot-composer/troubleshooting-issues-related-to-the-enhanced-experience-composer-eec.md#eec-ip-addresses)
* **[!UICONTROL Recommendations]**: See [IP addresses used by Recommendations feed-processing servers](/help/main/c-recommendations/c-recommendations-faq/ip-addresses-marketing-cloud.md).

+++

## Does the environment reset to staging by default on the new Recommendations UI?

+++Details
Environments now default to the last one used by the customer. To switch environments, use the **[!UICONTROL Environment]** selector in the upper-right corner of the **[!UICONTROL Catalog Search]** UI.

![Environment switch](/help/main/c-intro/assets/environmnent.png)

+++

## How complex is it to connect [!DNL Adobe Analytics] or [!DNL Customer Journey Analytics] to [!DNL Target]?

+++Details
Integrating [!DNL Adobe Analytics] (AA) or [!DNL Customer Journey Analytics] (CJA) with [!DNL Target] can range from moderate to advanced effort, depending on your current setup. If you are using [!DNL Adobe Experience Platform] and have implemented the [!DNL Platform Web SDK], the integration is more streamlined. However, legacy implementations using at.js or AppMeasurement may require additional configuration, including:

* Enable the [Analytics for Target (A4T) integration](/help/main/c-integrating-target-with-mac/a4t/a4t.md)
* Integrate [[!DNL Target] reporting in [!DNL Adobe Customer Journey Analytics]](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md).
* Map report suites and data views
* Ensure consistent identity resolution (ECID)
* Validate data collection and attribution settings 

+++

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-updated-ui-faq.md}}
