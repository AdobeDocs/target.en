---
keywords: activities;actionable priorities;signals;Coworker;at risk;decision ready;trending to winner;test candidates;cleanup
description: Learn how to use Actionable priorities in Adobe Target to find the A/B tests, locations, and audiences that need a decision or an action, and how to diagnose them with Coworker.
title: Actionable priorities
feature: Activities
role: User
level: Beginner
---
# Actionable priorities {#actionable-priorities}

>[!BEGINSHADEBOX]

**On this page:** Learn how to use **[!UICONTROL Actionable priorities]** to review the signals that [!DNL Adobe Target] raises about your live tests, locations, and audiences, and how to diagnose them with Coworker.

>[!ENDSHADEBOX]

**[!UICONTROL Actionable priorities]** capability centralizes the situations in your [!DNL Target] account that require a decision or an action, which removes the need to review each activity individually. Daily, [!DNL Target] analyzes the data of your account and generates a signal for each situation detected. Each signal is displayed as a card that describes the situation and recommends the next step.

To access this menu, select **[!UICONTROL Activities]** > **[!UICONTROL Actionable priorities]**.

![](assets/actionable-priorities-1.png)

## [!UICONTROL Needs attention]

The **[!UICONTROL Needs attention]** tab helps you monitor your live tests without reviewing each report. Two situations cost you conversions or traffic. When a test already has a winning experience but continues to split traffic, part of your visitors still see the experiences that convert less. When a test receives too little traffic for its number of experiences, it might never reach a conclusive result, and the traffic that it receives brings no learning. This tab identifies these tests, so that you can roll out the winning experience, adjust the test, or modify its traffic allocation.

![](assets/actionable-priorities-2.png)

Each live test is evaluated against the following signals: 

