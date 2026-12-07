---
keywords: audience;propensity;profile attribute;compare;comparison;create audience;creating audience
description: Learn how to define an audience to compare two profile attributes.
title: Can I Compare Two Profile Attributes for Use in Audiences?
feature: Audiences
role: User
level: Intermediate
exl-id: 033e90f1-5a05-4fce-a520-68826860a908
TQID: https://experienceleague.adobe.com/ri17ME4xHa-HoBjcwOg4fnG7QwIoy2r9Pa3-tB-ECJ8
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
---
# Create a profile attribute comparison audience {#profile-attribute-comparison-audience}

>[!BEGINSHADEBOX]

**On this page:** Learn how to define an audience that dynamically compares the values of two profile attributes.

>[!ENDSHADEBOX]

Define an audience in [!DNL Adobe Target] to compare two profile attributes, either for the [Audiences library](/help/main/c-target/c-audiences/audiences.md) or as an [activity-only audience](/help/main/c-target/creating-activity-only-audience.md). Operators such as greater than, less than or equal to dynamically compare the values of two different profile attributes.

>[!NOTE]
>
>This functionality is available for the [**[!UICONTROL Visitor Profile]**](/help/main/c-target/c-audiences/c-target-rules/visitor-profile.md#visitor-profile) category only.

## When to use a profile attribute comparison {#when-to-use}

If one of the rules of an audience uses the **[!UICONTROL Visitor Profile]** category, the rule can be based on a specific value of a visitor profile attribute, or it can compare the value of that attribute to another visitor profile attribute.

For example, a furniture company has uploaded two customer propensity scores into [!DNL Target]:

* Likelihood to buy dining room furniture in the next 90 days
* Likelihood to buy living room furniture in the next 90 days

An audience can be defined as the propensity to buy dining room furniture being greater than the propensity to buy living room furniture. [!DNL Target] then dynamically compares the dining room and living room propensity scores of a specific visitor to determine whether that visitor qualifies for this audience.

For more information, see [Methods to get data into Target](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html){target=_blank}.

## Create a profile attribute comparison audience {#create}

Create the audience to compare two attributes of the visitor profile dynamically, so that visitors qualify based on how their own values relate to each other.

1. Click **[!UICONTROL Audiences]** > **[!UICONTROL Create Audience]**.
1. Name the audience and add an optional description.
1. Drag and drop **[!UICONTROL Visitor Profile]** into the audience builder pane.
1. From the **[!UICONTROL Visitor Profile]** drop-down list, choose an attribute.

   ![Propensity Score 1](assets/propensity_score_1.png)

1. Choose the evaluator.

   ![Propensity Score 2](assets/propensity_score_2.png)

1. From the **[!UICONTROL Choose Comparison Type]** drop-down list, choose **[!UICONTROL Attribute]**.

   The "static value" comparison type compares the visitor profile attribute to specific values.

   ![Propensity Score 3](assets/propensity_score_3.png)

   >[!NOTE]
   >
   >The default visitor profile categories, for example New Visitor or Returning Visitor, support only the static value option. The dynamic comparison options are not available for default categories. Other examples where the dynamic comparison options are not available include "First page of session," "Not in other tests," "Not first page of session," and "Category Affinity."

1. Choose the additional attribute to compare to the initial attribute.

   ![propensity_score_4 image](assets/propensity_score_4.png)

1. Click **[!UICONTROL Done]**.

## Training video {#training-video}

+++ Comparing profile attributes

Watch the following video for more information and a scenario in which this feature can be used:

>[!VIDEO](https://video.tv.adobe.com/v/23218/)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-creating-a-profile-attribute-comparison-audience.md}}
