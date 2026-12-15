---
keywords: audience;audience rules;create audience;creating audience
description: Learn how to create customized audiences and save them to the [!DNL Adobe Target] [!UICONTROL Audiences] library for use in activities.
title: How Do I Build Audiences?
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 59057461-d958-4d38-9725-53aacbe1f7eb
TQID: https://experienceleague.adobe.com/-t5UqbGCl2EwCyScCq1B8X9bWxQQYWSd0e7RBoUoYQg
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
# Build audiences in [!DNL Target] {#create-audience}

>[!BEGINSHADEBOX]

**On this page:** Learn how audience rules work and how to create an audience, or copy an existing one, and save it to the **[!UICONTROL Audiences]** library.

>[!ENDSHADEBOX]

Customized audiences saved to the [!DNL Adobe Target] **[!UICONTROL Audiences]** library can be reused in any activity. An existing audience can also be copied and edited to create a similar audience, and multiple audiences can be [combined](/help/main/c-target/combining-multiple-audiences.md).

## How audience rules work {#audience-rules}

Audiences are defined by rules that determine who is included or excluded from a [!DNL Target] activity. An audience definition can include multiple rules, and each rule can include multiple parameters. Complex audience definitions use the boolean operators AND and OR to combine rules and parameters, which gives detailed control over which site visitors are counted as activity entrants.

| Operator | A potential audience member is included as an entrant when | Example |
| --- | --- | --- |
| AND | The visitor meets *all* defined conditions. | With an OS rule AND a browser rule, only visitors using both the defined OS *and* the defined browser are included in the activity. |
| OR | The visitor meets *any* single defined condition. | With multiple mobile rules connected by OR, visitors meeting *any* of the defined criteria are included in the activity. |

Both boolean operators can be mixed to create complex rules, but operators at the same rule level must match. The user interface automatically applies the correct operator.

For example, the following rule targets visitors who use either [!DNL Chrome] *or* [!DNL Firefox] on a [!DNL Windows] computer:

![Create audience](assets/audience_create.png)

>[!NOTE]
>
>Be careful to avoid creating rules that exclude all potential audience members. For example, it is not possible for someone to visit a page using [!DNL Chrome] *and* [!DNL Firefox] simultaneously.

## Create an audience {#create}

Create an audience to define once who should see an experience, and to reuse that definition in other activities from the **[!UICONTROL Audiences]** library.

1. Click **[!UICONTROL Audiences]** in the top menu bar.

   ![audiences_list image](assets/audiences_list.png)

1. From the **[!UICONTROL Audiences]** list, choose one of the following options:

   * **Create a new audience:** Click **[!UICONTROL Create Audience]**.
   * **Copy an existing audience:** Click the **[!UICONTROL More Actions]** icon ( ![More Actions icon](/help/main/assets/icons/MoreSmallListVert.svg) ) for the audience to copy, then click **[!UICONTROL Duplicate]**. The copy can then be edited to create a similar audience.

1. Type a unique, descriptive audience name and an optional description. Audience names must follow these rules:

   | Rule | Characters |
   | --- | --- |
   | Names cannot start with | `=  +  -  !  @` |
   | Names cannot contain any of the following character sequences | `;=  ;+  ;-  ;@  ,=  ,+  ,-  ,@  ["  "]  ['  ]'` |

1. Drag and drop the desired attributes from the **[!UICONTROL Attributes]** list on the left to the audience builder pane.

   ![Drag and drop attributes](assets/drag-attribute.png)

   Each rule type has its own parameters. For more information, see [Categories for audiences](/help/main/c-target/c-audiences/c-target-rules/target-rules.md#get-started-categories).

1. Define the rule parameters.

   For example, the following audience targets visitors from Utah using the [!DNL Macintosh] operating system.

   ![Utah/Macintosh audience](assets/adience-builder.png)

1. (Optional) Continue adding and defining the desired attributes.

   To create another container, click **[!UICONTROL Add container]** or drag another attribute into the audience builder pane. Then adjust the operator (AND or OR) in the drop-down list.

1. Click **[!UICONTROL Done]**.

   Newly created audiences appear in the list after a few seconds of processing delay. If the audience does not display immediately, search for it or refresh the list.

## Training video {#training-video}

+++ Creating audiences

This video includes information about creating audiences:

* Create audiences
* Define audience categories

>[!VIDEO](https://video.tv.adobe.com/v/17392)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-create-audience.md}}
