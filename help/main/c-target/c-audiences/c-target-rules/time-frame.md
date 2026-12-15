---
keywords: time frame;start date;end date;start/end dates;timeframe;target schedule;week parting;day parting;parting
description: Learn how to use start and end dates and times to target users who visit your site during a specific time frame.
title: Can I Target Visitors Who Visit My Site at Specific Times?
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 814d545d-baee-4f8b-a2ed-ed68fceaeb7f
TQID: https://experienceleague.adobe.com/EilEXJtLuzmytW8OmhGbhOTfsVxx4WuTKfT6zgmFYdc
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
# [!UICONTROL Time Frame] {#time-frame}

>[!BEGINSHADEBOX]

**On this page:** Learn how to target visitors who access a site during a specific time frame, and how to set recurring patterns with Week and Day Parting.

>[!ENDSHADEBOX]

The [!UICONTROL Time Frame] category of the audience builder adds start and end dates and times in [!DNL Adobe Target] to target users who visit a site during a specific time frame. Week and Day Parting options create recurring patterns for audience targeting.

## Create an audience for a time frame {#create}

Create the audience to show content only during a specific period, or on specific days of the week and times of the day.

1. In the [!DNL Target] interface, click **[!UICONTROL Audiences]** > **[!UICONTROL Create Audience]**.

1. Name the audience and add an optional description.

1. Drag and drop **[!UICONTROL Time Frame]** into the audience builder pane.

   ![target_timeframe_dialog image](assets/target_timeframe_dialog.png)

1. Specify the **[!UICONTROL Start]** and **[!UICONTROL End]** dates and times for the audience.

   Leave the start date empty to start targeting according to the schedule of the activity. Leave the end date empty to continue targeting until the end date and time of the activity.

   Both the start and end dates can also be left empty. This functionality makes it possible to use the same audience in multiple activities (without making a copy of the audience) while controlling the start and end dates at the activity level.

   >[!NOTE]
   >
   >Consider the following:
   >
   >* The time zone for the start and end dates is displayed as GMT +/- NN:NN, where NN:NN is the offset from GMT and reflects the account-level time zone rather than the visitor's time zone. For example, the time zone of California is displayed as GMT -08:00.
   >
   >* [!DNL Target] time audiences do not take into account Daylight Saving Time (DST) changes. Audiences must be re-saved manually to account for DST changes.

1. (Conditional) Click **[!UICONTROL Set frequency]** to set recurring patterns, including days of the week and times.

   ![Week and Day Parting](assets/week_and_day_parting.png)

   The **[!UICONTROL Frequency]** options can be used, for example, to display a "Chat Now" option to visitors only during the days and hours that a call center is staffed.

   Select one or more days of the week, then set the start and end times. Click **[!UICONTROL Add frequency]** to specify additional patterns.

   >[!NOTE]
   >
   >The time zone for **[!UICONTROL Week and Day Parting]** is displayed as GMT +/- NN:NN, where NN:NN is the offset from GMT and reflects the account-level time zone rather than the visitor's time zone. For example, the time zone of California for Pacific Daylight Time is displayed as GMT -07:00.

1. (Optional) Set up additional rules for the audience.

   Step 5 can be repeated for each rule.

1. Click **[!UICONTROL Done]**.

## Example {#example}

Using the [combined, ad hoc audiences feature](/help/main/c-target/combining-multiple-audiences.md#combine-audiences), low-spenders can be targeted with specific content during the three days leading up to Black Friday, and with other content after Black Friday.

## Training video {#training-video}

+++ Creating audiences

This video includes information about using audience categories:

* Create audiences
* Define audience categories

>[!VIDEO](https://video.tv.adobe.com/v/17392)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-time-frame.md}}
