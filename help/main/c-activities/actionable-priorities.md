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

**On this page:** Learn how to use **[!UICONTROL Actionable priorities]** to review the signals that [!DNL Adobe Target] raises about your A/B tests, locations, and audiences, and how to diagnose them with Coworker.

>[!ENDSHADEBOX]

**[!UICONTROL Actionable priorities]** centralizes the situations in your [!DNL Target] account that require a decision or an action, which removes the need to review each activity individually. Every night, [!DNL Target] analyzes the data of your account and generates a signal for each situation detected. Each signal is displayed as a card that describes the situation and recommends the next step.

To access this menu, select **[!UICONTROL Activities]** > **[!UICONTROL Actionable priorities]**.

![](assets/actionable-priorities-1.png)

## [!UICONTROL Needs attention]

The **[!UICONTROL Needs attention]** tab helps you monitor your live A/B tests without reviewing each report. An A/B test that continues to run after a winner is identified directs visitors to less effective experiences, and an A/B test with insufficient traffic consumes that traffic without producing a conclusive result. This tab identifies these tests, so that you can roll out the winning experience, adjust the test, or modify its traffic allocation.

Each live A/B test is evaluated against the following signals: 

* [Decision ready](#decision-ready) for a test that has a winning experience, 
* [Trending to winner](#trending-to-winner) for a test whose leading experience approaches the confidence threshold,
* [At risk](#at-risk) for a test that is unlikely to produce a conclusive result. Each test receives at most one of these signals.

The signals of this tab apply only to the following A/B tests:

* Manual A/B tests that are live, that were first activated at least 14 days ago, and that have no end date or an end date in the future.
* Tests that use the standard [!DNL Target] statistical method. Tests that use Bayesian reporting are excluded.
* Tests with a conversion or revenue goal metric. The **[!UICONTROL At risk]** signal applies to conversion goal metrics only.
* Tests that use [[!DNL Analytics for Target] (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md) as their reporting source are evaluated on [!DNL Analytics] data. Tests that use [!DNL Customer Journey Analytics] as their reporting source are excluded.

An experience is compared with the control only once it has received at least 1,000 visitors.

![](assets/actionable-priorities-2.png)

### [!UICONTROL Decision ready]

![](assets/actionable-priorities-3.png)

This signal indicates that a challenger outperforms the control on the goal metric with high confidence, that the test has reached the sample size of a properly planned test, and that the result has remained stable for at least two weeks. As long as the test continues to split traffic, visitors who would convert better on the winning experience are directed to other experiences. The recommended action is to roll out the winning experience.

The confidence threshold is 95% for a test with one challenger, and increases with each additional challenger, for example to 97.5% for two challengers. The winning experience must also show a lift of at least 1% over the control.

The signal is not yet generated in the following cases:

* The confidence exceeds the threshold, but the test has not reached the planned sample size.
* The confidence exceeded the threshold during the current week only.
* The confidence has dropped back below the threshold.

In these cases, the signal is generated during a later nightly run, once the condition is met.

The signal is removed once the winning experience receives 100% of the traffic. When no test is ready for a decision, the section displays **[!UICONTROL No decisions waiting]**.

### [!UICONTROL At risk]

![](assets/actionable-priorities-4.png)

This signal indicates that, at its current traffic level, the test is unlikely to produce a conclusive result within a reasonable time. The test configuration is valid, but the traffic is insufficient for the number of experiences that share it.

A test is considered at risk when no challenger reaches 80% confidence, and when the control has no conversions or requires more than 90 days to reach the planned sample size. A test whose control has fewer than 1,000 visitors is always considered at risk, for example a test that has received no visitors since its activation. A test in which a challenger performs significantly worse than the control is not considered at risk, as its outcome is already known.

The recommended actions are to increase the traffic allocation of the test, to remove experiences so that the traffic is distributed among fewer experiences, or to review the scope of the test with its owner. When the test receives no visitors, verify that its location, audience, and schedule match your live traffic. This signal does not recommend stopping the test.

### [!UICONTROL Trending to winner]

![](assets/actionable-priorities-5.png)

This signal indicates that a challenger is leading and approaching the planned sample size, but that its confidence has stabilized just below the threshold. Over the last four weeks, its confidence has remained between 80% and the threshold, and the test is expected to reach the planned sample size within 90 days.

The recommended action is to consider switching the activity to [[!UICONTROL Auto-Allocate]](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md), which directs more traffic to the leading experience while the test completes. The benefit is the additional conversions obtained during the remainder of the test, not a faster result: directing more traffic to the leading experience can delay a statistically significant result. Keep the manual A/B test if your objective is to rank all experiences or to obtain a statistically significant result.

To analyze a test with [Coworker](/help/main/c-intro/coworker-skills.md), select **[!UICONTROL Diagnose with Coworker]** on its card.

## [!UICONTROL Test Candidates]

The **[!UICONTROL Test Candidates]** tab identifies opportunities to start testing or personalizing content. The **[!UICONTROL What's worth testing]** banner at the top of the tab summarizes the detected signals. The tiles below the banner indicate the number of signals to act on and the number of signals in each section.

![](assets/actionable-priorities-6.png)

### [!UICONTROL Test candidate]

This signal indicates that a location has received significant traffic over the last 90 days, but that no activity uses it. The traffic on this location has therefore never been tested. The recommended action is to create a test on this location.

A location is listed when it has received an average of at least 10,000 requests per day over the last 90 days, and at least one request within the last 14 days. The global mbox, and mboxes whose name contains terms such as flag, feature, config, tracking, or param, are excluded, as they are not used to deliver content.

Each card displays the name of the location, the number of requests over the last 90 days, and the average number of requests per day. To design the test with Coworker, select **[!UICONTROL Design test with Coworker]** on the card.

### [!UICONTROL Unused personalization]

This signal indicates that your account is entitled to [!DNL Recommendations] and [!DNL Automated Personalization], but has no activity of either type. The recommended action is to start a personalization program.

All activities that have not been deleted are taken into account, including inactive, ended, and archived activities. If your account contains at least one [!DNL Recommendations] or [!DNL Automated Personalization] activity that has not been deleted, the signal is not generated.

## [!UICONTROL Cleanup]

The **[!UICONTROL Cleanup]** tab identifies the items that you can either remove or reuse. These items do not require immediate action. The **[!UICONTROL What's worth cleaning up]** banner at the top of the tab summarizes the detected items, and the tile below the banner indicates the number of unused audiences.

![](assets/actionable-priorities-7.png)

### [!UICONTROL Unused audiences]

This section lists the saved audiences that have not been modified for more than 60 days, and that are not used by any activity, property, or combined audience. Audiences that cannot be deleted from the [!DNL Target] interface, such as audiences from [!DNL Adobe Experience Platform] or [!DNL Audience Manager], are excluded. The list displays the 20 audiences that have remained unmodified the longest, so additional unused audiences might exist.

For each audience, the list displays the following information:

* **[!UICONTROL Created date]**
* **[!UICONTROL Last modified date]**
* **[!UICONTROL Days since modified]**: The number of days since the audience was created or last modified, not the number of days since an activity last used it.

Select the name of an audience to open it, then reuse the [audience](/help/main/c-target/c-audiences/audiences.md) in an activity or delete it. Review each audience individually before you delete it, and avoid deleting audiences in bulk. To review the list with Coworker, select **[!UICONTROL Review with Coworker]**.

## Keep in mind

* Signals are refreshed once every night. Each run replaces the signals of the previous day.
* Signals apply to your entire account.
* Each signal type displays a maximum of 20 items. When more signals are detected, the following items are retained:

  * **[!UICONTROL Decision ready]**: The tests with the highest lift.
  * **[!UICONTROL Trending to winner]** and **[!UICONTROL At risk]**: The tests with the highest daily traffic per experience.
  * **[!UICONTROL Test candidate]**: The locations with the highest number of daily requests.
  * **[!UICONTROL Unused audiences]**: The audiences that have remained unmodified the longest.

* If your access is restricted to specific workspaces, only the signals from those workspaces are displayed, in addition to the location and account signals.
