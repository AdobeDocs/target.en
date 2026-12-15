---
keywords: activities list;activities;activity;activity types;edit activity;activity actions;activity attribute;activity list filter;activity limitations;personalize;personalization
description: Personalize content and test page designs for specific audiences with [!DNL Adobe Target] activities.
title: How Can I Personalize Content and Test Page Designs with [!DNL Target]?
feature: Activities
role: User
level: Beginner
exl-id: 7e61525d-b2db-44f6-a7c2-df5a8d28eca2
TQID: 'https://experienceleague.adobe.com/q3-Z8r2eEWTISBkZBBJTJ8XarLi-lTa2qsqj961hhEQ'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: 6efa6b7a-8062-5c41-aef4-b4853cc306ae
    internal-label: Activities
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
---
# Get started with activities {#activities-overview}

>[!BEGINSHADEBOX]

**On this page:** Learn what activities are, how to read and filter the **[!UICONTROL Activities]** list, how to perform quick actions, and which limits apply to an activity.

>[!ENDSHADEBOX]

Personalize content and test page designs for specific audiences with [!DNL Adobe Target] activities.

For example, you might design an activity that tests two different landing pages, one that highlights information about women's summer shoes, and another landing page that highlights more general summer apparel. The activity determines the conditions that control when each of these landing pages displays, and the metrics that determine which page is more successful. The activity is configured to start and end when specific conditions are met, such as between specific dates. Or you can choose to start when the activity is approved and to end when it is deactivated.

When designing an activity, you should plan carefully. Determine when the activity starts and how long it lasts. Then, list your offers and assign a target audience to each one.

## Activities list {#section_DE8E2DB30D534962A931EF8BB48240F5}

The **[!UICONTROL Activities]** list is the default view when you open [!DNL Target]. You can create activities from this page and manage existing activities.

You can also display the **[!UICONTROL Activities]** list by clicking the **[!UICONTROL Activities]** tab at the top of the [!DNL Target] UI.

The **[!UICONTROL Activities]** list provides an overview of all activities in your [!DNL Target] implementation and lets you perform various actions.

![](assets/activities-1.png)

The following table helps you understand various elements on the **[!UICONTROL Activities]** list in the [!DNL Target] UI:

