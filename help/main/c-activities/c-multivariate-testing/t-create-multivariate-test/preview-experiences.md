---
keywords: multivariate;mvt;preview;experiences
description: Learn how to preview each experience in a [!UICONTROL Multivariate Test] (MVT) activity in [!DNL Adobe Target] using the [!UICONTROL Visual Experience Composer] (VEC).
title: How Can I Preview Experiences for a [!UICONTROL Multivariate Test] (MVT)?
feature: Multivariate Tests
role: User
level: Intermediate
exl-id: 33c3ef24-eb58-437b-bae5-fdca25317c25
TQID: 'https://experienceleague.adobe.com/IswPThtgoGod4lcCbHWbsSp6-cTzhI6hi0CvTZ1al9A'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: b934e7cf-c07f-5a64-924b-3c9da8413e3d
    internal-label: Multivariate Tests
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
---
# Preview experiences for a [!UICONTROL Multivariate Test] {#preview-mvt-experiences}

>[!BEGINSHADEBOX]

**On this page:** Learn how to preview each experience of a **[!UICONTROL Multivariate Test]** in the **[!UICONTROL Visual Experience Composer]**, and how to exclude or include experiences.

>[!ENDSHADEBOX]

A **[!UICONTROL Multivariate Test]** (MVT) in [!DNL Adobe Target] compares multiple experiences on a page, so it is helpful to preview the page with each experience. The preview shows how the offers combine in each experience, so that you can decide whether to exclude an experience before the test goes live.

1. In the **[!UICONTROL Visual Experience Composer]** (VEC), click **[!UICONTROL Preview]**, then click the **[!UICONTROL Show Experiences]** icon ( ![Show Experiences icon](/help/main/assets/icons/WebPages.svg) ) to display the list of all experiences in the left frame.

    ![Change Image Offer menu](../assets/multivariate-5.png)

1. Click a specific experience in the list to view that experience.

1. (Optional) To exclude or include experiences, click the **[!UICONTROL Manage Content]** icon ( ![Manage Content icon](/help/main/assets/icons/Experience.svg) ) to display the **[!UICONTROL Manage Content]** dialog box.

1. You might choose to exclude an experience that shows conflicting variations or an experience that is not aesthetically balanced. Then do one of the following:

   * To exclude one experience, click the **[!UICONTROL More Actions]** icon ( ![More Actions icon](/help/main/assets/icons/MoreSmallList.svg) ) next to the experience, then click **[!UICONTROL Exclude]**.
   * To exclude multiple experiences, select the check boxes for the experiences, then click **[!UICONTROL Exclude]**.
   * To include multiple experiences that were excluded, select the check boxes for the experiences, then click **[!UICONTROL Include]**.

>[!NOTE]
>
>When creating multivariate tests, you can exclude more than 10 percent of experiences from the test, provided you acknowledge the warning that you must then use offline reporting for analysis.

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-c-multivariate-testing-t-create-multivariate-test-preview-experiences.md}}
