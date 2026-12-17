---
keywords: Adobe Target;Coworker;AI;skills;experimentation;Recommendations
title: Coworker skills for Adobe Target
description: Learn about the Coworker skills for Adobe Target, including experiment analysis, activity creation from a live page, audience composition, and Recommendations.
feature: Overview
role: User
level: Beginner, Intermediate
hide: true
---

# Coworker skills for Adobe Target {#coworker-skills}

>[!BEGINSHADEBOX]

**On this page:** Discover the Coworker skills available for Adobe Target, including skills for optimizing experiments, creating activities from a live page, composing audiences, and managing Recommendations, and find the new name of each previous skill.

>[!ENDSHADEBOX]

**Coworker pages:**

* **Coworker skills for Adobe Target**
* [Coworker for Experience Optimization](/help/main/c-intro/coworker-experience-optimization-skills.md)
* [Coworker for Adobe Target](/help/main/c-intro/coworker-target-plugin-skills.md)

Coworker skills help Adobe Target practitioners use natural language to explore their testing and personalization programs, create and configure activities, analyze results, and resolve delivery issues. The skills are grouped in two plugins: **Experience Optimization** and **Adobe Target**. In Coworker Chat, describe the task, then review the returned recommendations, configuration, or analysis before taking action.

[!DNL Adobe Target] MCP tools and Coworker are documented separately and provide different capabilities:

