---
keywords: flicker,pre-hide,prehiding,personalization,implementation,anti-flicker,VEC,visual experience composer
description: Learn how content pre-hiding reduces flicker by hiding only the regions that active Adobe Target personalization will change, using an account-level setting, a lightweight page library, and per-activity controls.
title: Content pre-hiding for personalized experiences
feature: Administration & Configuration
role: Admin
level: Intermediate
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
---
# Content pre-hiding for personalized experiences {#content-pre-hiding}

>[!BEGINSHADEBOX]

**On this page:** Learn how content pre-hiding reduces flicker, and how to enable it for an account and for individual activities.

>[!ENDSHADEBOX]

When a visitor loads a page, default content can appear briefly and then be replaced by personalized content from [!DNL Adobe Target]. This visible switch is often called **flicker**, and it is a common experience issue for personalization programs.

Content pre-hiding manages flicker by hiding only the parts of the page that the activities personalize during page loading, so customers see less flicker and less empty screen time.

## How content pre-hiding works

Content pre-hiding works from the account default through the page implementation and the per-activity choices:

1. Content pre-hiding is enabled for the account to set the global default. It is off by default. For more information, see [Enable content pre-hiding for the account](#content-pre-hiding-enable-account).
1. The Content pre-hiding library is added to the `<head>` of all the pages where personalization activities run.
1. [!DNL Target] builds a rule set from live **[!UICONTROL Visual Experience Composer]** and **[!UICONTROL Enhanced Experience Composer]** activities. The rule set lists the selectors and regions that delivery may change. **[!UICONTROL Form-Based Composer]** activities, custom code, and redirect experiences are not supported.
1. The library fetches that rule set from the Adobe CDN and pre-hides the matching elements only while personalized content is still loading.
1. In **[!UICONTROL Goals & Settings]**, **[!UICONTROL Content pre-hiding]** can be disabled for individual activities, but only if it is enabled at the account level. For more information, see [Enable content pre-hiding for an activity](#content-pre-hiding-activity).

## Enable content pre-hiding for the account {#content-pre-hiding-enable-account}

>[!IMPORTANT]
>
>Only an **Administrator** can enable content pre-hiding for the instance.

Content pre-hiding is off for the instance until it is enabled. Use **[!UICONTROL Administration]** > **[!UICONTROL Implementation]** to turn on the feature, set the defaults, and access the download for the implementation team.

1. In [!DNL Target], click **[!UICONTROL Administration]** > **[!UICONTROL Implementation]**.
1. From the **[!UICONTROL Content pre-hiding]** menu, enable the Content pre-hiding option.

   ![](assets/content-pre-hiding-1.png)

1. If needed, update the **[!UICONTROL Pre-hiding timeout]** in seconds.
1. Click **[!UICONTROL Save]** to apply the flicker management settings to the instance.
1. Click **[!UICONTROL Download]**, and then add the file to the page `<head>` so that it loads before [!DNL at.js] or the [!DNL Web SDK]. For complete implementation instructions, see [Content pre-hiding SDK](https://experienceleague.adobe.com/en/docs/target-dev/developer/client-side/prehide-sdk).

   ![](assets/content-pre-hiding-2.png)

The instance now uses the saved content pre-hiding and timeout settings as the default for the activities that opt in.

## Enable content pre-hiding for an activity {#content-pre-hiding-activity}

With pre-hiding enabled for the instance, each activity can opt in or out in **[!UICONTROL Goals & Settings]**. The activities that have pre-hiding enabled are included in the targeted behavior when they are live. [!DNL Target] then builds a lightweight rule set from the live activities authored in the **[!UICONTROL Visual Experience Composer]** (VEC), describing the selectors and areas that delivery can change.

When creating or editing an activity:

1. Open the activity to enable the pre-hiding option for.
1. Click the **[!UICONTROL Edit activity]** drop-down and select **[!UICONTROL Edit Goals & Settings]**.

   ![](assets/content-pre-hiding-3.png)

1. From the **[!UICONTROL Content pre-hiding]** menu, toggle on the **[!UICONTROL Enable content pre-hiding]** option to opt the activity in or out of pre-hiding.

   ![](assets/content-pre-hiding-4.png)

1. Click **[!UICONTROL Save & Close]**.

After the activity is saved, and as activities go live or are deactivated, the rule set is updated so that pre-hiding stays aligned with what is actually delivering, without edits to the page code for each launch. On the visitor side, the library retrieves the rule set from the Adobe CDN on each page load and pre-hides the matching elements only when needed until personalized content is ready.

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-content-pre-hiding.md}}
