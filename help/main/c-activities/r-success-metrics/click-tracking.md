---
keywords: Click tracking;track clicks;clicks;AppMeasurement
description: Learn how [!DNL Adobe Target] lets you track clicks on any element as a success metric.
title: What is Click Tracking?
feature: Success Metrics
role: User
level: Intermediate
exl-id: 9181424b-179e-49fc-b760-b764a0c3458a
TQID: 'https://experienceleague.adobe.com/Nk1MANDrtYMHmUQfcJi-gT-HoW1j--sikurxSloM2LU'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: eb2bfbe8-b0f3-4cc3-ae8d-af79179585eb
    internal-label: Success metrics
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
---
# Click tracking {#click-tracking}

>[!BEGINSHADEBOX]

**On this page:** Learn how to track clicks on page elements as a success metric, how to manage the selected elements, and what to consider when you select elements.

>[!ENDSHADEBOX]

[!DNL Adobe Target] lets you track clicks on any element as a success metric. Click tracking refers to the process of monitoring and recording user interactions, specifically clicks, on elements within a webpage or experience. This is a key part of measuring engagement and performance in A/B tests, multivariate tests, and personalization activities.

>[!NOTE]
>
>Tracking clicks is not supported on the global [!DNL Target] request when it is used as a location in a form-based activity.

## Set up click tracking {#section_5540C5A533114E57BAE022A600B02E72}

Click tracking is a type of conversion success metric. It counts the clicks that activity entrants make on the page elements that you select, so that you can measure how visitors engage with those elements. Any element of a page can be tracked, such as a link, a button, or an image.

1. When setting your goals on the **[!UICONTROL Goals & Settings]** page for your activity, select the **[!UICONTROL Conversion]** success metric.

1. For the action, select **[!UICONTROL Clicked an element]**, then click **[!UICONTROL Select elements]**.

   ![Elements selected](../assets/click-tracking-1.png)

   Your page opens in the **[!UICONTROL Visual Experience Composer]** (VEC).

1. Select any elements that you want to track.

   See [Considerations](#considerations) for tips on selecting elements.

1. Click **[!UICONTROL Done]** at the top of the screen to save your selections.

   The goal metric on the **[!UICONTROL Goals & Settings]** page then shows the number of selected elements. Hover over it to see the elements.

   ![Elements selected](../assets/click-tracking-2.png)

When an activity entrant clicks a selected element, that click is counted as a conversion.

## Selected Elements panel {#selected-elements}

For **[!UICONTROL A/B Test]**, **[!UICONTROL Experience Targeting]** (XT), **[!UICONTROL Automated Personalization]** (AP), and **[!UICONTROL Multivariate Test]** (MVT) activities, a **[!UICONTROL Selected Elements]** panel lists the selected elements for click tracking on the left side.

![Selected Elements panel](../assets/click-tracking-3.png)

There are several actions that can be applied when you click an element in the **[!UICONTROL Selected Elements]** panel. The following table describes each action that can be performed on an element:

|Action|Description|
| --- | --- |
|**[!UICONTROL Tracked actions]**|Displays the element action.|
|**[!UICONTROL CSS selector]**|Lets you edit the CSS selector.|
|[!DNL Delete]|Deletes the element.|

### Add element

If you already know the DOM path to the selector, you can add it manually by clicking the **[!UICONTROL Add Component]** icon at the top of the panel.

![Add Component icon](../assets/click-tracking-4.png)

## Considerations {#considerations}

### Select elements

* When you click an element, the VEC options menu displays, and the DOM path of the element displays at the bottom of the page. Use the DOM path to see information about the element (type, ID, and class) and to move up or down the path to select the element that you want.

  The element that you select in the DOM path displays as **[!UICONTROL Selected]** in the VEC. To unselect it, click it again in the DOM path or click the **[!UICONTROL Selected]** box in the VEC.

  ![DOM path selector](../assets/click-tracking-5.png)

  For more information, see [Navigate elements using the DOM path](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md#dom-path) in *Visual Experience Composer Options*.

* You can browse to a different page to track clicks on a page where you might not be changing content. This different page must be included in the activity using the [multipage feature](/help/main/c-experiences/c-visual-experience-composer/multipage-activity.md) and [!DNL at.js] must be implemented on it.
* Make sure you select the level of element you want to track. For example, when specifying a button, make sure you select the link and not the button text.
* If you select more than one element, if an entrant clicks on any one of the chosen elements, the click is counted. To count each item separately, set up individual success metrics for each element. To count one item by clicking several elements on a page, edit the CSS Element Selector to match multiple elements.
* For **[!UICONTROL Automated Personalization]** (AP) and Auto-Target activities on single page applications (SPAs), you can select elements for click tracking that belong to a specific [!DNL Target] View. For more information about Views, see [Adobe Target Views and Single Page Applications](/help/main/c-experiences/spa-visual-experience-composer.md).

### How clicks are counted

* Click events are sent to [!DNL Target] on the same page as the click.
* Click-tracking metrics are not linked to any specific experience in an activity.
* Use audiences if it is necessary to restrict the scope of the click-tracking metrics.
* Multiple activities can define a click-track metric for the same selector. If so, when a visitor qualifies for one of those activities and clicks that selector, the click-track metric increases for all associated activities that the visitor qualified for.

### Analytics and at.js

* If the click-tracking metric is the Goal metric of an **[!UICONTROL Analytics for Target]** (A4T) activity, the visitor must click this element within 60 seconds of the page loading for the metric to track.
* If you use [!DNL at.js] click tracking and you also use [!DNL Analytics] AppMeasurement, [!DNL at.js] click tracking cancels all other click event handlers. As a result, the AppMeasurement click handler never executes.

  [!DNL at.js] has special handling for click tracking when the underlying element is an `A` (link) tag or `FORM` tag. The following steps are executed by [!DNL at.js] when the click tracking event is attached to an `A` (link) tag or a `FORM` tag:

  1. Invoke `event.preventDefault()`.

  1. Fire [!DNL Target] request.

  1. On [!DNL Target] request success or error callback, execute default behavior:

     * `A` (link) tag: The default behavior is to navigate to the URL defined by HREF attribute.
     * `FORM` tag: The default behavior is to submit the form.

  This default behavior might interfere with [!DNL Analytics] click tracking. If you are using [!DNL Analytics], you should rely on [!DNL Analytics] for click tracking rather than [!DNL Target].

### Limits

* Click tracking does not work on elements that include escaped characters in their selectors, including the following:

  |  Character  | Description  |
  |---|---|
  |  #  | Number sign or Hash  |
  |  :  | Colon  |
  |  .  | Period  |
  |  $  | Dollar sign  |
  |  `[ ]`  | Square brackets  |

* Click tracking is not recorded on pages where the page and activity URL belong to different properties. Enterprise user permissions is a [!DNL Target Premium] feature. For more information, see [Enterprise user permissions](/help/main/administrating-target/c-user-management/property-channel/property-channel.md).

## Training video {#section_36607204DAE146E3B8E2C609D244EDB1}

This video includes information about creating click-tracking success metrics.

* Understand "goal" metrics
* Understand and build **[!UICONTROL Conversion]**, **[!UICONTROL Revenue]**, and **[!UICONTROL Engagement]** metrics
* Build a click-tracking metric

>[!VIDEO](https://video.tv.adobe.com/v/17380)

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-r-success-metrics-click-tracking.md}}
