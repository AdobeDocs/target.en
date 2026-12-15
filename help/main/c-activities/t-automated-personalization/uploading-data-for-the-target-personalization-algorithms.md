---
keywords: Automated Personalization;ap;upload data;offline data;personalization algorithm;auto target;auto-target;best practices
description: Learn how to upload offline data when building personalization models in [!DNL Adobe Target] [!UICONTROL Automated Personalization] (AP) and [!UICONTROL Auto-Target] activities.
title: How Can I Upload Data for Personalization Algorithms?
feature: Automated Personalization, Auto-Target
role: Developer, User
level: Intermediate, Experienced
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="See what's included in Target Premium."
exl-id: c750e0e5-8ebd-49a2-9705-05f593aaf0b9
TQID: 'https://experienceleague.adobe.com/B1vwWrii4DfQzXftwcmgzbhBkDAZFo5mDRn3a7dULj0'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: fff07a91-d479-45f4-ae95-9762e79b1b7c
    internal-label: Shared audiences
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
  - id: db15a02f-03cd-46fe-a53e-02064cdeadfa
    internal-label: Auto target
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
---
# Upload data for the [!DNL Target] personalization algorithms {#upload-data-personalization}

>[!BEGINSHADEBOX]

**On this page:** Learn how to send offline and custom data to the **[!UICONTROL Automated Personalization]** and **[!UICONTROL Auto-Target]** algorithms, and the best practices to follow.

>[!ENDSHADEBOX]

Offline data, such as CRM information or customer churn propensity scores, can be incredibly valuable when you build personalization models in [!DNL Adobe Target] **[!UICONTROL Automated Personalization]** (AP) and **[!UICONTROL Auto-Target]** activities.

There are several ways to input data in the **[!UICONTROL Automated Personalization]** (AP) and **[!UICONTROL Auto-Target]** personalization algorithms. In addition to the methods in [Methods to get Data into Target](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html){target=_blank}, [!DNL Experience Cloud] shared audiences (**[!UICONTROL Adobe Analytics]**, [!DNL Audience Manager]) and in-activity reporting audiences are also used in the [!DNL Target] algorithms.

For information about the data automatically collected and used by the **[!UICONTROL Automated Personalization]** and **[!UICONTROL Auto-Target]** personalization algorithms, see [Automated Personalization Data Collection](/help/main/c-activities/t-automated-personalization/ap-data.md).

## Best practices {#section_DE96C7B7D114491DBB67FB5B7DA3D37B}

Follow these best practices when you upload data for the [!DNL Target] personalization algorithms:

* The more high-quality data that is available to the [!DNL Target] personalization algorithms, the better the quality of the resulting models in your **[!UICONTROL Automated Personalization]** and **[!UICONTROL Auto-Target]** activities.
* Limit the use of multiple profile scripts or attributes that serve the same purpose.
* Do not pass a unique ID, such as a session ID, if it is not needed.
* Review what data [!DNL Target] automatically collects ([Data Collection for Target Personalization Algorithms](/help/main/c-activities/t-automated-personalization/ap-data.md)) so that you do not send duplicate information. For example, [!DNL Target] uses IP addresses to determine the ZIP codes of visitors. It is not necessary to pass this information as a separate variable.
* Do not pass multiple values in the same attribute or variable. If multiple variables are concatenated, the [!DNL Target] personalization algorithms treat each string as a unique value, which reduces the value of the information for personalization.
* Use a memorable and meaningful naming convention to make your [Personalization Insights Reports](/help/main/c-reports/c-personalization-insights-reports/personalization-insights-reports.md) more understandable.

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-t-automated-personalization-uploading-data-for-the-target-personalization-algorithms.md}}
