---
keywords: audience;audience rules;create audience;creating audience;activity only;activity-only;adhoc
description: Learn how to create activity-only audiences in Adobe Target that are used only in one activity.
title: Create an activity-only audience
feature: Audiences
role: User
level: Intermediate
exl-id: 5fe0507a-75d1-47bc-a941-8c8eeeaf3b75
TQID: https://experienceleague.adobe.com/IWQT8Lw7uXxY8znUlzOIB-92M2sdjvMj91Ut-gAvZVU
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
---
# Create an activity-only audience {#activity-only-audience}

>[!BEGINSHADEBOX]

**On this page:** Learn how to create an audience that is used only in one activity, and what to consider when working with activity-only audiences.

>[!ENDSHADEBOX]

Activity-only audiences are created in the [!DNL Adobe Target] three-step guided workflow while creating an activity. These ad hoc audiences can be reused within the same activity, but they are not stored in the **[!UICONTROL Audiences Library]**, so other activities cannot use them.

Activity-only audiences provide the following benefits:

* They are useful when an audience is needed only once. They keep the **[!UICONTROL Audiences Library]** from being cluttered with audiences that are never used again.
* They are not visible in the **[!UICONTROL Audiences Library]**, so they are shielded from unwanted changes by others in the organization.

## Create an activity-only audience {#create}

Create an activity-only audience when the audience is needed only in one activity, so that it is not stored in the **[!UICONTROL Audiences Library]** and cannot be changed by others in the organization.

1. While creating an [activity](/help/main/c-activities/activities.md), on the **[!UICONTROL Targeting]** page, select your audience and click **[!UICONTROL Replace Audience]** from the right-pane menu.

   ![Replace Audience option](assets/edit_audience.png)

1. Click **[!UICONTROL Create Audience]**.

1. Click **[!UICONTROL This activity only]**.

   ![This activity only option](assets/activity-only-aud.png)

1. Type a descriptive audience name.

1. Drag and drop the desired attributes into the audience builder.

   Rules make it possible to limit the audience to a subset of the site visitors. Each rule type has its own parameters. For more information, see [Categories for audiences](/help/main/c-target/c-audiences/c-target-rules/target-rules.md#get-started-categories).

1. Click **[!UICONTROL Done]**.

## Considerations {#considerations}

Keep the following information in mind when working with activity-only audiences.

### Where activity-only audiences are created {#where-created}

* Activity-only audiences can be created in the **[!UICONTROL Visual Experience Composer]** (VEC) or in the **[!UICONTROL Form-Based Experience Composer]**. This functionality replaces refinement rules in previous versions of [!DNL Target].
* Refinements for existing activities are migrated to activity-only audiences.
* The type of an audience (library or activity-only) cannot be changed after the audience is saved.

### Status and visibility {#status}

* Activity-only audiences have a status of **[!UICONTROL Used]** or **[!UICONTROL Unused]**. Unused activity-only audiences display until the activity is saved. If an audience is left unused when the activity is saved, a warning message states that unused activity-only audiences will be deleted.
* The audience definition details can be viewed on a pop-up card accessed from the audience picker, without opening the audience.

### Combine audiences and exclude rules {#combine-exclude}

* Multiple audiences can be [combined](/help/main/c-target/combining-multiple-audiences.md#combine-audiences) to create activity-only audiences.
* Activity-only audiences do not support exclude rules. The following alternatives allow the use of exclude rules:

  * [Create and use a library audience](/help/main/c-target/c-audiences/create-audience.md) instead of an activity-only audience.
  * [Combine multiple](/help/main/c-target/combining-multiple-audiences.md#combine-audiences) (up to 20) library audiences into an activity-only audience. When combining audiences, include and exclude rules in individual library audiences can be used even when the combined audience is saved as an activity-only audience.

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-creating-activity-only-audience.md}}
