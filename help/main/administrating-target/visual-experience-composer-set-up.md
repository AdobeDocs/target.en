---
keywords: visual experience composer;vec;default url;enhanced experience composer;eec;mixed content;experience snapshots;mobile viewport;css;css selectors
description: Learn how to configure the Adobe [!DNL Target] Visual Experience Composer (VEC) by specifying its general settings, mobile viewport configuration, and CSS selectors.
title: Configure the Visual Experience Composer (VEC)
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: cf6c9ece-6745-477e-81ac-a3e9a9fddb09
TQID: https://experienceleague.adobe.com/E1ck4-aG4txqaFLs3t3-8bN-BQIoY8stRASTRJfhZMY
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: b1d5cd6a-4ed3-43f6-9a52-2721acea1129
    internal-label: Troubleshooting
  - id: c011fe9c-b94b-4a88-93d8-f2acece55112
    internal-label: Administration
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Configure the Visual Experience Composer (VEC) {#vec-set-up}

>[!BEGINSHADEBOX]

**On this page:** Learn how to set the account-wide defaults of the **[!UICONTROL Visual Experience Composer]**: the general settings, the mobile viewports, and the CSS selectors.

>[!ENDSHADEBOX]

Use the **[!UICONTROL Visual Experience Composer]** tab under **[!UICONTROL Administration]** to set account-wide defaults for the [!DNL Adobe Target] **[!UICONTROL Visual Experience Composer]** (VEC). These settings apply whenever authors build or preview experiences in the VEC.

To open the configuration page, click **[!UICONTROL Administration]** > **[!UICONTROL Visual Experience Composer]**.

>[!NOTE]
>
>Settings on this page apply to the entire [!DNL Target] account.

## General settings {#general-settings}

In the **[!UICONTROL General Settings]** section, configure the defaults used when opening the VEC.

![General Settings section](/help/main/administrating-target/assets/general-settings.png)

The following settings are available:

* **Default URL:** The default page, such as the home page, that the **[!UICONTROL Visual Experience Composer]** opens whenever an experience is set up for a new activity. If no default URL is set, a URL must be entered for each activity when it is created.
* **Enable Enhanced Experience Composer:** Allows editing on iFrame-busting sites and sites with mixed content. Some sites might not be compatible with the enhanced version. Deselect this option to revert to the original **[!UICONTROL Visual Experience Composer]**. Activity delivery on sites is not affected by this choice. The **[!UICONTROL Enhanced Experience Composer]** is not supported in [!DNL Safari]. For more information, see [Troubleshooting the Visual Experience Composer](/help/main/c-experiences/c-visual-experience-composer/r-troubleshoot-composer/troubleshoot-composer.md). The **[!UICONTROL Enhanced Experience Composer]** can also be enabled at the activity level. See [Learn how to enable the Enhanced Experience Composer at the activity level](/help/main/c-experiences/c-visual-experience-composer/experience-composer-best-practices.md).
* **Load Mixed Content:** Enables mixed content while opening a website with the **[!UICONTROL Enhanced Experience Composer]** (EEC). Enabling this option avoids the extra overhead of loading static resources through [!DNL Target] proxy servers. This option is helpful, for example, in the following cases:
  * The Content Security Policy (CSP) headers of the site allow loading mixed content without proxy servers when the EEC is enabled.
  * An HTTP website faces increased load time in the EEC, because JavaScript, images, and so forth take longer to load through the proxy.
* **Generate experience snapshots in the activity flow diagram:** Generates thumbnails of the experiences in the activity workflow diagram. Disabling snapshots might result in faster performance for some users.

## Mobile viewport configuration {#mobile-viewport-configuration}

>[!NOTE]
>
>The **[!UICONTROL Mobile Viewport Configuration]** settings are a [Target Premium](/help/main/c-intro/intro.md#premium) feature.

Add devices to use when previewing experiences. Each device has an associated audience.

![Mobile Viewport Configuration section](/help/main/administrating-target/assets/mobile-viewport-configuration.png)

Use the following steps to add a mobile viewport:

1. Click **[!UICONTROL Add]**.
1. Specify a descriptive name for the mobile viewport, specify the width and height, and select the desired operating system.
1. Click **[!UICONTROL Save]**.

For preview and audience details, see [Learn how to use mobile viewports for responsive experiences](/help/main/c-experiences/c-visual-experience-composer/mobile-viewports.md).

## CSS selectors {#css}

Specify how [!DNL Target] generates CSS selectors.

![CSS Selectors section](/help/main/administrating-target/assets/css-selectors.png)

These options help [!DNL Target] understand the structure of the site to generate better CSS selectors for content delivery. By default, [!DNL Target] generates selectors based on element IDs on the page. If the site uses few IDs, or duplicates IDs on the same page, using classes might be a better option.

One or both of the following options can be chosen:

* **Use element IDs:** Deselect this option if the same ID is used for multiple elements or if the element ID might change on page load.
* **Use element classes:** By default, [!DNL Target] only uses element IDs. However, if the page is designed to use classes to identify elements, such as a page built with [!DNL Adobe Experience Manager], also select **[!UICONTROL Use element classes]**. Selector accuracy is generally highest when using IDs, lower when using classes, and lowest when neither option is selected. Test the page in the VEC to confirm that selectors are correct.

  The setting can be overridden per activity by clicking the **[!UICONTROL Settings]** gear icon and selecting **[!UICONTROL CSS Selectors]**, which is useful when sites in the same account are configured differently. Per-activity overrides are not available in **[!UICONTROL Automated Personalization]** or **[!UICONTROL Multivariate Testing]** activities. For selector behavior and troubleshooting, see [Element selectors used in the Visual Experience Composer](/help/main/c-experiences/c-visual-experience-composer/vec-selectors.md).

## Training video {#training-video}

+++ Account Preferences (7:33)

The [!DNL Target] **[!UICONTROL Administration]** menu UI (formerly **[!UICONTROL Setup]**) has been redesigned to provide improved performance, reduce the maintenance time required when releasing new features, and improve the user experience across the product. The information in the following video is generally correct, but options might be in slightly different locations. Updated videos will be posted soon.

This video describes the account settings available in [!DNL Target Standard].

>[!VIDEO](https://video.tv.adobe.com/v/17379)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-visual-experience-composer-set-up.md}}