| Element | Description |
|--- |--- |
|**[!UICONTROL Show filters]** icon<P>![Show Filters icon](/help/main/assets/icons/Filter.svg)|Access filters by clicking the **[!UICONTROL Show Filters]** icon near the top of the list to filter activities by **[!UICONTROL Type]**, **[!UICONTROL Status]**, **[!UICONTROL Reporting Source]**, **[!UICONTROL Experience Composer]**, **[!UICONTROL Metrics Type]**, **[!UICONTROL Decisioning Source]**, **[!UICONTROL Activity Source]**, and **[!UICONTROL Properties]**.<P>Filters you configure are persistent across the current session.<P>For more information, see [Apply filters to the [!UICONTROL Activities] list](#filters) below.|
|Search fields|Quickly find an activity or reduce the number of activities displayed in the **[!UICONTROL Activity]** list. You can search by **[!UICONTROL Activity Name]**, **[!UICONTROL URL]**, or **[!UICONTROL ID]** by using the drop-down.<P>Search options you configure are persistent across the current session.|
|**[!UICONTROL Create Activity]**|Create an activity.<P>For more information about creating the various activity types, see: <ul><li>[Create an [!UICONTROL A/B Test] activity](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md)</li><li>[Create an [!UICONTROL Auto-Allocate] activity](/help/main/c-activities/automated-traffic-allocation/create-auto-allocate-activity.md)</li><li>[Create an [!UICONTROL Auto-Target] activity](/help/main/c-activities/auto-target/create-auto-target.md)</li><li>[Create an [!UICONTROL Automated Personalization] activity](/help/main/c-activities/t-automated-personalization/create-ap-activity.md)</li><li>[Create an [!UICONTROL Experience Targeting] activity](/help/main/c-activities/t-experience-target/t-xt-create/xt-create.md)</li><li>[Create an  activity](/help/main/c-activities/c-multivariate-testing/t-create-multivariate-test/create-multivariate-test.md)</li><li>[Create a [!UICONTROL Recommendations] activity](/help/main/c-recommendations/recommendations.md)</li></ul>For more information about each type, see [Activity types](#types) below.|
|**[!UICONTROL Review my live tests]**|(Conditional) Review all of your live activities with [!DNL Coworker]. This button is displayed to the left of **[!UICONTROL Create Activity]** only if your organization has granted you the rights to use [!DNL Coworker].<P>For more information, see [Use Coworker from the Activities list](#coworker).|
|**[!UICONTROL Create mobile preview link]**<P>![More actions menu](/help/main/assets/icons/MoreVertical.svg)|Use [mobile preview links](https://experienceleague.adobe.com/en/docs/target-dev/developer/mobile-apps/target-mobile-preview) to perform easy end-to-end QA for mobile app activities.<P>Click the **More options** icon, select the **Create Mobile Preview Link**, then choose the activities you want to test on mobile.|
|Customize Table<P>![Customize Table icon](/help/main/assets/icons/ColumnSetting.svg)|Change which columns display in the **[!UICONTROL Activity]** list by clicking the **[!UICONTROL Customize Table]** icon on the upper right side of the page, then selecting or deselecting the desired columns.<P>The changes are applied to your account and remain active even after you log out of [!DNL Target].|
|Bulk operations checkboxes<P>![Bulk Operations icon](/help/main/assets/icons/Rectangle.svg)|Perform bulk operations on all activities or on selected activities.<P>For a list of actions that are available (depending on your permissions and the activity status), see [Perform quick actions](#quick-actions) below.|
|**[!UICONTROL Type]**|The activity type. The **[!UICONTROL Type]** column lets you quickly identify each activity by type. <ul><li>**AB-M**: manual **[!UICONTROL A/B Test]**</li><li>**AB-AA**: **[!UICONTROL Auto-Allocate]**</li><li>**AB-AT**: **[!UICONTROL Auto-Target]**</li><li>**AP**: **[!UICONTROL Automated Personalization]**</li><li>**XT**: **[!UICONTROL Experience Targeting]**</li><li>**MVT**: **[!UICONTROL Multivariate Test]**</li><li>**REC**: **[!UICONTROL Recommendations]**</li></ul>For more information about each type, see [Activity types](#types) below.|
|**[!UICONTROL Name]**|The name of the activity. Click the **[!UICONTROL Quick Info]** icon ( ![Quick Info icon](/help/main/assets/icons/InfoOutline.svg) ) next to each activity name to view more information about that activity in a pop-up card, including the **[!UICONTROL Activity ID]**, **[!UICONTROL Activity Objective]**, **[!UICONTROL Activity Location]**, **[!UICONTROL Goal]**, and **[!UICONTROL Status]**.<P>Click the **[!UICONTROL More actions]** icon ( ![More Actions icon](/help/main/assets/icons/MoreSmallList.svg) ) next to each activity name to open a menu that lets you perform quick actions on an activity. The following actions are available (depending on your permissions and the activity status): **[!UICONTROL Edit]**, **[!UICONTROL Activate]**, **[!UICONTROL Deactivate]**, **[!UICONTROL Copy]**, **[!UICONTROL Delete]**, and **[!UICONTROL Archive]**.<P>For more information about each action, see [Perform quick actions](#quick-actions) below.<P>Click the table header to sort the list alphabetically in ascending or descending order by name.|
|**[!UICONTROL Status]**|The status of the activity can be one of the following:<ul><li>**[!UICONTROL Live]**: The activity is currently running.</li><li>**[!UICONTROL Scheduled]**: The activity is ready to be activated when the specified start date and time arrives.</li><li>**[!UICONTROL Inactive]**: The activity has been paused or deactivated.</li><li>**[!UICONTROL Ended]**: The specified end date and time of the activity have been reached and the activity is no longer being served.</li><li>**[!UICONTROL Archived]**: The activity has been archived. You can activate an archived activity to use it again.</li></ul>**Note**: When you perform certain actions, such as activating an activity outside of the [!DNL Target] UI using API methods, the update can take up to ten minutes to propagate to the [!DNL Target] UI. If activities created in [!DNL Target] are updated from outside of [!DNL Target] (for example, via API), the following activity attributes are imported back into [!DNL Target]: `thirdpartyId`, `startDate`, `endDate`, `status`, `priority`, and `marketingCloudMetadata(remoteModifiedBy)`. This import job runs when the **[!UICONTROL Activities]** list is opened, with a maximum delay of ten minutes.|
|**[!UICONTROL Last Updated]**|The date and time when the activity was last updated, and by whom.<P>Click the table header to sort the list in ascending or descending order by date.|
|**[!UICONTROL Priority]**|The priority of the activity.<P>The priority is used if multiple activities are assigned to the same location with the same audience. If two or more activities are assigned to the location, the activity with the highest priority displays.<P>Depending on your [settings](/help/main/administrating-target/reporting.md), the [!DNL Target] UI and options for **[!UICONTROL Priority]** vary. You can use the legacy settings of **[!UICONTROL Low]**, **[!UICONTROL Medium]**, or **[!UICONTROL High]**, or you can enable fine-grained priorities from 0 to 999.<P>For more information about priority settings, see [Priority](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_DCBDC354261F420EBD4B43EA34947BAC) under *Activity Settings* in *Goals and settings*.|
|**[!UICONTROL Property]**|Shows the [property](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) for the activity.<P>Enterprise user permissions is a [Target Premium](/help/main/c-intro/intro.md#premium) feature.|
|**[!UICONTROL Estimated Lift in Revenue]**|Shows the predicted increase in revenue if 100% of the audience sees the winning experience.<P>Calculated using the following formula:<P>`(<winning experience> - <control experience>)*<total number of visitors>`<P>This number is rounded to one decimal place, maximum, if the condensed form has only a single digit before the decimal. For example: $1.6M, $60K, $900, $8.5K, $205K<P>This column shows "---" for activities that do not have enough data to call a winner or do not have a cost estimate.<P>See [Estimating Lift in Revenue](/help/main/administrating-target/r-target-account-preferences/estimating-lift-in-revenue.md) for more information.|
|**[!UICONTROL Source]**|Shows where the activity was created: [!DNL Adobe Target], [Adobe Target API](https://experienceleague.adobe.com/en/docs/target-dev/developer/overview), the [[!DNL Adobe Target] MCP server](/help/main/c-integrating-target-with-mac/mcp/target-mcp.md), [Adobe Experience Platform](https://experienceleague.adobe.com/docs/experience-platform.html), [Adobe Experience Manager](https://experienceleague.adobe.com/docs/experience-manager-cloud-service.html), or [Adobe Mobile Services](https://developer.adobe.com/client-sdks/documentation/).|
|**[!UICONTROL Author]**|The name of the person who created the activity.|
|**[!UICONTROL Decisioning Method]**|The decisioning method used in each activity: [Server-Side](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/on-device-decisioning/overview.html) or [Client-Side](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/on-device-decisioning/on-device-decisioning.html).|

<!--|[!UICONTROL Location]|The URL for the activity identifies where the activity is displayed. This column helps you quickly identify an activity and determine whether a particular page already has an activity running on it.<P>If an activity runs on multiple URLs, a link shows how many more URLs are used. Click the link to view the complete list of URLs for that activity.<P>You can search based on the URL. Use the drop-down list next to the search box and select [!UICONTROL URL].|-->

## Use Coworker from the Activities list {#coworker}

If you have access to [!DNL Coworker] with your organization, the **[!UICONTROL Activities]** list provides two entry points:

* **[!UICONTROL Review my live tests]**: Have [!DNL Coworker] review your live activities and recommend which ones to ship, fix, or stop. If you have no live activities, the button changes to **[!UICONTROL Plan my next test]**.

  ![](assets/coworker-review.png)

* **[!UICONTROL Ask Coworker]**: Use this menu next to an activity to ask [!DNL Coworker] a question about that activity, such as asking for a summary, checking for configuration issues, or getting suggestions to improve the test.

  ![](assets/coworker-ask.png)

For more information about the available skills, see [Coworker skills for Adobe Target](/help/main/c-intro/coworker-skills.md).

## Activity types {#types}

[!DNL Target] includes several activity types. The following table provides an overview of each activity type with links to help you learn more. To help you better choose the best activity type for your purposes, use the [Adobe Target Activities Guide](/help/main/c-activities/target-activities-guide.md).

| Activity Type | Description |
|--- |--- |
|[**[!UICONTROL A/B Test]**](/help/main/c-activities/t-test-ab/test-ab.md)|A/B testing compares two or more versions of your website content to see which version best improves your conversions during a pre-specified test period.|
|[**[!UICONTROL Auto-Allocate]**](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md)|**[!UICONTROL Auto-Allocate]**, a type of A/B test, identifies a winner among two or more experiences and automatically reallocates more traffic to the winner to increase conversions while the test continues to run and learn.|
|[**[!UICONTROL Auto-Target]**](/help/main/c-activities/auto-target/auto-target-to-optimize.md)<P>![Target Premium](/help/main/assets/premium.png)|Auto-Target, a type of A/B test, uses advanced machine learning to identify multiple high performing marketer-defined experiences, and serves the most tailored experience to each visitor based on the individual customer's profile and the behavior of previous visitors with similar profiles, to personalize content and drive conversions.|
|[**[!UICONTROL Multivariate Test]**](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md)|**[!UICONTROL Multivariate Testing]** (MVT) compares combinations of offers in elements on a page to determine which combination performs the best for a specific audience, and identifies which element most impacts the activity's success.|
|[**[!UICONTROL Experience Targeting]**](/help/main/c-activities/t-experience-target/experience-target.md)|**[!UICONTROL Experience Targeting]** (XT) delivers content to a specific audience based on a set of marketer-defined rules and criteria.|
|[**[!UICONTROL Automated Personalization]**](/help/main/c-activities/t-automated-personalization/automated-personalization.md)<P>![Target Premium](/help/main/assets/premium.png)|**[!UICONTROL Automated Personalization]** (AP) combines offers or messages, and uses advanced machine learning to match different variations to each visitor based on their individual customer profile, to personalize content and drive conversions.|
|[**[!UICONTROL Recommendations]**](/help/main/c-recommendations/recommendations.md)<P>![Target Premium](/help/main/assets/premium.png)|A recommendation determines how a product is suggested to a website visitor, depending on that visitor's activities on the site.<P>For example, you might want to encourage people who purchase a backpack to consider buying hiking shoes and trekking poles. You could create a recommendation that shows items that are often purchased together, using the "People who bought this also bought that" algorithm. Or, you might want to encourage visitors to spend more time on your media site by recommending similar videos to the video they are watching, using the "People who viewed this viewed that" algorithm.<P>**NOTE**: You can also include recommendations inside **[!UICONTROL A/B Test]**, **[!UICONTROL Auto-Allocate]**, **[!UICONTROL Auto-Target]**, and **[!UICONTROL Experience Targeting]** (XT) activities. For more information, see [Recommendations as an offer](/help/main/c-recommendations/recommendations-as-an-offer.md). This functionality requires that you have a [Target Premium license](/help/main/c-intro/intro.md#premium).|

## Apply filters to the Activities list {#filters}

Access filters by clicking the **[!UICONTROL Show Filters]** icon ( ![Show Filters icon](/help/main/assets/icons/Filter.svg) ) near the top of the list.

![](assets/activities-2.png)

The menu lets you filter activities by the following attributes:

|Attribute|Details|
| --- | --- |
|**[!UICONTROL Type]**|Filter by [activity type](#types).|
|**[!UICONTROL Status]**|Filter by activity status. The values are **[!UICONTROL Live]**, **[!UICONTROL Scheduled]**, **[!UICONTROL Inactive]**, **[!UICONTROL Ended]**, and **[!UICONTROL Archived]**. For their definitions, see [Status](#section_DE8E2DB30D534962A931EF8BB48240F5) in the **[!UICONTROL Activities]** list table.<P>See the note below this table for more information about the deprecated **[!UICONTROL Save as Draft]** and **[!UICONTROL Syncing]** statuses.|
|**[!UICONTROL Reporting Source]**|Filter by reporting source.<ul><li>[[!DNL Analytics]](/help/main/c-integrating-target-with-mac/a4t/a4t.md): Display activities that use **[!UICONTROL Analytics for Target]** (A4T) as the reporting source.</li><li>[[!DNL Target]](/help/main/c-reports/reports.md): Display activities that use [!DNL Target] as the reporting source.</li><li>[[!DNL Customer Journey Analytics]](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md): Display activities that use [!DNL Adobe Customer Analytics] as the reporting source.</li></ul>|
|**[!UICONTROL Experience Composer]**|Filter by which experience composer was used during activity creation:<ul><li>[Visual](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md): Displays activities that were created using the **[!UICONTROL Visual Experience Composer]** (VEC).</li><li>[Form Based](/help/main/c-experiences/form-experience-composer.md): Display activities that were created using the **[!UICONTROL Form-Based Experience Composer]**.</li></ul>|
|**[!UICONTROL Metrics Type]**|Filter by which [success metric](/help/main/c-activities/r-success-metrics/success-metrics.md) was chosen during activity creation.<ul><li>**[!UICONTROL Conversion]**</li><li>**[!UICONTROL Revenue]**</li><li>**[!UICONTROL Engagement]**</li><li>**[!UICONTROL Use an Analytics metric]**</li></ul>|
|**[!UICONTROL Decisioning Method]**|Filter by the decisioning method used in each activity.<ul><li>[Server-Side](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/on-device-decisioning/overview.html): Display activities that use server-side decisioning.</li><li>[Client-Side](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/on-device-decisioning/on-device-decisioning.html): Display activities that use client-side decisioning.</li></ul>|
|**[!UICONTROL Activity Source]**|Filter by the activity source used to create each activity.<ul><li>[!DNL Adobe Target]</li><li>[[!DNL Adobe Target] API](https://experienceleague.adobe.com/docs/target-dev/developer/overview.html)</li><li>[[!DNL Adobe Target] MCP server](/help/main/c-integrating-target-with-mac/mcp/target-mcp.md)</li><li>[[!DNL Adobe Experience Platform]](https://experienceleague.adobe.com/docs/experience-platform.html)</li><li>[[!DNL Adobe Experience Manager]](https://experienceleague.adobe.com/docs/experience-manager-cloud-service.html)</li><li>[[!DNL Adobe Mobile Services]](https://developer.adobe.com/client-sdks/home/)</li></ul>|
|**[!UICONTROL Property]**|Filter by the [property](/help/main/administrating-target/c-user-management/property-channel/property-channel.md) in which the activity was created.|


>[!NOTE]
>
>**Update on activity states in the updated UI**: With the latest updates to the user interface, the **[!UICONTROL Save as Draft]** and **[!UICONTROL Syncing]** states are no longer available. This is because all activity creation and editing now take place directly within the backend [!DNL Target] delivery system using the GraphQL layer, ensuring a more streamlined and efficient process.
>
>Previously, activities were first saved in the [!DNL Target] frontend and then synced to the backend [!DNL Target] delivery system, which required those intermediate states. As this is no longer the case, those states have been removed.
>
>[!DNL Adobe] understands that some customers have expressed interest in the **[!UICONTROL Save as Draft]** feature. While we appreciate this feedback, this functionality is not currently supported. 

## Perform quick actions {#quick-actions}

Click the **[!UICONTROL More actions]** icon ( ![More actions menu](/help/main/assets/icons/MoreVertical.svg) ) next to each activity name to open a menu that lets you perform quick actions on an activity.

![](assets/activities-3.png)

The following actions are available (depending on your permissions and the activity status):

|Action|Description|
| --- | --- |
|**[!UICONTROL Edit]**|Change the activity. Any activity can be edited, including activities created via the [!DNL Adobe Target] API or the [!DNL Adobe Target] MCP server. After an API-created activity is edited in the UI, it is treated as UI-modified. Previously restricted actions, including **[!UICONTROL Copy]** and **[!UICONTROL Delete]**, become available, subject to your permissions and the activity status.<P>For more information about the various ways you can edit activities, see [Edit an activity or save as draft](/help/main/c-activities/edit-activity.md).|
|**[!UICONTROL Deactivate]**|Stop a live or scheduled activity. A deactivated activity can be reactivated or archived.<P>If you deactivate or archive an activity and then later reactivate it, a visitor will continue being a part of that activity after the reactivation if they were in it before it was deactivated or archived. Any conversion metrics recorded during the time between the two events will not be attributed to that activity.|
|**[!UICONTROL Activate]**|Start an inactive activity or an activity that is ready to be activated.|
|**[!UICONTROL Archive]**|Send the activity to the archive. By default, archived activities no longer appear in the **[!UICONTROL Activities]** list. Change the filter for the **[!UICONTROL Activities]** list to include archived activities to see them. You can activate an archived activity to use it again.<P>For what happens to visitors and conversion metrics when you reactivate an archived activity, see **[!UICONTROL Deactivate]** above.|
|**[!UICONTROL Copy]**|Copy an activity. Any activity can be copied. Copying an activity creates a new activity with the same name, appended with "Copy." For example, a test called "Browser Offers" is copied to "Browser Offers Copy."<P>Visual offers are copied with the activity. You can safely edit the offers in the copy without impacting the original activity. The only exception is saved offers and images in the Content/Assets folder.|
|**[!UICONTROL Delete]**|Delete a draft or activity.<P>**NOTE**: Deleted activities cannot be recovered. Unless you are sure that you will never need this activity again, use the **[!UICONTROL Archive]** action. You can then reactivate the activity if necessary.|

## Considerations {#considerations}

Note the following details about the **[!UICONTROL Activity]** list:

* **[!UICONTROL Archived]** and **[!UICONTROL Ended]** activities do not appear in the **[!UICONTROL Activities]** list. To view these activities, filter them using the [Filters icon](#filters) ( ![Show Filters icon](/help/main/assets/icons/Filter.svg) ) at the top of the list. 
* When an activity originally created in [!DNL Target Classic] is deactivated or deleted, it is deleted from [!DNL Target Standard/Premium]. Deleted activities originally created in [!DNL Target Classic] are not sent to the **[!UICONTROL Archive]** folder in [!DNL Target Standard/Premium]. The archived folder functionality applies only to activities created in [!DNL Target Standard/Premium]. 
* All activity types other than **[!UICONTROL Automated Personalization]** (AP), **[!UICONTROL Auto-Allocate]**, and **[!UICONTROL Auto-Target]** give you the choice to use either [!DNL Target] or [!DNL Adobe Analytics] as the data source. **[!UICONTROL Automated Personalization]**, **[!UICONTROL Auto-Allocate]**, and **[!UICONTROL Auto-Target]** *always* use [!DNL Target] data. 
* Activities are available to several channels:

    * Web and mobile sites 
    * Internet-connected screens and devices, including kiosks and ATMs 
    * Email and other acquisition channels or partner sites 
    * Mobile apps 
    * Anywhere else you can deliver tagged content

## Limitations {#section_049D4684403A4E07B998067EB8E9BE56}

Each [!DNL Target] activity has the following content limitations:

| Item | Limit |
|--- |--- |
|Unique selectors|300. If a selector is repeated in a different experience, it is counted once. However, if it is repeated in the same experience, it is counted again.|
|Offers in each experience|350|
|Click track selectors in metrics|50|
|Mboxes in metrics|50|
|Audiences and locations|The number of combinations of audiences and locations (mbox) must not exceed 50.|

The activity cannot be saved if you exceed any of these limits.

Increasing the numbers of these items in your activity also increases the length of time that it takes to synchronize the activity across [!DNL Target].

For additional limits of the **[!UICONTROL Visual Experience Composer]** (VEC), see [Visual Experience Composer Limitations](/help/main/c-experiences/c-visual-experience-composer/experience-composer-best-practices.md#section_F33C2EA27F2E417AA036BC199DD6C721).

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-activities.md}}
