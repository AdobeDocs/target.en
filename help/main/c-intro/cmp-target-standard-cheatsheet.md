---
keywords: Target Standard;faq;frequently asked questions;cheat sheet;cheatsheet
description: Explore frequently asked questions about using the features in Adobe [!DNL Target], with links to more information.
title: Target optimization and personalization FAQ
feature: Overview
role: User
level: Beginner, Intermediate
exl-id: 75e29d2a-78e7-40aa-b134-36a7cc8b3ed8
TQID: 'https://experienceleague.adobe.com/ZLjNWdMjyDhOM4i7SzNGKZ5izqeusWmDLLNWG1HBaFg'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Target optimization and personalization FAQ {#target-faq}

>[!BEGINSHADEBOX]

**On this page:** Find answers to frequently asked questions about [!DNL Adobe Target] features, with links to more information.

>[!ENDSHADEBOX]

This FAQ answers common questions about optimizing experiments, personalizing experiences, and finding helpful resources in [!DNL Adobe Target]. Each answer links to the topics that provide deeper insights.

## General information {#general}

+++ Where can I find information about the updated [!DNL Target] UI and Visual Experience Composer (VEC)?

The user interface is arranged in a logical and user-friendly format to help get the most out of [!DNL Target]. The following brief overview introduces [!DNL Target] and the VEC and provides links for more in-depth information and step-by-step instructions.

For more information, see [Understand the [!DNL Target] UI](/help/main/c-intro/understand-the-target-ui.md).

+++

+++ How can I see how other customers have leveraged [!DNL Target] for better results?

Explore real-world [customer success stories](https://www.adobe.com/in/marketing-cloud/target/resources.html#x) to see how organizations use [!DNL Target] to boost optimization, personalize experiences, and achieve measurable business outcomes.

+++

+++ Where can I learn about the latest [!DNL Target] features?

The following release notes cover the [!DNL Target] releases:

* **Latest release:** [[!DNL Target] release notes (current)](/help/main/r-release-notes/release-notes.md) describe new features, enhancements, and bug fixes.
* **Upcoming releases:** [[!DNL Target] release notes (prerelease)](/help/main/r-release-notes/target-release-notes.md) preview what is coming next.
* **Previous versions:** [Release notes for previous releases](/help/main/r-release-notes/release-notes-for-previous-releases.md) list historical updates and changes.

+++

+++ Does [!DNL Adobe] have a Community/Forum where I can find answers and more information about [!DNL Target]?

The [Target Community Forum](https://experienceleaguecommunities.adobe.com/t5/adobe-target/ct-p/adobe-target-community){target=_blank} connects [!DNL Target] practitioners. Members share expertise, ask questions, and collaborate with others who use [!DNL Target] to drive personalization and experimentation. A thriving community depends on active participation, so contributing insights and experiences helps others succeed.

+++

+++ Which browsers does [!DNL Target] support?

The [Supported Browsers](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/supported-browsers.html){target=_blank} matrix has more details. Support has two aspects: the [!DNL Target Standard] and [!DNL Target Premium] interface, and the end-user browser support on desktop and devices.

[!DNL Safari] is supported for the [!DNL Target] interface. Form-based activities can be created in [!DNL Safari] with all functionality except the **[!UICONTROL Visual Experience Composer]** (VEC) and the **[!UICONTROL Enhanced Experience Composer]** (EEC), which are not supported in [!DNL Safari]. To edit experiences in the VEC or EEC, use [!DNL Google Chrome].

+++

## Activities {#activities}

+++ Can I perform a statistically rigorous activity to find a winning and losing experience while using a control experience?

Use [A/B Testing](/help/main/c-activities/t-test-ab/test-ab.md#test-ab) (Manual Targeting option) along with the [Sample Size Calculator](/help/main/c-activities/t-test-ab/sample-size-determination.md#section_6B8725BD704C4AFE939EF2A6B6E834E6) for best results.

+++

+++ How do I know when to stop an activity?

Stopping activities prematurely can result in wrong conclusions. For more information, see [common pitfalls and how to avoid them](/help/main/c-activities/t-test-ab/common-ab-testing-pitfalls.md#section_DF01A97275E44CA5859D825E0DE2F49F) and [How long should you run an A/B Test?](/help/main/c-activities/t-test-ab/sample-size-determination.md)

+++

+++ How can I perform an activity if the time-window is small and can I optimize for my goal as I test?

See [reports to determine the winning experience](/help/main/c-activities/automated-traffic-allocation/determine-winner.md#interpret-auto-allocate-reports).

+++

+++ Can I perform an activity with a level of personalization as an integral part of the activity?

The [Auto-Target](/help/main/c-activities/auto-target/auto-target-to-optimize.md) activity type provides this level of personalization.

+++

+++ How can I know which type of activity best fits my needs?

The [Target Activities Guide](/help/main/c-activities/target-activities-guide.md) explains the scenarios where each of the options provided by [!DNL Target] makes sense. Also consider [Recommendations activities](/help/main/c-recommendations/recommendations.md).

+++

+++ How can I discover which combinations of elements on my page contribute to its success and to what degree each element helps?

[Full Factorial Multivariate (MVT) activities](/help/main/c-activities/c-multivariate-testing/multivariate-testing.md#get-started-mvt) with Element contribution analysis show which combinations of elements contribute to success. Note that the traffic requirement increases with MVT activities.

+++

+++ Can I run an activity spanning multiple pages where the page structure is different? Can I apply offers at different locations (for example, the checkout funnel)?

The [Multi-page activity feature](/help/main/c-experiences/c-visual-experience-composer/multipage-activity.md#multipage-activity) allows using multiple pages within experiences.

+++

+++ How can I ensure that once a goal (Primary or Secondary) has been reached, a user never enters the activity again and instead sees a different activity going forward?

The [Advanced Settings](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_E2FE441AFB324E498793ABB025ED9974) option available with every goal makes this possible. The options decide what happens after a user reaches the goal and how the counting is incremented.

For this case, choose "Increment Count, Release User & Bar from Reentry" along with "Default/Other Activity Content". The other options are also worth checking.

+++

+++ Can I create a chain of goals as a funnel for reporting and analysis? For example, can Goal B count only when the user has achieved Goal A?

The **[!UICONTROL Metrics Dependency]** feature provides this. To set it up, [add dependencies on other success metrics](/help/main/c-activities/r-success-metrics/success-metrics.md#section_7CE95A2FA8F5438E936C365A6D43BC5B). Options such as "Reached" and "Not Reached" can be combined in multiple ways to create any combination needed.

+++

+++ How can I be clear as to how to set up an activity to achieve my objectives?

[Goals](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md) define how an activity is set up to achieve its objectives.

Start by identifying what to optimize on: **[!UICONTROL Revenue]**, **[!UICONTROL Conversion]**, or **[!UICONTROL Engagement]**. Each of these options is available in the goals section. For each of them, define the action that a user takes on the site to qualify that the goal has been reached.

This is done with the **[!UICONTROL Primary Goal]** setting in Step 3 of the three-part guided workflow. Additional goals can also be added, which improves reporting.

+++

+++ Can I schedule an activity to start and end at a fixed time?

Use the [Scheduling feature in the [!UICONTROL Goals & Settings]](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_DCBDC354261F420EBD4B43EA34947BAC) step of the three-part activity workflow by specifying the start and end dates.

Remember to activate the activity, because only live activities adhere to the specified schedule. After the end date is reached, the activity goes into the **[!UICONTROL Ended]** state.

+++

+++ Can I make a change to just the Targeting step and not go through the entire three-step guided workflow for editing?

[Enter the desired step directly from the [!UICONTROL Activity Overview] page](/help/main/c-activities/edit-activity.md#section_176180DAD17E40CEA441903F39E0AA1C), and then exit the step with the **[!UICONTROL Save and Close]** option.

+++

+++ Can I stay on a particular step, keep modifying the activity (offer text or custom code, for example), and then perform QA in another tab?

Yes. [Use the [!UICONTROL Save] option to make incremental changes without leaving the step](/help/main/c-activities/edit-activity.md#section_29EE2ECA6B88473A8F9AC5600FFBB174).

+++

+++ How can I preview and QA an activity I just created?

Use the [QA Mode feature](/help/main/c-activities/c-activity-qa/activity-qa.md) to perform QA. Links can be shared with the QA team, and the activity can be tested end-to-end, including reporting, to be sure that it works as intended and as tested after it is live.

+++

+++ How can I use the decisioning power of [!DNL Target] to receive an experience or offer for Single Page Applications (SPAs) or server-side integrations?

Use [form-based activities](/help/main/c-experiences/form-experience-composer.md#form-experience-composer) with [JSON offers](/help/main/c-experiences/c-manage-content/create-json-offer.md#create-json-offers).

+++

+++ Can I set the priority order of a few activities?

Use the **[!UICONTROL Priority]** setting on Step 3 of the [!DNL Target] three-part guided workflow (the **[!UICONTROL Goals & Settings]** page) to [define the priority of the activities](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_DCBDC354261F420EBD4B43EA34947BAC).

There are two options:

* Default, with three levels (Low, Medium, High)
* Custom, with a range from 0 to 999. For Custom, enable the **[!UICONTROL Fine-Grained Priorities]** feature (**[!UICONTROL Administration]** > **[!UICONTROL Visual Experience Composer]**).

+++

## Audiences {#audiences}

+++ Can I create an audience segment in an activity that is specific to the activity? Such an audience should not be created in the Audience Library because there is no reuse.

The [Activity-Only Audience feature](/help/main/c-target/creating-activity-only-audience.md#concept_A6BADCF530ED4AE1852E677FEBE68483) defines audiences that are local to the activity.

+++

+++ How can I target users based on their locations?

[Geo audiences](/help/main/c-target/c-audiences/c-target-rules/geo.md#concept_5B4D99DE685348FB877929EE0F942670) target users based on location. The page also describes the accuracy levels of this feature.

+++

+++ Can I target users based on some of the attributes on the page in the session?

The best way is to use mboxes and [custom audiences](/help/main/c-target/c-audiences/c-target-rules/custom-parameters.md#concept_C4C6E00D7C5A4BE9B72D471DB2E3027B) to deliver the right experience.

+++

+++ Can I deliver experiences based on visitor attributes across multiple visits? Can I randomly split the traffic in two buckets?

The [Profile Scripts feature](/help/main/c-target/c-visitor-profile/profile-parameters.md#concept_8C07AEAB0A144FECA8B4FEB091AED4D2) is a powerful way to personalize experiences, although it requires writing code.

+++

+++ Can I start an activity with a smaller number of visitors?

Use the percentage allocation controls in [Step 2 of the Target three-part guided workflow (Targeting page)](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-audience.md#select-audience) to decide how to set up the activity.

+++

## Experiences {#experiences}

+++ Can I run an activity on multiple pages where the page structure is common?

[Template Rules](/help/main/c-experiences/c-visual-experience-composer/temtest.md#similar-pages) include many similarly structured pages in the activity while the experience is still created on the single URL provided.

+++

+++ How can I avoid the "allow your browser to load scripts" message when I load my page in the Visual Experience Composer (VEC)?

The message appears because the site has mixed content, which means that it fetches both HTTP and HTTPS resources. Request that the IT team move to HTTPS completely.

Until then, follow the instructions in [Enabling Mixed Content in Your Browser](/help/main/c-experiences/c-visual-experience-composer/r-troubleshoot-composer/mixed-content.md#mixed-content) to allow the browser to load mixed content. The message is a security feature of most modern browsers.

+++

+++ Can I try the Visual Experience Composer (VEC) on my site even though the [!DNL Target] at.js library has not yet been deployed?

Try loading the page with the [Enhanced Experience Composer](/help/main/c-experiences/c-visual-experience-composer/experience-composer-best-practices.md#enable-eec).

+++

+++ Why is my site not loading within the Visual Experience Composer (VEC)?

Try the [troubleshooting information](/help/main/c-experiences/c-visual-experience-composer/r-troubleshoot-composer/troubleshoot-composer.md#troubleshoot-composer). If none of these approaches work, contact [Adobe Support](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

The [form-based approach](/help/main/c-experiences/form-experience-composer.md#form-experience-composer) can also unblock the work. The [Enhanced Experience Composer](/help/main/c-experiences/c-visual-experience-composer/experience-composer-best-practices.md#enable-eec) can be useful as well, and the IT department might have to [allowlist Adobe proxy servers](/help/main/c-experiences/c-visual-experience-composer/experience-composer-best-practices.md#vec-best-practices).

+++

+++ I have a responsive site. While creating an activity, how can I be sure that I am considering key devices?

Use the [Mobile Viewports](/help/main/c-experiences/c-visual-experience-composer/mobile-viewports.md#mobile-viewports) feature. Note that it works only when the **[!UICONTROL Enhanced Experience Composer]** is enabled.

+++

+++ I have multiple domains. One domain needs the Enhanced Experience Composer enabled, while the others need it disabled. How can I do this?

Use the [Enhanced Experience Composer option at the activity level](/help/main/c-experiences/c-visual-experience-composer/experience-composer-best-practices.md#enable-eec) to override the default setting (**[!UICONTROL Administration]** > **[!UICONTROL Visual Experience Composer]**).

+++

+++ Why do I not see an option to swap images?

Contact Adobe to [ensure that the account is set up for Scene7](/help/main/administrating-target/scene7-settings.md#task_37AD0768EFBA4E588955FE3D5DD670A5). Once the account is provisioned, images can be swapped with other images.

+++

+++ I want to test two different experiences, for example Flat discount versus Percentage discount, and target them properly (different locale text or currency for people coming from different countries). How can I do this?

Use the [Multiple Experience Versions feature](/help/main/c-activities/t-test-ab/t-test-create-ab/target-experience-to-multiple-audiences.md#use-case). Note the nuances around delivery in such tests.

+++

+++ How can I see what modifications I made in the Visual Experience Composer (VEC)?

The [Code Editor](/help/main/c-experiences/c-visual-experience-composer/c-vec-code-editor/vec-code-editor.md#vec-code-editor) always shows the changes. The **[!UICONTROL Modifications]** tab shows the CSS Selector or mbox applied to the offer.

The CSS Selector is a Sizzle Selector. This section can be used to make minor modifications or to delete certain offers quickly.

+++

+++ I want to deliver JavaScript as part of the experiment or activity, either to modify dynamic elements on the fly or to send a call to a third-party solution. How can I do this?

One way is to use the [Custom Code Editor](/help/main/c-experiences/c-visual-experience-composer/c-vec-code-editor/vec-code-editor.md#vec-code-editor). The JavaScript entered in the editor is delivered with the experience, either in the head or at the top of the body, depending on the need.

+++

+++ Why can I not go past the log-in page within the Visual Experience Composer (VEC), or reach a page buried deep within the site for which I do not have a specific URL?

Use the **[!UICONTROL Compose]** and **[!UICONTROL Browse]** features to navigate to the page of choice and start creating the experience.

![Design and browse toggles](/help/main/c-experiences/c-visual-experience-composer/assets/design-browse-mode.png)

+++

+++ I am a former [!DNL Target Classic] user. Can I leverage my mboxes for certain use cases?

Use the [form-based approach](/help/main/c-experiences/form-experience-composer.md#form-experience-composer) to create activities.

+++

## Offers {#offers}

+++ I want to test a brand new, completely different page instead of minor changes, for example by directing users to a landing page for a new launch. How can I do this?

The [Redirect URL feature](/help/main/c-experiences/c-manage-content/offer-redirect.md#create-redirect-offers) redirects users to the page of choice, with or without the current query parameters.

+++

+++ Why is content delivery not happening in my QA process?

The site might have dynamic IDs, duplicate IDs, or dynamic classes on elements. In that case, evaluate the site preference options at the account level, or at the activity level if the issue is specific to a domain or a page. For more information, see [CSS Selectors](/help/main/administrating-target/visual-experience-composer-set-up.md#css).

+++

## Reports {#reports}

+++ I also have [!DNL Adobe Analytics] and want to leverage it with [!DNL Target]. What key capabilities does integrating the two solutions provide?

The following aspects of the integration provide key capabilities:

* [Analytics for Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md#get-started-a4t)
* [Customer Attributes](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/customer-attributes.html)
* [Audiences](/help/main/c-integrating-target-with-mac/mmp.md)

+++

+++ Can I slice and dice the reporting on multiple user segments?

The [Audiences for Reporting feature](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_13119392051044FBA6387D9B3B1C43CF) on the **[!UICONTROL Goals & Settings]** page in Step 3 of the three-part guided activity workflow provides this. Up to 50 such segments can be added, along with the application point (**[!UICONTROL Activity Entry]** or a specific metric), for powerful slicing and dicing.

Note that [!DNL Target] collects the data for these audiences only from the time they are added, so segments must be added before the test runs.

+++

+++ I cannot define audiences prior to running the activity. How can I make reporting audiences in [!DNL Target] activities less restrictive?

[Analytics for Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md#get-started-a4t) removes this restriction. With [!DNL Adobe Analytics], choose [!DNL Analytics] as the source. Analysis can then be performed on any audience at any point, and the reporting audiences do not need to be defined up front.

+++

+++ Can I perform offline reporting calculations?

Use the [Export Reports to CSV and Download Order Details to CSV options](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md) on the **[!UICONTROL Reports]** page to download the desired reporting data.

+++

+++ Can I change the control experience for evaluating reports or change the counting methodology from Visitors to Visits?

Make these changes with the [Settings gear on the reports page](/help/main/c-reports/c-report-settings/report-settings.md#section_D99CE462107D45CABE0960F820E1E972). The settings description explains how the calculations vary.

+++

+++ How should I interpret reports?

The [!DNL Target] reports are designed to be as intuitive as possible, with features such as [confidence interval bars, lift bounds, significance and confidence, multiple metric selections, table and graph views, running averages, and more](/help/main/c-reports/c-report-settings/report-settings.md#section_D99CE462107D45CABE0960F820E1E972) that allow powerful, yet easy, report analysis. For [Analytics for Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md#get-started-a4t) activities, [!DNL Analytics] allows further analysis on audiences.

+++

## Integrations and APIs {#integrations-apis}

+++ Can I integrate with a third-party system, such as [!DNL Google Analytics] or [!DNL ClickTale], to pass the activity information delivered to an end user for analysis?

The [Response Tokens feature](/help/main/administrating-target/response-tokens.md#concept_2B21B222F6A344D68CA5929817E836C4) provides this.

+++

+++ Where can I learn more about [!DNL Target] APIs?

[Delivery APIs, NodeJS SDK, and Recommendations APIs documentation](https://experienceleague.adobe.com/docs/target-dev/developer/server-side/server-side-overview.html){target=_blank} provides exhaustive documentation about the APIs.

+++

## Troubleshooting {#troubleshooting}

+++ How can I know the availability status of [!DNL Target]?

The [Adobe System Status page](/help/main/r-release-notes/system-status-updates.md#concept_5CBDF506BEFA40E483CC7DE0DA915EAD) shows the status of [!DNL Adobe] products and [!DNL Experience Cloud] solutions, including [!DNL Target]. The page helps determine whether a problem is due to system updates or routine maintenance.

+++

+++ Do you have a troubleshooting guide?

[Troubleshooting Target](/help/main/r-troubleshooting-target/troubleshooting-target.md#troubleshoot-target) links to many troubleshooting topics.

+++

+++ Why am I not seeing the desired offer or experience and am instead seeing some other activity?

Use the [debugger](/help/main/c-activities/c-troubleshooting-activities/content-trouble.md#debugging-tools) and check for [activity collisions](/help/main/c-experiences/c-visual-experience-composer/activity-collisions.md#activity-collisions).

+++

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-cmp-target-standard-cheatsheet.md}}
