---
keywords: Adobe Target;Coworker;AI;skills;experimentation;Recommendations
title: Coworker skills for Adobe Target
description: Learn about the Coworker skills available for Adobe Target, including activity discovery, test creation, analysis, audience composition, and Recommendations troubleshooting.
feature: Overview
role: User
level: Beginner, Intermediate
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
---

# Coworker skills for Adobe Target {#coworker-skills}

>[!BEGINSHADEBOX]

**On this page:** Discover the Coworker skills available for Adobe Target, including skills for exploring activities and audiences, creating and configuring tests, analyzing performance, composing audiences, and managing Recommendations.

>[!ENDSHADEBOX]

Coworker skills help Adobe Target practitioners use natural language to explore their testing and personalization programs, create and configure activities, analyze results, and resolve delivery issues. In Coworker Chat, describe the task, then review the returned recommendations, configuration, or analysis before taking action.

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
|Find a page element described in plain language and preview a change before saving|No|Yes|
|Use an AEM Content Fragment in a Target activity|No|Yes|
|Recommend what is working and what to test next|No or generic advice|Yes|

## Target plugin {#target-plugin}

The following skills are available under the **Target** plugin.

|Skill|What it does|Example prompts|
|---|---|---|
|**Browse Target Entities**|Provides read-only discovery, inspection, and counting of Target entities, including activities, audiences, offers, and related configuration.|"List my active activities."<br>"How many activities are currently running?"<br>"Show me the audiences and offers used by this activity."|
|**Target Activity Verdict**|Determines whether an activity is ready to ship, should wait for more data, should stop, or needs a fix, using significance calculations and configuration checks.|"Should I ship this test?"<br>"Is this activity ready to stop?"<br>"Does the current activity configuration have any issues?"|
|**Manage Target Entities**|Creates and configures activities and offers, generates QA URLs, and authors or optimizes offer content.|"Create an A/B test for the homepage."<br>"Create an offer for the returning visitor experience."<br>"Generate a QA URL for this activity."|
|**Target Visual Experience Composer**|Creates and edits Visual Experience Composer activities and their page-delivery audiences, with before and after previews.|"Create a VEC A/B test for the homepage."<br>"Edit the hero headline in my VEC activity."<br>"Create a page-delivery audience for this VEC activity."|
|**Target Page**|Reads a web page, finds the elements you describe, and plans changes with a before and after preview and your approval before saving.|"What is on `<URL>`?"<br>"Find the main homepage CTA."<br>"Change the hero CTA text to Shop Summer."|
|**Set Up Target Activity**|Guides complete A/B, Experience Targeting, or Visual Experience Composer activity creation, including prerequisites, scheduling, QA, and activation.|"Help me create my first test."<br>"What do I need before I create an Experience Targeting activity?"<br>"Walk me through scheduling, QA, and activating this activity."|
|**Target Intelligence**|Audits Target programs for risks, collisions, misconfigurations, hygiene issues, and quick wins.|"Audit my Target activities."<br>"Find collisions or configuration risks across my activities."<br>"What quick wins can improve the hygiene of my Target program?"|
|**Target Strategy**|Analyzes historical Target data for winning patterns and recommends future tests.|"What should I test next based on past results?"<br>"What patterns appear in my highest-performing tests?"<br>"Recommend a follow-up test based on this activity's results."|
|**Calculate Target Test Size**|Plans A/B/n sample size, duration, and detectable lift for conversion and revenue metrics, with Bonferroni correction for multiple comparisons.|"What sample size do I need?"<br>"How long should I run this A/B test to detect a 5% lift?"<br>"What detectable lift can I measure with this traffic?"|
|**Target Portfolio Report**|Provides read-only, program-wide performance rollups and activity trend and momentum analysis.|"Which are my top and worst tests?"<br>"Show me performance trends across my activities."<br>"Which activities have gained or lost momentum recently?"|
|**Compose Target Audience**|Creates or edits Target-native audiences from natural-language descriptions or explicit rules.|"Create an audience for returning mobile visitors."<br>"Edit this audience to include visitors from organic search."<br>"Create a Target audience for visitors who viewed the pricing page."|
|**Manage Target Recommendations**|Manages and works with Target Recommendations activities and configurations.|"Create a Recommendations activity."<br>"Show me my Recommendations activities and configurations."<br>"Update the settings for this Recommendations activity."|
|**Diagnose Target Recommendations**|Diagnoses Recommendations delivery, configuration, catalog, and feed issues.|"Why are my recommendations not appearing?"<br>"Diagnose the feed and catalog configuration for this Recommendations activity."<br>"Are delivery or configuration issues affecting my recommendations?"|

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-coworker-skills.md}}