* [Decision ready](#decision-ready) for a test that has a winning experience.
* [Trending to winner](#trending-to-winner) for a test whose leading experience approaches the confidence threshold.
* [At risk](#at-risk) for a test that is unlikely to produce a conclusive result.

Each test receives at most one of these signals.

The signals of this tab apply only to the following A/B tests:

* Manual A/B tests that are live, that were first activated at least 14 days ago, and that have no end date or an end date in the future.
* Tests that use the standard [!DNL Target] statistical method. Tests that use Bayesian reporting are excluded.
* Tests with a conversion or revenue goal metric.
* Tests that use [[!DNL Analytics for Target] (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md) as their reporting source are evaluated on [!DNL Analytics] data. 
* Tests that use [[!DNL Customer Journey Analytics]](../c-integrating-target-with-mac/cja/target-reporting-in-cja.md) as their reporting source are evaluated on [!DNL Customer Journey Analytics] data.

An experience is compared with the control only once it has received at least 1,000 visitors.

### [!UICONTROL Decision ready]

![](assets/actionable-priorities-3.png)

This signal indicates that a test has a winning experience. A challenger is considered the winner when it meets the following conditions:

* It outperforms the control on the goal metric by at least 1%.
* It reaches a confidence of at least 95%. This threshold increases with the number of experiences compared, for example to 97.5% for a test with three experiences.
* Its confidence has remained at or above the threshold for the last two weekly checks.
* The test has reached the sample size of a properly planned test.

As long as the test continues to split traffic, visitors who would convert better on the winning experience are directed to other experiences. The recommended action is to roll out the winning experience to all your traffic to secure the improvement. If you end the test instead, your visitors see your default content, which might differ from the control experience.

Each card displays the confidence reached by the winning experience and the recommended action. The **[!UICONTROL Lift]** value indicates how much better the winning experience performs than the control, as a percentage of the control value.

To prepare the rollout of the winning experience with Coworker, select **[!UICONTROL Plan rollout with Coworker]** on the card.

The signal is not yet generated in the following cases:

* The confidence exceeds the threshold, but the test has not reached the planned sample size.
* The confidence exceeded the threshold during the current week only, and the test has data for at least two weeks.
* The confidence has dropped back below the threshold.

In these cases, the signal is generated during a later daily run, once the condition is met.

### [!UICONTROL At risk]

![](assets/actionable-priorities-4.png)

This signal indicates that a test is unlikely to produce a conclusive result with its current setup. A test is considered at risk in the following cases:

* The control has fewer than 1,000 visitors.
* No experience has reached 80% confidence, and the control has no conversions yet or would require more than 90 days to reach significance.

Only tests with a conversion goal metric are evaluated for this signal.

The recommended actions are to increase the traffic allocation of the test, to remove experiences so that the traffic is concentrated on fewer experiences if the test has three or more, or to review the scope of the test with its owner. When the test receives no visitors, verify that its location, audience, and schedule match your live traffic.

Each card displays the name of the activity, the time elapsed since the signal was detected, the reason why the test is at risk, and the recommended action. To analyze the test with [Coworker](/help/main/c-intro/coworker-skills.md), select **[!UICONTROL Diagnose with Coworker]** on the card.

### [!UICONTROL Trending to winner]

![](assets/actionable-priorities-5.png)

This signal indicates that a test has a promising leading experience, but that its result is not yet conclusive. A test is trending to winner when it meets the following conditions:

* The leading experience outperforms the control by at least 1%.
* Its confidence is at least 80%, but below the threshold required to identify a winner. This threshold is 95% for a test with two experiences, and increases with the number of experiences.
* Its confidence has remained within 5 percentage points over the last four weeks.
* The test has not yet reached the number of visitors that it requires, but can reach it within 90 days.

The recommended action is to consider switching the activity to [[!UICONTROL Auto-Allocate]](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md), which directs more traffic to the leading experience while the test completes. This switch increases conversions during the remainder of the test, but does not produce a faster result. Keep the manual A/B test if your objective is to rank all experiences or to obtain a statistically significant result.

Each card displays the name of the activity, the time elapsed since the signal was detected, and the leading experience, which is not yet conclusive. You can also check the current **[!UICONTROL Confidence]** of the leading experience. To review the test with Coworker, select **[!UICONTROL Check with Coworker]** on the card.

## [!UICONTROL Test Candidates]

The **[!UICONTROL Test Candidates]** tab identifies opportunities to start testing or personalizing content. Busy locations that no activity uses, and paid capabilities that your account does not use, represent traffic and value that your optimization program does not yet capture. This tab lists these opportunities, so that you can decide where to create your next activity.

The tab contains the following signals:

* [Test candidate](#test-candidate) for a location that receives significant traffic, but that no activity uses.
* [Unused personalization](#unused-personalization) for an account that is entitled to personalization capabilities, but does not use them.

![](assets/actionable-priorities-6.png)

### [!UICONTROL Test candidate]

This signal indicates that a location receives significant traffic, but that no activity uses it, so this traffic has never been tested. A location is listed when it meets the following conditions:

* It has received an average of at least 10,000 requests per day over the last 90 days.
* It still receives traffic, with at least one request within the last 14 days.
* It is not used by any activity, other than ended or archived activities.

The global mbox, and mboxes whose name contains terms such as flag, feature, config, tracking, or param, are excluded, as they are not used to deliver content.

The recommended action is to create a test on this location. A test on a location that already receives traffic is the most cost-effective way to learn which content converts best.

Each card displays the name of the location, the time elapsed since the signal was detected, and the number of requests that the location received over the last 90 days. You can check the average **[!UICONTROL Traffic]** of the location, in requests per day. To design a test with Coworker, select **[!UICONTROL Design test with Coworker]** on the card.

### [!UICONTROL Unused personalization]

This signal indicates that your account is entitled to both [!DNL Automated Personalization] and [!DNL Recommendations], but has no activities of either kind, other than deleted ones. Inactive, ended, and archived activities are taken into account, so a single [!DNL Recommendations] or [!DNL Automated Personalization] activity that has not been deleted prevents this signal. Your account receives at most one signal of this type.

The recommended action is to create an activity of either type, so that the capabilities included in your entitlement produce results.

The card displays the time elapsed since the signal was detected, and indicates that your account does not use the personalization features to which it is entitled. To explore personalization options with Coworker, select **[!UICONTROL Explore with Coworker]** on the card.

## [!UICONTROL Cleanup]

The **[!UICONTROL Cleanup]** tab identifies the items that you can either remove or reuse. These items do not require immediate action. The **[!UICONTROL What's worth cleaning up]** banner at the top of the tab summarizes the detected items, and the tile below the banner indicates the number of unused audiences.

![](assets/actionable-priorities-7.png)

This Unused audiences table lists the [!DNL Target] audiences that meet the following conditions:

* The audience was created and last modified more than 60 days ago.
* No activity uses the audience, directly or inside a combined audience, other than ended or archived activities.

Audiences that cannot be deleted from the [!DNL Target] interface, such as audiences from [!DNL Adobe Experience Platform] or [!DNL Audience Manager], are excluded. The list displays the 20 audiences that have remained unmodified the longest, so additional unused audiences might exist.

For each audience, the list displays the following information:

* **[!UICONTROL Created date]**
* **[!UICONTROL Last modified date]**
* **[!UICONTROL Days since modified]**: The number of days since the last change to the audience. This value does not indicate when an activity last used the audience.

Removing unused audiences keeps your audience library easy to navigate. Alternatively, you can reuse an audience in a new test. Select the name of an audience to open it, then reuse the [audience](/help/main/c-target/c-audiences/audiences.md) in an activity or delete it. Review each audience individually before you delete it, and avoid deleting audiences in bulk. To review the list with Coworker, select **[!UICONTROL Review with Coworker]**.

## Keep in mind

* Signals are refreshed once every day. Each run replaces the signals of the previous day.

* Signals apply to your entire account.

* Each signal type displays a maximum of 20 items. When more signals are detected, the following items are retained:

    * **[!UICONTROL Decision ready]**: The tests with the highest lift.
    * **[!UICONTROL Trending to winner]** and **[!UICONTROL At risk]**: The tests with the  highest daily traffic per experience.
    * **[!UICONTROL Test candidate]**: The locations with the highest number of daily requests.
    * **[!UICONTROL Unused audiences]**: The audiences that have remained unmodified the longest.

* If your access is restricted to specific workspaces, only the signals from those workspaces are displayed, in addition to the location and account signals.
