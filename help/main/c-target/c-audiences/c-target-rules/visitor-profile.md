---
keywords: visitor profile;target visitor profile
description: Learn how to create audiences in [!DNL Adobe Target] to target visitors who meet specific profile parameters such as new or returning visitor, category affinity, and more.
title: Visitor Profile
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: aca45b80-660d-4b8e-a0d7-84627b8fd77b
TQID: https://experienceleague.adobe.com/lGNJLzHHa7aBUY3ZzJUU-9I8aPNsZgye1zmnN2mGHc4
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
# Visitor Profile {#visitor-profile}

>[!BEGINSHADEBOX]

**On this page:** Learn how to create audiences that target visitors who meet specific profile parameters.

>[!ENDSHADEBOX]

The [!UICONTROL Visitor Profile] category of the audience builder in [!DNL Adobe Target] targets visitors who meet specific profile parameters, such as new or returning visitor, category affinity, and more. Visitor profile parameters are passed via the mbox (profile).

1. In the [!DNL Target] interface, click **[!UICONTROL Audiences]** > **[!UICONTROL Create Audience]**.

1. Name the audience and add an optional description.

1. Drag and drop **[!UICONTROL Visitor Profile]** into the audience builder pane.

   ![Visitor Profile category in the audience builder](assets/target_visitor_profile.png)

1. Click **[!UICONTROL Select]**, and then select one of the following options. New or returning visitors can be targeted, or all users can be included.

   * **[!UICONTROL New Visitor]**
   * **[!UICONTROL Returning Visitor]**
   * **[!UICONTROL In Other Tests]**
   * **[!UICONTROL Not In Other Tests]**
   * **[!UICONTROL First Page of Session]**
   * **[!UICONTROL Not First Page of Session]**
   * **[!UICONTROL Category Affinity]**

   A visitor profile is created in the local edge memory for each mbox call with new `mboxPC`. After 30 minutes of inactivity, the profile is saved to the [!DNL Target] database and is accessible from other edges.

   When a site visitor logs in mid-session and gets a `3rdpartyId`, all previously loaded profile attributes tied to the `3rdPartyId` are immediately available.

   Custom profile parameters and `user.` parameters can also be targeted. Choose the parameter to use to target the activity. If the desired parameter does not display, the parameter has not been fired by an mbox.

   ![Visitor Profile category in the audience builder](assets/target_visitor_profile_2.png)

1. (Optional) Set up additional rules for the audience.
1. Click **[!UICONTROL Done]**.

## Training video {#training-video}

+++ Creating audiences

This video includes information about using audience categories:

* Create audiences
* Define audience categories

>[!VIDEO](https://video.tv.adobe.com/v/17392)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-visitor-profile.md}}
