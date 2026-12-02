---
keywords: visual experience composer options;experience composer options;experience options;edit text;edit html;edit text/html;edit background color;background color;insert element;edit link;link;visual experience composer link;edit css class;css class;swap offer;offer swap;swap image;image swap;remove item;item remove;hide item;item hide;rearrange;move element;element move;resize element;element resize;element;expand selection;navigate to this link;navigate link;link navigate;navigate;link;undo;redo;undo/redo;custom events;web components;offer decision;offer decisioning
description: Explore the options available in the [!DNL Adobe Target] [!UICONTROL Visual Experience Composer] (VEC).
title: Visual Experience Composer options
feature: Visual Experience Composer (VEC)
role: User
level: Intermediate
exl-id: 50993d6c-5025-488a-8b33-9ed7c142de6e
TQID: 'https://experienceleague.adobe.com/pC9GSE2Uf3f-WCG72O6gUxVwgYY18y6frQ0VCk-jvpA'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: f7501c88-b36a-590b-9cc4-dea607bda94b
    internal-label: Visual Experience Composer (VEC)
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# [!UICONTROL Visual Experience Composer] options {#vec-options}

>[!BEGINSHADEBOX]

**On this page:** Learn about the options of the updated [!DNL Adobe Target] **[!UICONTROL Visual Experience Composer]** (VEC): the rails, the **[!UICONTROL Design]** canvas, the editing options for images, text and HTML, and the DOM path.

>[!ENDSHADEBOX]

The updated **[!UICONTROL Visual Experience Composer]** (VEC) was introduced in the [!DNL Adobe Target Standard/Premium] 25.2.1 release. This page describes its interface and the options that it offers.

>[!TIP]
>
>To learn how the updated VEC differs from the legacy VEC, see [Visual Experience Composer changes](/help/main/c-experiences/c-visual-experience-composer/vec-changes.md).

>[!IMPORTANT]
>
>The updated **[!UICONTROL Visual Experience Composer]** requires the [!DNL Adobe Experience Cloud] [[!UICONTROL Visual Editing Helper] extension](/help/main/c-experiences/c-visual-experience-composer/r-troubleshoot-composer/visual-editing-helper-extension.md), which is available on the [!DNL Chrome Web Store].

The VEC opens when an activity is created or edited.

![Visual Experience Composer (VEC)](/help/main/c-experiences/c-visual-experience-composer/assets/new-vec.png)

## VEC UI overview

The following sections describe the options of the updated VEC for an **[!UICONTROL A/B Test]** activity. The available options vary with the activity type.

### [!UICONTROL Experiences] rail

The **[!UICONTROL Experiences]** rail, on the left side of the VEC, manages the experiences of the activity: it views, creates, renames and removes them.

![Experiences rail](/help/main/c-experiences/c-visual-experience-composer/assets/experiences-panel.png)

The following options are available in the **[!UICONTROL Experiences]** rail:

* **View an experience**: Click the experience to display it in the **[!UICONTROL Design]** canvas.
* **Add an experience**: Click the **[!UICONTROL Add]** icon ( ![Add icon](/help/main/assets/icons/Add.svg) ) to create an experience, then configure it as needed.
* **Rename an experience**: Click the **[!UICONTROL Rename]** icon ( ![Rename icon](/help/main/assets/icons/Rename.svg) ) to display the **[!UICONTROL Rename Experience]** dialog box. Specify the new name, then click **[!UICONTROL Save]**.
* **Duplicate, delete or redirect an experience**: Click the **[!UICONTROL More Actions]** icon ( ![More Actions icon](/help/main/assets/icons/MoreSmall.svg) ), then choose **[!UICONTROL Duplicate]**, **[!UICONTROL Delete]** or **[!UICONTROL Redirect to URL]**.

### Activity settings/configuration {#settings}

Click the **[!UICONTROL Configure]** icon ( ![Configure icon](/help/main/assets/icons/Setting.svg) ) at the top of the **[!UICONTROL Design]** canvas to display the activity properties menu.

