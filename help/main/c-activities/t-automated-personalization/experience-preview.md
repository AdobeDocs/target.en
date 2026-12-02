---
keywords: experience preview;experience urls;generate urls;view experience urls
description: Learn how to use experience preview URLs for Adobe [!DNL Target] Automated Personalization activities to see experience content directly on your site before the activity is live.
title: How Can I Use Experience Preview URLS in Automated Personalization Activities?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="See what's included in Target Premium."
feature: Automated Personalization
role: User
level: Intermediate
exl-id: 9f329b8a-5f86-4cae-a3be-eed24fa0a9cd
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: f0055dd2-93f3-4ac8-9abc-d69d4ed2d977
    internal-label: Automated personalization
---
# Preview Automated Personalization activities with experience preview URLs {#experience-preview}

>[!BEGINSHADEBOX]

**On this page:** Learn how to generate experience preview URLs for **[!UICONTROL Automated Personalization]** activities to view the experiences on your site before the activity is live.

>[!ENDSHADEBOX]

Experience preview URLs can be generated for [!DNL Target] **[!UICONTROL Automated Personalization]** activities to see experience content directly on your site before the activity is live for preview and QA purposes. Experience preview URLs bypass targeting to force viewing of a particular experience.

>[!NOTE]
>
>You can create experience preview URLs for other types of [!DNL Target] activities. However, the process is slightly different. For more information, see [Activity QA](/help/main/c-activities/c-activity-qa/activity-qa.md#section_1C59BAA247B247BDB125D1BE8EAD4547).

Use experience preview URLs to share experiences with team members and to QA experiences across browsers and environments, without creating a separate QA activity. This feature is particularly useful if a site is complex, or if your security policies do not allow the site to be viewed in a simulator. 

1. Create an [Automated Personalization activity](/help/main/c-activities/t-automated-personalization/create-ap-activity.md#create-ap-activity) or click the activity to open it.

   The activity does not have to be live to preview an experience.

1. On the activity Overview page, click the three vertical dots, then click **[!UICONTROL View Experience URLs]**.

1. Review and/or specify your URLs.

   * If you are using the **[!UICONTROL Visual Experience Composer]** (VEC), the default URL you specified for the activity is entered automatically and a link is generated for each experience in your activity. You can change this URL and add others, if desired. 
   * If you are using the **[!UICONTROL Form-Based Experience Composer]**, no default URL is entered automatically. If you have not previously created experience preview URLs, click **Add New URL**. You must specify all URLs you want to preview as well as a name for each URL.

   You can add multiple URLs, which is useful when running a multi-page test or a template test and you want to preview the activity on more than one page.

   A modal window displays links to your experiences on your site to get a "true preview" of the experiences outside of the [!DNL Target] VEC. You must share the links from the message to share the preview. Clicking a link and then copying the resulting URL from the page will not work because the URL contains a parameter that only displays the page correctly when you access the page from the link in the message. Instead, copy the text in the modal window and email the whole text to your team.

1. Click **[!UICONTROL Generate All]**, then click each experience to preview it.

   If you then make changes to the experience, make sure to generate new preview links for your team by returning to the modal window and clicking **Renew Links** to get new links.

   >[!NOTE]
   >
   >Preview links open in new tabs and require that the pop-up blocker on your browser is disabled. 

1. Click each experience name to preview the activity.

   The page opens, displaying the activity.

1. Click **[!UICONTROL Done]** to return to the activity summary.

## Considerations {#example_9F2B333BC63143FF99AE331F57E8BA4C}

**Generating Experience Preview URLs**

* The experience preview URL is not impacted by traffic division between experiences. 
* Audience-level targeting does not affect the preview. 
* You can automatically generate a maximum of 300 experience URLs per activity. After that, you must generate the URLs manually. 
* Depending on the number of experiences, it can take up to five minutes to generate the URLs. Do not close the dialog or the generated URLs are lost. 
* The preview links generated are valid for two months. After this time, you must regenerate your preview URLs. 
* You must regenerate any time an experience is changed.

**Sharing Experience Preview URLs**

* You can preview an experience even if you are not part of the targeted audience. 
* You can share experience preview URLs with colleagues who do not have access to [!DNL Adobe Target].

**Viewing Experiences with Experience Preview URLs**

* The preview functions for any saved activity, as long as the page has not changed. 
* The experience preview URL is available whether the activity is active or inactive. 
* You cannot preview an experience that is in **[!UICONTROL Draft]** status.
* Reporting is not impacted by viewing experience preview URLs.

**Troubleshooting Experience Preview URLs**

* If you are not able to see the preview in the new tab (due to browser cache), try refreshing two or three times or copy the link and open it in new browser, new session, or in a private-browser mode.

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-t-automated-personalization-experience-preview.md}}