* [Target MCP](/help/main/c-integrating-target-with-mac/mcp/target-mcp-tools-reference.md) documents the individual tools exposed by the direct MCP server, including their supported activity types, parameters, permissions, and read or write scope.
* [Coworker](https://experienceleague.adobe.com/en/docs/cx-enterprise-ai/experience-cloud-ai/coworker/chat/use-cases/overview#target-activities-and-audiences) provides a separate natural-language orchestration layer that can combine capabilities and apply additional workflows.

The following table is a high-level comparison of related capabilities.

|Capability|Target MCP|Coworker|
|---|---|---|
|List running experiments, audiences, offers, or recently changed items|Yes|Yes|
|Create an Automated Personalization activity|No|No|
|Create a Target audience|Yes|Yes|
|Create a Target VEC activity, Experience Targeting activity, or A/B test|Yes|Yes|
|Create a Target Recommendations activity|Yes|Yes|
|Create an HTML or JSON offer in Target|Yes|Yes|
|Use an AEM Content Fragment in a Target activity|No|Yes|
|Recommend what is working and what to test next|No or generic advice|Yes|
|Analyze Adobe Journey Optimizer (Experimentation Accelerator) experiments, including verdicts, portfolio, and sizing|No|Yes|

## Work with Coworker in Target {#coworker-howto}

If your organization has granted you the rights to use Coworker, select the Coworker icon in the header of the [!DNL Target] UI to open it. The Coworker panel opens on the right, next to the page you are working on.

![Coworker icon in the Target header](assets/coworker_entry.png)

You can also start Coworker from the pages where you work in the [!DNL Target] UI:

* **Activities list**: Select **[!UICONTROL Review my live tests]** to have Coworker review your live activities, or use the **[!UICONTROL Ask Coworker]** menu next to an activity to ask a question about it. [Learn more](/help/main/c-activities/activities.md#coworker)
* **Actionable priorities**: Select the Coworker button on a card to diagnose a test, check a test, plan a rollout, design a test, explore personalization options, or review unused audiences. [Learn more](/help/main/c-activities/actionable-priorities.md)
* **Audiences list**: Use the **[!UICONTROL Ask Coworker]** menu next to an audience created in [!DNL Target] to explain its rules, create an improved copy, find overlapping audiences, or check where it is used. [Learn more](/help/main/c-target/c-audiences/audiences.md#coworker)
* **Code Offers library**: Use the **[!UICONTROL Ask Coworker]** menu next to an offer to check it for errors, write A/B test variants, personalize it for your audiences, copy it to another workspace, or check where it is used. [Learn more](/help/main/c-experiences/c-manage-content/assets-working.md#coworker)
* **Recommendations feeds**: When a feed upload fails, select **[!UICONTROL Ask coworker for help]** to get help to fix the error. [Learn more](/help/main/c-recommendations/c-products/feed-statuses.md)

## Skills by plugin {#coworker-plugins}

Coworker provides dedicated skills in these two plugins:

::::landing-cards-container
:::
![icon](https://cdn.experienceleague.adobe.com/icons/chart-line.svg)

Experience Optimization

Plan, evaluate, and improve tests across Adobe Target and Experimentation Accelerator (Adobe Journey Optimizer experiments).

[Explore skills for Experience Optimization](coworker-experience-optimization-skills.md)
:::

:::
![icon](https://cdn.experienceleague.adobe.com/icons/bullseye.svg)

Adobe Target

Browse Target resources, retrieve activity reports, and manage activities, audiences, offers, and Recommendations.

[Explore skills for Adobe Target](coworker-target-plugin-skills.md)
:::

::::

## Previous skills and their replacements {#previous-skills}

Several skills were renamed, merged, or split. To find the skill that replaces a previous one, use the following table.

|Previous skill|Replaced by|Use the new skill to|
|---|---|---|
|Browse Target Entities|[Target Browse](/help/main/c-intro/coworker-target-plugin-skills.md#target-browse) or<br>[Optimization Explorer](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-explorer)|Look up activities, audiences, offers, and reports with Target Browse, or get an overview across Target and Adobe Journey Optimizer with Optimization Explorer.|
|Manage Target Entities|[Target Configure](/help/main/c-intro/coworker-target-plugin-skills.md#target-configure)|Create and update activities, offers, and audiences, and generate QA preview URLs.|
|Target Visual Experience Composer|[Target Configure](/help/main/c-intro/coworker-target-plugin-skills.md#target-configure)|Create and edit Visual Experience Composer activities, including from a description of a change on a live page.|
|Set Up Target Activity|[Optimization Guide](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-guide)|Get guided step by step through building and launching a test. The guide starts from an Optimization Blueprint.|
|Target Strategy|[Optimization Blueprint](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-blueprint)<br> or [Optimization Portfolio](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-portfolio)|Decide what to test next with Optimization Blueprint, or review the results of your past tests with Optimization Portfolio.|
|Target Intelligence|[Optimization Hygiene](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-hygiene) or <br>[Optimization Explorer](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-explorer)|Audit your program for collisions, clutter, and cleanup opportunities with Optimization Hygiene, or browse AI-generated Insights and Opportunities with Optimization Explorer.|
|Target Activity Verdict|[Optimization Verdict](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-verdict)|Get a ship, wait, stop, fix, or conclude call on a test, backed by a significance calculation. The new skill adds the "conclude" outcome.|
|Calculate Target Test Size|[Optimization Sizing](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-sizing)|Find out how many visitors a test needs and how long it needs to run.|
|Target Portfolio Report|[Optimization Portfolio](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-portfolio)|Review the health of your optimization program: live experiments, historical results, and testing maturity.|
|Browse Target Recommendations|[Browse Target Recommendations](/help/main/c-intro/coworker-target-plugin-skills.md#browse-target-recommendations)|Browse and inspect your Recommendations criteria, collections, designs, and catalog.|
|Experiment Explorer|[Optimization Explorer](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-explorer)|Look up your experiments, activities, and tests, including Adobe Journey Optimizer experiments.|
|Experiment Analysis|[Optimization Verdict](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-verdict) or <br>[Optimization Portfolio](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-portfolio) or <br>[Optimization Root Cause](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-root-cause)|Get a verdict on a test with Optimization Verdict, review the results of your program with Optimization Portfolio, or investigate a change in a metric with Optimization Root Cause.|
|Experiment Strategist|[Optimization Blueprint](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-blueprint)|Decide what to test next, with a blueprint that is ready to build. Creative copy generation is not available in the new skill.|
|Experimentation Sample Sizing|[Optimization Sizing](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-sizing)|Find out how many visitors a test needs and how long it needs to run.|
|Experiment Knowledge Base|[Optimization Knowledge Base](/help/main/c-intro/coworker-experience-optimization-skills.md#optimization-knowledge-base)|Search what your team has already learned, or add new results to learn from.|

Three skills of the Adobe Target plugin did not change name: [Compose Target Audience](/help/main/c-intro/coworker-target-plugin-skills.md#compose-target-audience), [Manage Target Recommendations](/help/main/c-intro/coworker-target-plugin-skills.md#manage-target-recommendations), and [Diagnose Target Recommendations](/help/main/c-intro/coworker-target-plugin-skills.md#diagnose-target-recommendations).

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-coworker-skills.md}}
