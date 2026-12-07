---
keywords: Targeting;traffic sources;target traffic sources;target search engine;search engine;landing page;target landing page;referring landing page
description: Learn how to create audiences in Adobe Target that target visitors based on the search engine or landing page that refers them to the site.
title: Traffic Sources
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 61902d29-36ea-4d9a-8650-f6f6690a545b
TQID: https://experienceleague.adobe.com/rRGb2gG1f43Y3lapuZlQMdVYx7cc-fe1IMCjLS2km5I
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
# Traffic Sources {#traffic-sources}

>[!BEGINSHADEBOX]

**On this page:** Learn how to create audiences that target visitors based on the search engine or landing page that refers them to the site.

>[!ENDSHADEBOX]

The [!UICONTROL Traffic Sources] category of the audience builder in [!DNL Adobe Target] targets visitors based on the search engine or the referring landing page that brings them to the site. The referring landing page is the page that the visitor clicked from to reach the current site this session. For example, if the visitor clicked an ad on Google and it leads to the `adobe.com` home page, the referring landing page is `google.com`.

Multiple traffic sources can be combined to create a complex targeting rule.

1. In the [!DNL Target] interface, click **[!UICONTROL Audiences]** > **[!UICONTROL Create Audience]**.
1. Name the audience and add an optional description.
1. Drag and drop **[!UICONTROL Traffic Sources]** into the audience builder pane.

   ![Traffic Sources category in the audience builder](assets/target_traffic_source.png)

1. Click **[!UICONTROL Select]**, and then select one of the following options:

   * **[!UICONTROL From Baidu]**
   * **[!UICONTROL From Bing]**
   * **[!UICONTROL From Google]**
   * **[!UICONTROL From Yahoo]**
   * **[!UICONTROL Referring Landing Page: URL]**
   * **[!UICONTROL Referring Landing Page: Domain]**
   * **[!UICONTROL Referring Landing Page: Query]**

   Depending on the selection, additional information (evaluator and values) might be required.

   ![Traffic Sources category in the audience builder](assets/target_traffic_source_2.png)

1. (Optional) Set up additional rules for the audience.
1. Click **[!UICONTROL Done]**.

## Training video {#training-video}

+++ Creating audiences

This video includes information about using audience categories:

* Create audiences
* Define audience categories

>[!VIDEO](https://video.tv.adobe.com/v/17392)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-traffic-sources.md}}
