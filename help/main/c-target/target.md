---
keywords: Targeting;audiences
description: Learn how to use audiences in Adobe Target to display different content and experiences to specific groups of visitors.
title: Get started with audiences
feature: Audiences
role: User
level: Beginner
exl-id: 5c52ddf1-11e1-4b99-9f74-1af03190136a
TQID: https://experienceleague.adobe.com/SWnY6R7U3OXq9cVN5CHruKswSDX-z6fX51QSmBIfWDw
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
# Get started with audiences {#get-started-audiences}

>[!BEGINSHADEBOX]

**On this page:** Learn what audiences are and how [!DNL Target] uses them to display the right content to the right people.

>[!ENDSHADEBOX]

Audiences in [!DNL Adobe Target] target different content and experiences to specific groups of visitors, which optimizes web marketing by displaying the right messages to the right people at the right time.

An audience is a group of similar activity entrants who see a targeted activity. The members of an audience have the same characteristics, such as new visitors, returning visitors, or returning visitors from California. Audiences can also be rule-based. A rule-based audience is based on information gathered about the visitor, such as the visitor's location, browser, operating system, mobile device, or other data.

When a visitor lands on a page where an activity is set up, [!DNL Target] determines whether the visitor qualifies as a member of an audience that has been identified for the activity:

* If the visitor is identified as part of a target audience, [!DNL Target] determines which experience to display, based on the criteria defined during activity creation. By default, traffic is split evenly between experiences, but a percentage target can be specified for each experience.
* If the visitor cannot be identified as a member of a target audience, the visitor is shown default content and is not included in the reports for that activity.

To show the same content to everyone, but break out reporting data by group, use segment filters instead of audiences.

## Training video {#training-video}

+++ Activity targeting (2:13)

This video includes information about setting up targeting and audiences:

* Assign an audience to an activity
* Throttle traffic up or down
* Select the traffic allocation method
* Allocate traffic between different experiences

>[!VIDEO](https://video.tv.adobe.com/v/17385)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-target.md}}
