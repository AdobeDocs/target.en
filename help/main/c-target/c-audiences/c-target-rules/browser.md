---
keywords: browser options;type;browser type;browser language;language;version;browser version
description: Learn how to create audiences in [!DNL Adobe Target] to target users who use a specific browser or specific browser options when they visit your page.
title: Can I Target Visitors Based on Browser Type?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 8420bbe3-b58a-4ddb-89bb-0265dab6b5fc
TQID: https://experienceleague.adobe.com/D7cLw1OVT61u8SgkjpzEvWylcX1uz14Ia4rf8jAJyXs
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
---
# [!UICONTROL Browser] {#browser}

>[!BEGINSHADEBOX]

**On this page:** Learn how to target or exclude visitors in an audience based on the browser they use, its language or its version, and how the iPad and iPhone attributes were updated.

>[!ENDSHADEBOX]

The [!UICONTROL Browser] category of the audience builder targets users who use a specific browser or specific browser options when they visit a page. The following browsers can be targeted:

* **[!UICONTROL Chrome]**
* **[!UICONTROL Firefox]**
* **[!UICONTROL Safari]**
* **[!UICONTROL Internet Explorer]**
* **[!UICONTROL Microsoft Edge]**
* **[!UICONTROL Opera]**
* [!DNL iPad]
* [!DNL iPhone]

