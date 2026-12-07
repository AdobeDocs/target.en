---
keywords: targeting;mobile;target mobile;deviceatlas;iphone;iphone models;device atlas;displaywidth;display width;display height;type of device;displayheight;phone;tablet;device model
description: Learn how to create audiences in [!DNL Adobe Target] to target mobile devices.
title: Can I Target Visitors Based on Mobile Options?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: 73d5c80c-bfa2-4806-8c04-652781b70bf2
TQID: https://experienceleague.adobe.com/oCyCtd21XayR3G4ClrQwyqcrgyxS4nmUONE-iIwavOY
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
---
# Mobile {#mobile}

>[!BEGINSHADEBOX]

**On this page:** Learn how to target mobile devices in an audience, how mobile targeting works, and what to consider when targeting specific devices.

>[!ENDSHADEBOX]

The [!UICONTROL Mobile] category of the audience builder targets mobile devices based on parameters such as mobile device, type of device, device vendor, screen dimensions and more.

For example, to show different content to users who visit a page using a phone than to users who visit using a computer, select the **[!UICONTROL Mobile]** audience, then select the **[!UICONTROL Is Mobile Phone]** option. Specific details that are important for the activity can then be added, such as the type of phone and the size of the screen (in pixels).

## Create an audience that targets mobile devices {#create}

Create the audience to show different content to visitors based on the device they use.

1. In the [!DNL Target] interface, click **[!UICONTROL Audiences]** > **[!UICONTROL Create Audience]**.

1. Name the audience and add an optional description.

1. Drag and drop **[!UICONTROL Mobile]** into the audience builder pane.

1. Click **[!UICONTROL Select]**, then select one of the following options. More than one mobile device property can be chosen, and multiple selections are joined with an OR operator.

   * Device Marketing Name
   * Device Model
   * Device Vendor
   * Is Mobile Device
   * Is Mobile Phone
   * Is Tablet
   * OS
   * Screen Height (px)
   * Screen Width (px)

   >[!NOTE]
   >
   >Targeting by mobile device carrier is available in the [Geo settings](/help/main/c-target/c-audiences/c-target-rules/geo.md#geo).

1. (Optional) Set up additional rules for the audience.

1. Click **[!UICONTROL Done]**.

The following illustration shows an audience targeting visitors using devices manufactured by Google that are mobile devices.

![Target mobile devices](assets/target_mobile.png)

## How mobile targeting works {#how-it-works}

Mobile targeting is delivered by [DeviceAtlas](https://deviceatlas.com/device-data/user-agent-tester), a service of DotMobi. DeviceAtlas is a comprehensive database of mobile devices built on data compiled from numerous sources, including manufacturers and network operators. This data is then verified, cross-referenced and validated to build a large and accurate mobile device database.

Device detection is accomplished by analyzing User-Agent strings. Some device manufacturers, such as Apple, disable this functionality by not providing enough information in the UA. For example, Apple devices do not share device model-specific tokens in the UA. As a result, it is not possible to detect iPhone models (such as iPhone 12 Pro, iPhone 12 and iPhone 11 Pro Max) using a simple keyword-based method.

### Parameters collected for Apple devices {#apple-parameters}

To detect iPhones and other Apple devices accurately, [!DNL Target] collects additional data using the following parameters:

| Parameter | Type | Description |
|--- |--- |--- |
|devicePixelRatio|String|Ratio between physical pixels and device-independent pixels (dips) on the browser. For example, "1.5" or "2"|
|screenOrientation|String|The device and the browser's JavaScript engine support Device Orientation. Can be Landscape or Portrait.|
|webGLRenderer|String|Browser renderer of the graphics driver.|

>[!NOTE]
>
>Customers using the Mobile SDK do not need to do anything to apply this functionality. Customers using at.js must [upgrade to at.js version 1.5.0](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/target-atjs-versions.html){target=_blank} (or later).

Customers who are using a custom integration (not using at.js or the Mobile SDK) can collect these parameters themselves and pass them as mbox parameters.

## Considerations {#considerations}

Consider the following information when targeting mobile devices.

### Targeting devices running iOS 12.2 or later

Due to the new changes introduced in iOS 12.2, creating an audience with rules defined by **[!UICONTROL Device Marketing Name]** and **[!UICONTROL Device Model]** that specify iPhone Models is impacted. [!DNL Target] can no longer target users who have iPhones with iOS 12.2 (or later) installed on them. However, if those users do not have iOS 12.2 (or later), then the iPhone Model targeting continues to work correctly.

The iOS 12.2 (or later) update does not affect the identification of the following models, because these models do not support upgrading to iOS 12.2: iPhone, iPhone 3G, iPhone 3GS, iPhone 4, iPhone 4s, iPhone 5, iPhone 5c, iPad, iPad 2, iPad / Retina display, iPad Retina (4th Generation), iPod Touch 4, and iPod Touch 5.

### Targeting devices running Safari 14.0.2 (or later)

When using mobile rules to target devices running Safari version 14.0.2 (or later) on macOS, due to a known issue involving Apple's user agents and DeviceAtlas, [!DNL Target] incorrectly identifies Safari on Mac and iPad devices. This issue will be addressed in the future.

### Custom scripts that overwrite the user agent {#custom-scripts-overwrite-user-agent}

Mobile device targeting relies on the User-Agent string, so any custom script on the page that modifies `navigator.userAgent` before [!DNL Target] reads it can cause device targeting to fail.

If a website has a custom script that listens for all events instead of the specific event it needs, the script could unintentionally intercept a [!DNL Web SDK] event and overwrite `navigator.userAgent`. As a result, [!DNL Target] receives incorrect device information instead of the actual device of the visitor, and the expected experience is not delivered.

If mobile device targeting is not behaving as expected, check whether any custom scripts or event listeners on the page modify `navigator.userAgent`, and scope those listeners as narrowly as possible so that they do not unintentionally intercept [!DNL Target] or Web SDK events.

## Training video {#training-video}

+++ Creating audiences

This video includes information about using audience categories:

* Create audiences
* Define audience categories

>[!VIDEO](https://video.tv.adobe.com/v/17392)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-mobile.md}}
