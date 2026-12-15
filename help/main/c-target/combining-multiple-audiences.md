---
keywords: audience;audience rules;combine audiences;exclusion;add exclusion;exclude;combining audiences;adhoc audience;ad hoc audience
description: Learn how to combine multiple audiences (including Adobe Experience Cloud audiences and [!DNL Target] audiences) on the fly to create ad hoc audiences.
title: Can I Combine Multiple Audiences to Create a New Audience?
feature: Audiences
role: User
level: Intermediate
exl-id: 1d9bff9c-f63b-4e15-9809-71b046158b71
TQID: https://experienceleague.adobe.com/Y46Mlx-YgD1-N5U9tC4stYJeS0SfOpTJ87TAhTrSPQc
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
# Combine multiple audiences {#combine-audiences}

>[!BEGINSHADEBOX]

**On this page:** Learn how to combine multiple audiences on the fly to create an ad hoc audience, and where to start the combination in an activity.

>[!ENDSHADEBOX]

Combine multiple audiences (including [!DNL Adobe Experience Cloud], [!DNL Adobe Experience Platform] and [!DNL Target] audiences) on the fly to create ad hoc audiences. Exclusion rules can also be created, and audiences can be excluded from a rule.

>[!NOTE]
>
>The [!DNL Adobe Experience Platform] source is available to all [!DNL Target] customers using the [Adobe Experience Platform Web SDK](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/aep-web-sdk.html?lang=en){target=_blank}. Audiences available from [!DNL Adobe Experience Platform] can be used as is or combined with existing audiences, as explained on this page.
>
>For more information, see [Use audiences from Adobe Experience Platform](/help/main/c-target/c-audiences/audiences.md#aep).

For example, a "New Visitors" audience and a "Chrome Users" audience can be combined for a specific activity to target new visitors using Chrome browsers. Instead of creating a third audience and storing it in the **[!UICONTROL Audiences]** library, the two audiences can be combined during activity creation or while editing an existing activity.

As another example, all loyalty customers can be targeted by including a specific [!DNL Audience Manager] audience for loyalty status and combining it with a [!DNL Target] audience made up of people who signed up for the loyalty program during the current session. Combining these two audiences is easier than creating a third, permanent audience.

Up to 20 audiences can be combined using AND and OR operators. Combined audiences can be created and used in various places throughout the [!DNL Target] UI.

## Combine audiences {#combine}

Combine audiences on the **[!UICONTROL Add Audience]** page to create an ad hoc audience that is not stored in the **[!UICONTROL Audiences]** library. For the places from which this page opens, see [Open the Add Audience page](#open-add-audience).

1. On the **[!UICONTROL Add Audience]** page, click **[!UICONTROL Combine Multiple Audiences]** in the top-right corner.

   ![Step Result](assets/combine_multiple_audiences2.png)

1. Drag and drop the **[!UICONTROL Audiences]** you want to combine.

   ![Step Result](assets/combine_multiple_audiences1.png)

1. Provide a descriptive name for the combined audience, then click **[!UICONTROL Done]**.

### Add an audience to a section {#add-to-section}

Use drag-and-drop functionality to add audiences within an existing section as a level 2 building block.

For example, to include Safari users in the combined audience of the previous example, search for and drag the "Safari Browser" audience into the "Firefox Browser" box on the right side, as in the following example:

![combine_multiple_audiences3 image](assets/combine_multiple_audiences3.png)

The operator between the two browser-type audiences is "AND." Select the **[!UICONTROL And]** drop-down list and change it to "OR" to create a new combined audience for new visitors using either Firefox or Safari. Be careful to avoid creating rules that exclude all potential audience members. For example, it is not possible for someone to visit a page using Firefox and Safari simultaneously.

>[!NOTE]
>
>The operator (AND or OR) must remain the same as audiences are combined. Operators cannot be mixed.

### Add an exclusion to a rule {#add-exclusion}

To add an exclusion to a rule, click **[!UICONTROL Exclude]**.

![combine_multiple_audiences3a image](assets/combine_multiple_audiences3a.png)

Drag and drop an audience. For example, to exclude United States visitors from new visitors, drag the Market: United States audience into the box.

This combined audience includes all new visitors to the site (excluding those from San Francisco) using Safari or Firefox.

### Exclude an audience from a rule {#exclude-audience}

To exclude an audience from a rule, click **[!UICONTROL Exclusion]** > **[!UICONTROL Exclude this Audience]**.

For example, a combined audience can include all new visitors to the site, excluding those using Firefox. Excluding visitors using Firefox is easier and quicker than creating a combined audience that explicitly includes multiple browsers (Safari, Chrome and Internet Explorer) but does not include Firefox.

## Open the [!UICONTROL Add Audience] page {#open-add-audience}

The **[!UICONTROL Add Audience]** page opens from several places in an activity. After it opens, continue with [Combine audiences](#combine).

### While creating an activity {#open-creating}

An ad hoc combined audience can be created on the **[!UICONTROL Targeting]** page of the activity during the three-step guided workflow.

1. While creating an [activity](/help/main/c-activities/activities.md), on the **[!UICONTROL Targeting]** page, click the three vertical ellipses, then click **[!UICONTROL Replace Audience]**.

   ![Step Result](assets/edit_audience.png)

### For use in metric targeting {#open-metric}

An ad hoc combined audience can be created on the **[!UICONTROL Goals & Settings]** page of the activity to use in metric targeting. The following steps create targeting based on conversion using a combined audience.

1. While editing or creating an [activity](/help/main/c-activities/activities.md), on the **[!UICONTROL Goals & Settings]** page, select **[!UICONTROL Conversion]** for the success metric, then select **[!UICONTROL Viewed an Mbox]** as the action.

1. Select the desired mbox in the **[!UICONTROL Search mbox]** field.

   ![combine_multiple_audiences4 image](assets/combine_multiple_audiences4.png)

1. Click the gear icon, then click **[!UICONTROL Add Audience Targeting]**.

1. Click the **[!UICONTROL Add Audience/Targeting Condition]** link to display the **[!UICONTROL Add Audience]** dialog box.

   ![combine_multiple_audiences5 image](assets/combine_multiple_audiences5.png)

### For use in reporting {#open-reporting}

An ad hoc combined audience can be created on the **[!UICONTROL Goals & Settings]** page of the activity to use in reporting.

1. While editing or creating an [activity](/help/main/c-activities/activities.md), on the **[!UICONTROL Goals & Settings]** page, click the **[!UICONTROL Add Audience]** icon to display the **[!UICONTROL Add Audience]** page.

   ![combine_multiple_audiences6 image](assets/combine_multiple_audiences6.png)

### While editing an activity {#open-editing}

An ad hoc combined audience can be created while editing an existing activity.

1. Open the activity for editing in one of the following ways:

   * From the **[!UICONTROL Activities]** page, hover over the desired activity, then click the **[!UICONTROL Edit]** icon.
   * Click the desired activity to open it, then click **[!UICONTROL Edit Activity]**.

1. Click **[!UICONTROL Configure]** > **[!UICONTROL Audiences]** > **[!UICONTROL Multiple Audiences]**.

   ![Configure > Audiences > Multiple Audiences](assets/combine_multiple_audiences7.png)

1. Click the more options icon (three vertical ellipses) next to the current audience of the activity, then click **[!UICONTROL Change Audience]**.

   ![Change Audience](assets/combine_multiple_audiences8.png)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-combining-multiple-audiences.md}}