>[!IMPORTANT]
>
>The built-in audiences `Browser:iPad` and `Browser:iPhone` were updated starting with [!DNL Target] Standard/Premium 24.3.1 (March 4-6, 2024). For more information, see [Updates for [!DNL iPad] and [!DNL iPhone] in [!UICONTROL Browser] audience attributes](#updates).

## Choose how to target browsers {#how-to-target}

There are two ways to target browsers.

### Pre-built audience {#pre-built-audience}

Use the pre-built audience to target only visitors who use a specific browser to visit the site. For example, for a [!DNL Chrome] extension, target only [!DNL Chrome] users.

When setting up the activity, select the browser from the drop-down list. This option targets the activity only to visitors who use the specified browser.

![Target Chrome users](/help/main/c-target/c-audiences/c-target-rules/assets/target-chrome.png)

### Customized browser audience rule {#customized-rule}

A customized audience targets multiple browsers, or sets up rules or exclusions for specific browsers, browser versions or browser languages. This functionality provides significant flexibility when targeting an activity based on browser attributes.

1. In the [!DNL Target] interface, click **[!UICONTROL Audiences]** > **[!UICONTROL Create Audience]**.

1. Name the audience and add an optional description.

1. Drag and drop **[!UICONTROL Browser]** into the audience builder pane.

   ![Rules > Browser](assets/target_browser.png)

1. Click **[!UICONTROL Select]**, then select one of the following options. For more information, see [Browser options](#browser-options).

   * **Type:** Target or exclude a certain browser.
   * **Language:** Target or exclude certain browsers that are set to use specific languages.
   * **Version:** Target or exclude certain browser versions.

1. (Optional) Set up additional rules for the audience.

1. Click **[!UICONTROL Done]**.

The following example shows an audience that includes [!DNL Microsoft Edge] users on versions 91 or 92:

![Target Edge 91 or 92](assets/target_edge.png)

## Browser options {#browser-options}

Target or exclude activity entrants based on their browser type, language or version. Multiple options are connected with an OR.

| Option | Use it to | Operators |
| --- | --- | --- |
| **[!UICONTROL Type]** | Target or exclude a certain browser. Select one or more browsers. | **[!UICONTROL Equals]** targets the selected browsers. **[!UICONTROL Does not equal]** excludes the selected browsers. |
| **[!UICONTROL Language]** | Target or exclude certain browsers that are set to use specific languages. Select one or more languages. | **[!UICONTROL Equals]** targets the selected browser languages. **[!UICONTROL Does not equal]** excludes the selected browser languages. |
| **[!UICONTROL Version]** | Target or exclude certain browser versions. | **[!UICONTROL Equals]**, **[!UICONTROL Does not equal]**, **[!UICONTROL Is greater than]**, **[!UICONTROL Is greater than or equal to]**, **[!UICONTROL Is less than]** and **[!UICONTROL Is less than or equal to]** |

### Language {#language}

For example, if an offer is available only in English, target browsers with their language set to English. Or, if a page is not double-byte enabled, exclude browsers set to East Asian languages.

Including or excluding browser language can provide more accurate visitor targeting than targeting based on geography in cases where language is more important than location. For example, to offer an article written in English, either target English-speaking countries or target browsers that are set to English. Targeting to the browser makes the article available to English speakers in countries where English is not the primary language.

The following browser languages can be targeted or excluded: English, French, German, Japanese, Korean, Portuguese, Russian, Spanish and Traditional Chinese.

### Version {#version}

For example, if a page does not appear correctly in [!DNL Internet Explorer] version 11 or earlier, create an audience that excludes those versions. Set up a rule where the browser type equals [!DNL Internet Explorer] and add a second rule where the version is less than or equal to 11.

Only major versions can be entered in the text field. The specified version includes any minor version of that release. For example, if version 10 is specified, visitors on version 10.1 are also included.

### Audiences created using the [!DNL Target] UI {#ui}

The following settings can be used going forward:

* **For browser matches [!DNL Apple]**: **[!UICONTROL Mobile]** > **[!UICONTROL Device Vendor]** **[!UICONTROL matches]** [!DNL Apple]

  ![Apple](/help/main/r-release-notes/assets/apple.png)

* **For browser matches tablet**: **[!UICONTROL Mobile]** > **[!UICONTROL is Tablet]** > **[!UICONTROL true]**

  ![mobile is tablet](/help/main/r-release-notes/assets/is-tablet.png)

* **For browser matches iPad**: **[!UICONTROL Mobile]** > **[!UICONTROL Device Marketing Name]** **[!UICONTROL matches]** [!DNL iPad] with an And container with **[!UICONTROL Mobile]** > **[!UICONTROL Is Tablet]** is [!DNL true]

  ![iPad](/help/main/r-release-notes/assets/ipad.png)

* **For browser matches iPhone**: **[!UICONTROL Mobile]** > **[!UICONTROL Device Marketing Name]** **[!UICONTROL matches]** [!DNL iPhone] with an And container with **[!UICONTROL Mobile]** > **[!UICONTROL Is Mobile Phone]** is [!DNL true]

  ![iPhone](/help/main/r-release-notes/assets/iphone.png)

Many other settings are possible, for example when conditions are negated. Examples of negated conditions include the following:

* **For browser does not match iPhone**: **[!UICONTROL Mobile]** > **[!UICONTROL Device Vendor]** **[!UICONTROL does not match]** **[!UICONTROL Apple]** with an Or container with **[!UICONTROL Mobile]** > **[!UICONTROL Is Mobile Phone]** is **[!UICONTROL false]**

  ![Not mobile phone](/help/main/r-release-notes/assets/mobile-phone-false.png)

* **For browser does not match iPad**: **[!UICONTROL Mobile]** > **[!UICONTROL Device Vendor]** **[!UICONTROL does not match]** **[!UICONTROL Apple]** with an Or container with **[!UICONTROL Mobile]** > **[!UICONTROL Is Tablet]** is **[!UICONTROL false]**

  ![Not tablet](/help/main/r-release-notes/assets/tablet-false.png)

### Audiences created using profile scripts {#profile-scripts}

If `user.browserType` is used in legacy [!DNL Target Classic] audiences or in profile scripts, make the following changes:

* **BrowserType is iPhone:** Replace `user.browserType=="iphone"` with `profile.mobile.deviceVendor == "Apple" && profile.mobile.isMobilePhone`.
* **BrowserType is not iPhone:** Replace `user.browserType!="iphone"` with `profile.mobile.deviceVendor != "Apple" || !profile.mobile.isMobilePhone`.
* **BrowserType is iPad:** Replace `user.browserType=="ipad"` with `profile.mobile.deviceVendor == "Apple" && profile.mobile.isTablet`.
* **BrowserType is not iPad:** Replace `user.browserType!="ipad"` with `profile.mobile.deviceVendor != "Apple" || !profile.mobile.isTablet`.

## Training video {#training-video}

+++ Creating audiences

This video includes information about using audience categories:

* Create audiences
* Define audience categories

>[!VIDEO](https://video.tv.adobe.com/v/17392)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-browser.md}}
