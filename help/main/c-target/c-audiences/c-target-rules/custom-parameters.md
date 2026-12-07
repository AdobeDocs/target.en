---
keywords: custom parameters;target custom parameters;targetpageparams;targeting mbox parameters
description: Learn how to pass custom parameters to [!DNL Adobe Target] for use in audiences.
title: Can I Target Visitors Based on Custom Parameters?
feature: Audiences
role: User, Developer
level: Intermediate
exl-id: f0669888-6b9e-4738-9ed4-0418ea56fffa
TQID: https://experienceleague.adobe.com/IiMsTLXIYWfd8vXInIfyQtFZ4RDNTe28bPfvqFgi77U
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
# Custom parameters {#custom-parameters}

>[!BEGINSHADEBOX]

**On this page:** Learn how to create an audience based on custom parameters passed to [!DNL Adobe Target], and what to consider when targeting them.

>[!ENDSHADEBOX]

Custom parameters are mbox parameters in [!DNL Adobe Target]. Any mbox parameters passed to mboxes, or passed with the `targetPageParams` function, appear in the **[!UICONTROL Custom]** category for use in audiences. For more information, see [Pass parameters to a global mbox](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/global-mbox/pass-parameters-to-global-mbox.html){target=_blank}.

When creating a custom audience based on an mbox parameter, `mboxParameter` no longer prompts for `mboxName`. The mbox name is now optional. This change makes it possible to use parameters from multiple mboxes or to reference a parameter that has not yet been recorded on the edge.

## Create an audience based on a custom parameter {#create}

Create the audience to target visitors based on the value of an mbox parameter, regardless of which mbox passes it.

1. In the [!DNL Target] interface, click **[!UICONTROL Audiences]** > **[!UICONTROL Create Audience]**.

1. Name the audience and add an optional description.

1. Drag and drop **[!UICONTROL Custom]** into the audience builder pane, then select the desired parameter in one of the following ways:

   * Select a parameter name from the list, start typing the first characters of the parameter name, or type the full parameter name.
   * If the mbox name is known but not the parameter name, use the **[!UICONTROL Filter by]** drop-down list to filter on a known mbox passing the desired parameter.

   With either selection method, there is no link between the mbox and the parameter. The audience works based on the parameter across all mboxes that pass that parameter. If an existing audience is edited, the filtering criteria displays with the mbox name that was supplied during creation.

   >[!NOTE]
   >
   >The mbox selected from the **[!UICONTROL Filter By]** drop-down list is not saved on activity creation. This option only filters the parameters based on the selected mbox.

1. Choose an evaluator:

   * To compare values: Contains (case insensitive), Does not contain (case insensitive), Equals, Does not equal, Is greater than, Is greater than or equal to, Is less than, Is less than or equal to, Start with, Ends with.
   * To check whether a parameter or its value exists: Parameter is present, Parameter is not present, Parameter value is present, Parameter value is not present, Parameter or value is not present.

    ![Custom parameter audience](assets/custom.png)

1. Enter each value on a new line.

1. (Optional) Set up additional rules for the audience.

1. Click **[!UICONTROL Done]**.

## Audience definition card {#definition-card}

The [definition details pop-up card](/help/main/c-target/c-audiences/audiences.md#section_11B9C4A777E14D36BA1E925021945780) of the audience shows the parameter name in the **[!UICONTROL Rules]** section. There is no reference to the mbox used for filtering.

>[!NOTE]
>
>For custom audiences created before the [!DNL Target] 18.5.1 release (May 22, 2018), mbox names do not display in the definition pop-up card of the audience. Save the custom audience again to show the mbox name in the card.

## Considerations {#considerations}

* Audiences and activities are evaluated for a specific mbox. For example, if the global mbox passes a certain parameter, but the regional mbox does not, the activity or audience targeting that parameter is not qualified for on the regional mbox.
* Targeting is not evaluated on internal mbox parameters, such as mboxPC, mboxSession, mbox3rdPartyId, mboxMCSDID, mboxMCAVID, mboxMCGVID, mboxCount, mboxId and mboxVersion.

## Training video {#training-video}

+++ Creating audiences

This video includes information about using audience categories:

* Create audiences
* Define audience categories

>[!VIDEO](https://video.tv.adobe.com/v/17392)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-custom-parameters.md}}
