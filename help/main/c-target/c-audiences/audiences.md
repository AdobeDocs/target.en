---
keywords: audience;audience rules;create audience;creating audience;targeting audience;reporting audience;report audience;segment;custom profile parameters;audience definition;audiences list
description: Learn how to use audiences in [!DNL Adobe Target].
title: How Do I Use the Audience List?
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 7af7f101-f550-4fdc-bcd9-90e4107b0415
TQID: https://experienceleague.adobe.com/nILXQc8jdwte7CL1S0v7NDmyeh72N8yeI-gwBP2wz8g
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
---
# Get started with the Audiences list {#get-started-audiences-list}

>[!BEGINSHADEBOX]

**On this page:** Learn how audiences work in [!DNL Adobe Target], how to use the **[!UICONTROL Audiences]** list, and how to view audience definitions and usage.

>[!ENDSHADEBOX]

Audiences in [!DNL Adobe Target] determine who sees content and experiences in a targeted activity. Audiences are used anywhere targeting is available. When targeting an activity, the following options are available:

* Select a reusable audience from the **[!UICONTROL Audiences]** list.
* [Create an activity-specific audience](/help/main/c-target/creating-activity-only-audience.md) and target it.
* [Combine multiple audiences](/help/main/c-target/combining-multiple-audiences.md#combine-audiences) to create an ad hoc audience.

Audience data collected by [!DNL Adobe Analytics] can also be used for real-time targeting and personalization in [!DNL Target] and other [!DNL Adobe Experience Cloud] applications. For more information, see [Experience Cloud Audiences](https://experienceleague.adobe.com/docs/core-services/interface/audiences/audience-library.html).

There are two types of audiences in [!DNL Target]:

* **Targeting audiences**: Deliver different content to different types of visitors. 
* **Reporting audiences**: Determine how different types of visitors respond to the same content, so that test results can be analyzed. 

In [!DNL Target], reporting audiences can be configured only if [!DNL Target] is the reporting source. If [Adobe Analytics is the reporting source](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T), the reporting audiences must be configured within [!DNL Analytics].

Custom profile parameters and `user.` parameters can also be targeted. When creating an audience, drag the attributes to use for targeting the activity into the audience builder window. If the desired attribute does not display, the attribute has not been fired by an mbox. Other custom mbox parameters are available in the **[!UICONTROL Custom Parameters]** drop-down list.

## Use the Audiences list {#use-list}

To access the **[!UICONTROL Audiences]** list, click **[!UICONTROL Audiences]** in the top menu bar.

![[!UICONTROL Audiences] list](assets/audiences_list.png)

The **[!UICONTROL Audiences]** list contains the audiences that can be used in activities. Use it to create, edit, duplicate, copy or combine audiences. Any audience can be edited, including audiences created with the [!DNL Adobe Target] API or the [[!DNL Adobe Target] MCP server](/help/main/c-integrating-target-with-mac/mcp/target-mcp.md). The list also shows the source where the audience was created:

* [!DNL Adobe Target]
* [!DNL Adobe Target] API
* [!DNL Adobe Target] MCP server
* [!DNL Adobe Target Classic]
* [!DNL Experience Cloud]
* [!DNL Adobe Experience Platform]

  >[!NOTE]
  >
  >The [!DNL Adobe Experience Platform] source is available to all [!DNL Target] customers using the [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html){target=_blank}. Audiences available from [!DNL Adobe Experience Platform] can be used as is or [combined with existing audiences](/help/main/c-target/combining-multiple-audiences.md).
  >
  >Users must have **[!UICONTROL Approver]** or above status in [!DNL Target] to configure [!DNL Target] **[!UICONTROL Destinations]** cards in AEP/RTCDP ([!DNL Real-time Customer Data Platform]).
  >
  >For more information, see [Use audiences from Adobe Experience Platform](#aep).

Predefined audiences, such as **[!UICONTROL New Visitors]** and **[!UICONTROL Returning Visitors]**, cannot be renamed.

When working with audiences that were originally created in [!DNL Experience Cloud] or [!DNL Adobe Experience Platform], [!DNL Target] displays an alert if an activity references an audience that has since been deleted in [!DNL Experience Cloud] or [!DNL Adobe Experience Platform]:

* A warning icon displays in both the **[!UICONTROL Audience]** list and the audience picker. A tool-tip in the [!DNL Target] UI also indicates that the audience was deleted in [!DNL Experience Cloud] or [!DNL Adobe Experience Platform].
* A warning message displays when attempting to combine multiple audiences with a deleted audience, or to save an activity that references a deleted audience.

## Find audiences in the list {#find}

Use the following options to locate an audience in the **[!UICONTROL Audiences]** list:

* **Filter:** Use the **[!UICONTROL Filters]** button to filter the list by source: [!DNL Adobe Target], [!DNL Adobe Target Classic], [!DNL Experience Cloud] and [!DNL Adobe Experience Platform].

  ![Filters option in the [!UICONTROL Audiences] list](assets/filters.png)

* **Search:** Use the **[!UICONTROL Search audiences]** box to search the list. Search for any part of an audience name, or enclose a specific string in quotes.
* **Sort:** Click the column header to sort the list by audience name or by the date when it was last modified, then select ascending or descending order.

## Use Coworker from the Audiences list {#coworker}

If your organization has access to [!DNL Coworker], the **[!UICONTROL Audiences]** list provides an **[!UICONTROL Ask Coworker]** menu next to each audience created in [!DNL Target]. The menu is not available for imported audiences, activity-only audiences or the audience picker of an activity.

![Coworker menu for Audiences list](assets/audience_coworker.png){zoomable="yes"}

Choose one of the following items to open [!DNL Coworker] with a question about that audience:

* **[!UICONTROL Explain this audience's rules]**: Have [!DNL Coworker] explain the rules of the audience in plain language.
* **[!UICONTROL Create an improved copy]**: Have [!DNL Coworker] create a new audience based on the selected one, with suggested improvements. This item is available only if audiences can be edited and duplicated.
* **[!UICONTROL Find duplicate or overlapping audiences]**: Have [!DNL Coworker] compare the rules of the audience with the other audiences in the library and recommend whether to merge, keep or delete them.
* **[!UICONTROL Check where this audience is used]**: Have [!DNL Coworker] list the activities that use the audience, and flag the live activities that a change to the audience would affect.
* **[!UICONTROL Ask Coworker about this audience]**: Open [!DNL Coworker] with the audience as context, then ask your own question.

For more information, see [Coworker skills for Adobe Target](/help/main/c-intro/coworker-skills.md).

## View audience definitions {#section_11B9C4A777E14D36BA1E925021945780}

Audience definition details can be viewed on a pop-up card in various places in the [!DNL Target] UI without opening the audience. This functionality applies to audiences created in [!DNL Target Standard/Premium] and audiences imported from [!DNL Target Classic] or created with the API.

For example, the following audience definition card is accessed by clicking the **[!UICONTROL View Details]** icon for the desired audience:

![Activities > Audience definition](assets/audience_definition_list.png)

The following audience definition card is accessed by clicking the **[!UICONTROL View Details]** icon on the **[!UICONTROL Overview]** page of an activity:

![Activities > Audience definition](assets/view-details-activity-overview.png)

The audience definition card shows the type, source and attributes of the audience. Click **[!UICONTROL View full details]** to see other activities that reference that audience, if applicable. On the **[!UICONTROL Overview]** page of an activity, click **[!UICONTROL Audience Usage]** instead.

The audience usage information helps avoid accidental impact to other activities while editing audiences. The information includes **[!UICONTROL Live Activities]**, **[!UICONTROL Inactive Activities]**, **[!UICONTROL Archived Activities]** and **[!UICONTROL Syncing Activities]**. This feature is available for all audiences (Library audiences and [activity-only audiences](/help/main/c-target/creating-activity-only-audience.md#activity-only-audience)).

If an audience is [combined with another audience](/help/main/c-target/combining-multiple-audiences.md) and the combined audience is used to create an activity, the usage information for both audiences lists that newly created activity.

<!--
The following audience definition card is for an audience imported from the Adobe Experience Cloud. In this instance, the audience was imported from Adobe Audience Manager (AAM).

![Usage tab on Audience Definition card](assets/audience_definition_mc.png)

The following details are available for these imported audience types:

| Audience Type | Details |
|--- |--- |
|Mobile audience|Marketing Name, Vendor, and Model.<br>The `matches | does not match` operator displays instead of `equals | does not equal`<br>![Imported Mobile Audience](/help/main/c-target/c-audiences/assets/imported_mobile_audience.png).|
|Visitor-behavior audience|**user.categoryAffinity:** `categoryAffinity` with `FAVORITE` parameter.<br>![Imported Category Affinity](/help/main/c-target/c-audiences/assets/imported_category_affinity.png)<br>**Monitoring:** Monitoring service equals true.<br>**No Monitoring Service:** Monitoring service equals false.<br>![Imported Monitoring](/help/main/c-target/c-audiences/assets/imported_monitoring.png)|
|Audiences using the NOT operator|**Single Rule:** Target displays the audience in the format `[All Visitor AND [NOT [rule]`. Single NOT rule displays with AND with `AllVisitor` audience.<br>![Imported Not Audience](/help/main/c-target/c-audiences/assets/imported_not_audience.png)|

Keep the following points in mind as you work with imported audiences:

* Expression target audiences are no longer supported in Target Standard/Premium. 
* Target Standard/Premium does not support some deprecated audiences or has improved operators for ease of use. Because of this, the definition of an imported audience, although working as per definition, does not mean that same is now available for creation in the Standard/Premium interface. For example, Social Audiences are visible with their rules but Target Standard/Premium does not allow social audiences to be created.
-->

## Use audiences from [!DNL Adobe Experience Platform] {#aep}

Audiences created in [!DNL Adobe Experience Platform] provide richer customer data that leads to more impactful personalization. For more information, see [Use audiences from [!DNL Adobe Experience Platform]](/help/main/c-integrating-target-with-mac/integrating-with-rtcdp.md#aep).

## Training video {#training-video}

+++ Using audiences

This video includes information about using audiences:

* Explain the term "audience"
* Explain the two ways audiences are used for optimization
* Find audiences in the Audiences list
* Target an activity to an audience
* Use audiences for passive reporting in an activity

>[!VIDEO](https://video.tv.adobe.com/v/17398)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-audiences.md}}