![Activity configurations options](/help/main/c-experiences/c-visual-experience-composer/assets/configure-options.png)

The following options are available:

* **[!UICONTROL Properties]**: Assign properties to the activity or remove properties from it. **[!UICONTROL Properties]** is a [[!DNL Target Premium]](/help/main/c-intro/intro.md#premium) feature. For more information, see [Enterprise user permissions](/help/main/administrating-target/c-user-management/property-channel/property-channel.md).
* **[!UICONTROL Page Delivery]**: Deliver the same experience on similar pages of the site. This option suits pages that share a template or similar elements, for testing variations in similarly structured page elements or across an entire domain. For more information, see [Include the same experience on similar pages](/help/main/c-experiences/c-visual-experience-composer/temtest.md).
* **[!UICONTROL Site Preferences]**: Configure the site preferences to specify how [!DNL Target] generates CSS selectors. For more information, see _CSS selectors_ in [Configure the [!UICONTROL Visual Experience Composer]](/help/main/administrating-target/visual-experience-composer-set-up.md).
* **Add Additional Pages**: Add pages to the activity to create a multipage activity, a story told over several pages, with a design specific to each page. For more information, see [Multipage activity](/help/main/c-experiences/c-visual-experience-composer/multipage-activity.md).
* **Single Audience**: Use a single audience for the activity.
* **Multiple Audiences**: Assign multiple audiences to the activity. Click the Add Audiences icon ( ![Add icon](/help/main/assets/icons/Add.svg) ), then select one or more audiences from the list. Audiences can also be [combined](/help/main/c-target/combining-multiple-audiences.md) or [created](/help/main/c-target/c-audiences/create-audience.md) from the **[!UICONTROL Add Audiences]** dialog box.

### [!UICONTROL Design]/[!UICONTROL Browse] modes

Use the **[!UICONTROL Design]**/**[!UICONTROL Browse]** toggles at the top of the **[!UICONTROL Design]** canvas to switch between design mode and browse mode.

![Design and browse toggles](/help/main/c-experiences/c-visual-experience-composer/assets/design-browse-mode.png)

**[!UICONTROL Browse]** mode navigates the site, to pick the view or page to update. **[!UICONTROL Design]** mode adds or edits the changes.

### [!UICONTROL Undo]/[!UICONTROL Redo]

Click the **[!UICONTROL Undo]** icon ( ![Undo icon](/help/main/assets/icons/Undo.svg) ) to undo changes.

![Undo icon in VEC](/help/main/c-experiences/c-visual-experience-composer/assets/undo.png)

To redo an action, expand the **[!UICONTROL Undo]**/**[!UICONTROL Redo]** button group and choose **[!UICONTROL Redo]**.

### [!UICONTROL Components] rail {#components}

The **[!UICONTROL Components]** rail inserts components into the web page. The inserted components can be edited as needed.

![Components rail](/help/main/c-experiences/c-visual-experience-composer/assets/components-panel.png)

>[!NOTE]
>
>When the **[!UICONTROL Modifications]** rail displays in this area instead of the **[!UICONTROL Components]** rail, click the **[!UICONTROL Show Components]** icon ( ![Show Components icon](/help/main/assets/icons/Add.svg) ). The **[!UICONTROL Show Components]** icon and the **[!UICONTROL Show Modifications]** icon ( ![Show Modifications rail](/help/main/assets/icons/History.svg) ) act as toggles to show the appropriate options.
>
>To collapse the **[!UICONTROL Components]** rail and enlarge the **[!UICONTROL Design]** canvas, click the **[!UICONTROL Show Components]** icon ( ![Show Components icon](/help/main/assets/icons/Add.svg) ) while the rail is open.

To add a new component to an experience:

1. Click the component to add, to highlight it.

   The available components are grouped into logic containers:

    * **[!UICONTROL Basic]**
      * **[!UICONTROL Divider]**
      * **[!UICONTROL HTML]**
      * **[!UICONTROL Image]**
    * **[!UICONTROL Text]**
      * **[!UICONTROL Heading]**
      * **[!UICONTROL Paragraph]**
      * **[!UICONTROL Link]**
    * **[!UICONTROL Dynamic]**
      * [[!UICONTROL Recommendation]](/help/main/c-recommendations/recommendations-as-an-offer.md)
      * [[!UICONTROL Experience Fragment]](/help/main/c-integrating-target-with-mac/aem/experience-fragments-aem.md)
      * [[!UICONTROL HTML Offer]](/help/main/c-experiences/c-manage-content/manage-content.md)

1. Drag the component over an existing page element in the **[!UICONTROL Design]** canvas.
1. Choose to replace the selected element or to insert the component before or after it.

### [!UICONTROL Modifications] rail

To open the **[!UICONTROL Modifications]** rail, click the **[!UICONTROL Show Modifications]** icon ( ![Show Modifications rail](/help/main/assets/icons/History.svg) ) in the **[!UICONTROL Components]** rail.

![Modifications rail](/help/main/c-experiences/c-visual-experience-composer/assets/modifications-panel.png)

>[!NOTE]
>
>The **[!UICONTROL Show Components]** icon ( ![Show Components icon](/help/main/assets/icons/Add.svg) ) and the **[!UICONTROL Show Modifications]** icon ( ![Show Modifications rail](/help/main/assets/icons/History.svg) ) act as toggles to show the appropriate options.
>
>To collapse the **[!UICONTROL Modifications]** rail and enlarge the **[!UICONTROL Design]** canvas, click the **[!UICONTROL Show Modifications]** icon while the rail is open.

The **[!UICONTROL Modifications]** rail shows all the changes made to the page in the **[!UICONTROL Visual Experience Composer]** (VEC) and allows additional changes, such as CSS Selector, Mbox and Custom Code.

Click the **[!UICONTROL More Options]** icon ( ![More Actions icon](/help/main/assets/icons/MoreSmall.svg) ) in the rail header to add a modification, delete all modifications or delete all invalid modifications. Click **[!UICONTROL Select]** to perform bulk operations: **[!UICONTROL Apply to All Pages]** or **[!UICONTROL Delete]**.

Click the **[!UICONTROL More Options]** icon ( ![More Actions icon](/help/main/assets/icons/MoreSmall.svg) ) next to a modification to view its information, delete it or apply it to more views.

### [!UICONTROL Design] canvas

The **[!UICONTROL Design]** canvas allows selecting viewports, including fit-to-screen, **[!UICONTROL Desktop]**, **[!UICONTROL Tablet]**, **[!UICONTROL Mobile Landscape]** and **[!UICONTROL Mobile Portrait]**. By default, the canvas fits the page to the screen, along with the viewports defined in the [Administration](/help/main/administrating-target/visual-experience-composer-set-up.md) section.

![Viewport options](/help/main/c-experiences/c-visual-experience-composer/assets/viewports.png)

Click the zoom icons to zoom in ( ![Zoom In icon](/help/main/assets/icons/ZoomIn.svg) ) or zoom out ( ![Zoom Out icon](/help/main/assets/icons/ZoomOut.svg) ).

Clicking a page element in the **[!UICONTROL Design]** canvas opens a menu with the options available for that element type, and shows a DOM path at the bottom of the page for navigating the page structure.

The VEC groups its actions into menu options, to speed up the work:

![VEC options menu](/help/main/c-experiences/c-visual-experience-composer/assets/vec-options.png)

>[!NOTE]
>
>The available options depend on the activity type and on the element that is created or edited. For more information about editing images and offers in an **[!UICONTROL A/B Test]** activity, see [Edit elements using the [!UICONTROL Design] canvas](#design).

### [!UICONTROL Properties] rail

The **[!UICONTROL Properties]** rail edits the properties of the selected element, whether it is an HTML element or an object specific to [!DNL Target], such as a recommendation or an offer.

![Properties rail](/help/main/c-experiences/c-visual-experience-composer/assets/properties-panel.png)

The icons at the top of the rail edit the HTML code, or delete, duplicate or hide the element. The resulting changes appear in the **[!UICONTROL Modifications]** rail.

To enlarge the **[!UICONTROL Design]** canvas, collapse the **[!UICONTROL Properties]** rail with the **[!UICONTROL Show/Hide Properties]** icon ( ![Properties icon](/help/main/assets/icons/Propertie.svg) ) to the right of the rail. Click the icon again to display the rail.

## Edit elements using the [!UICONTROL Design] canvas {#design}

Together with the **[!UICONTROL Components]**, **[!UICONTROL Modifications]** and **[!UICONTROL Properties]** rails, the **[!UICONTROL Design]** canvas provides the tools to create the experiences of an activity. The following sections describe how to edit images and text.

Images and text share the following parts of the VEC in an **[!UICONTROL A/B Test]** activity:

* **[!UICONTROL Components] frame**: Insert the elements listed in the [[!UICONTROL Components] rail](#components) section by selecting components in the frame on the left side.
* **Icons at the top of the frame**: Edit the HTML ( ![Insert HTML icon](/help/main/assets/icons/Code.svg) ), duplicate the element ( ![Duplicate icon](/help/main/assets/icons/Duplicate.svg) ), delete it ( ![Delete icon](/help/main/assets/icons/Delete.svg) ) or hide it ( ![Hide icon](/help/main/assets/icons/VisibilityOff.svg) ). For more information about editing HTML, see [Edit HTML](#html).
* **[!UICONTROL Properties] pane**: The pane on the right side configures further properties of the element.

### Image options

When an image is selected in an **[!UICONTROL A/B Test]** activity, the VEC looks similar to the following illustration:

![VEC with image selected](/help/main/c-experiences/c-visual-experience-composer/assets/vec-image.png)

The menu at the top of the image does the following:

* Insert a link ( ![Insert Link icon](/help/main/assets/icons/Link.svg) ).
* Change the image ( ![Choose Image icon](/help/main/assets/icons/Images.svg) ).
* Add personalization ( ![Add Personalization icon](/help/main/assets/icons/PersonalizationField.svg) ).
* Delete the image ( ![Delete icon](/help/main/assets/icons/Delete.svg) ).

The options in the right frame do the following:

* Edit the CSS class.
* Configure the properties of the image (source, title, alt text).
* Edit the link URL.
* Configure the size of the image (height and width). Click **[!UICONTROL Show Advanced Options]** to configure the minimum and maximum size, width, height, overflow and object fit.
* Configure the position of the image on the page (absolute, fixed, relative, static or sticky).
* Configure the spacing of the element, including margin and padding.
* Configure the effects of the element (opacity). Click **[!UICONTROL Show Advanced Options]** to configure the sepia, grayscale, contrast, brightness and blur values of the image. The image can also be inverted or rotated.
* Configure the inline styles of the image.

### Text options

When text is selected in an **[!UICONTROL A/B Test]** activity, the VEC looks similar to the following illustration:

![VEC with text selected](/help/main/c-experiences/c-visual-experience-composer/assets/vec-text.png)

Click the **[!UICONTROL Show Modifications]** icon ( ![Show Modifications icon](/help/main/assets/icons/History.svg) ) to display the modifications to the experience.

The menu at the top of the text element does the following:

* Configure the properties of the text (heading level, paragraph, block quote or monospace).
* Select the color of the text ( ![Text Color icon](/help/main/assets/icons/TextColor.svg) ).
* Configure the attributes of the text (bold, italic, underline or strike through) ( ![Choose text Attributes icon](/help/main/assets/icons/Text.svg) ).
* Configure the alignment of the text (left, center, right or justify) ( ![Text Alignment icon](/help/main/assets/icons/TextAlignCenter.svg) ).
* Insert a link ( ![Insert Link icon](/help/main/assets/icons/Link.svg) ).
* Replace the content with an HTML offer, [Experience Fragment](/help/main/c-integrating-target-with-mac/aem/aem-experience-and-content-fragments.md) or [Recommendation](/help/main/c-recommendations/recommendations-as-an-offer.md).
* Edit the HTML ( ![Insert HTML icon](/help/main/assets/icons/Code.svg) ).
* Add personalization ( ![Add Personalization icon](/help/main/assets/icons/PersonalizationField.svg) ).
* Delete the text ( ![Delete icon](/help/main/assets/icons/Delete.svg) ).

The options in the right frame do the following:

* Edit the CSS class.
* Configure the background color and image of the text.
* Configure the typography of the text (heading style, font size, font weight, line height, alignment, text color and text style: bold, italic, underlined or strike through).
* Configure lists, including bulleted, numbered or A, B, C.
* Choose the border color.
* Configure the size of the text box (height and width). Click **[!UICONTROL Show Advanced Options]** to configure the minimum and maximum size, width, height, overflow and object fit.
* Configure the position of the text box on the page (absolute, fixed, relative, static or sticky) and set the number of pixels from the top, right, bottom and left.
* Configure the spacing of the element, including margin and padding.
* Configure the effects of the element (opacity). Click **[!UICONTROL Show Advanced Options]** to configure the sepia, grayscale, contrast, brightness and blur values. The text can also be inverted or rotated.
* Configure the inline styles.

## Edit HTML {#html}

The HTML editor handles both HTML code and custom JavaScript, which can be edited and injected.

**[!UICONTROL A/B]** and **[!UICONTROL Experience Targeting]** activities offer rich text formatting for text and HTML, such as the font, the font style, the text alignment and other standard options. When HTML is modified, the code view and the rich-editing view are both available.

The following HTML5 tags can be nested:

|Tag|Allowed Nested Tags|
| --- | --- |
|`<a>`|`<h1-h6>`, `<p>`, `<ul>`, `<ol>`, `<menu>`, `<div>`, `<figure>`, `<figcaption>`|
|`<ins>`|`<h1-h6>`, `<p>`, `<ul>`, `<ol>`, `<menu>`|
|`<del>`|`<ul>`, `<ol>`, `<menu>`, `<h1-h6>`, `<p>`|
|`<label>`|`<p>`|

## Navigate elements using the DOM path {#dom-path}

Clicking an element on the page opens the VEC options menu and shows the corresponding DOM path at the bottom of the page.

![DOM path](/help/main/c-experiences/c-visual-experience-composer/assets/dom-path-refresh.png)

When the DOM path does not display, click the **[!UICONTROL Show DOM]** icon ( ![Show DOM icon](/help/main/assets/icons/LayersBringToFront.svg) ).

The DOM path shows the type, ID and class of the selected element. Moving up or down the path selects the parent, sibling or child element that is needed.

The DOM path feature is also available when setting up [click tracking](/help/main/c-activities/r-success-metrics/click-tracking.md).

## More information about the updated UI

* [[!DNL Target Standard/Premium] 25.2.1 (February 17, 2025) release notes](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-2): A summary of the key UI changes in [!DNL Target] for **[!UICONTROL Activities]**, **[!UICONTROL Recommendations]** and the **[!UICONTROL Visual Experience Composer]** (VEC).
* [[!DNL Target Standard/Premium] 25.1.1 (January 9, 2025) release notes](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-1): A summary of the key UI changes in [!DNL Target] for the **[!UICONTROL Offers Library]**.
* [Understand the [!DNL Target] UI](/help/main/c-intro/understand-the-target-ui.md): A brief overview to get familiar with [!DNL Target], with links to more in-depth information and step-by-step instructions.
* [[!UICONTROL Visual Experience Composer] changes](/help/main/c-experiences/c-visual-experience-composer/vec-changes.md): The differences between the legacy and updated versions of the VEC.
* [[!DNL Target] UI update FAQs](/help/main/c-intro/updated-ui-faq.md): Answers to common questions about the new [!DNL Target] UI and the **[!UICONTROL Visual Experience Composer]** (VEC), including navigation changes, feature locations and the deprecation of the temporary UI version toggle.

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-c-visual-experience-composer-viztarget-options.md}}
