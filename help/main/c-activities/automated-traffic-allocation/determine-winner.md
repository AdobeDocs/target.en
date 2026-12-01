---
keywords: automated traffic allocation;targeting;winner;statistical guarantee;confidence;determine winner;lift;confidence;default;default experience;auto-allocate;auto allocate
description: Discover how to interpret [!UICONTROL Auto-Allocate] A/B activity results, focusing on key indicators like lift and confidence.
title: How Do I Interpret [!UICONTROL Auto-Allocate] Reports?
feature: Auto-Allocate
role: User
level: Intermediate, Experienced
exl-id: 4ed00eee-8939-4958-9be6-b45a8c08afbc
TQID: 'https://experienceleague.adobe.com/o4mFGMk-M5QUvJ57kYnfjMPvVZL8l6YegJQSJyHjAxc'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: f2d0aafb-18af-41a0-a32e-2788eafacc2b
    internal-label: Auto-allocate
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
---
# Interpret [!UICONTROL Auto-Allocate] reports {#interpret-auto-allocate-reports}

>[!BEGINSHADEBOX]

**On this page:** Learn how to identify the winning experience of an **[!UICONTROL Auto-Allocate]** activity, which statistical guarantees **[!UICONTROL Auto-Allocate]** provides, and how to read the lift and confidence figures in the report.

>[!ENDSHADEBOX]

The report of an **[!UICONTROL Auto-Allocate]** A/B activity in [!DNL Adobe Target] shows whether the activity has found a winner and how confident [!DNL Target] is in that result. Indicators such as the winner badge, lift, and confidence help you interpret the results.

Many marketers make the mistake of prematurely declaring a winning experience before the results indicate a clear winner. [!DNL Target] makes it easier for you to determine the winner. For general information about declaring a winner, see [Ten common A/B testing pitfalls and how to avoid them](/help/main/c-activities/t-test-ab/common-ab-testing-pitfalls.md).

## Identify the winning experience {#identify-winner}

When you use the **[!UICONTROL Auto-Allocate]** feature, [!DNL Target] displays a badge at the top of the activity page. The badge indicates "No Winner Yet" until the activity reaches the minimum number of conversions with sufficient confidence.

![No Winner badge](/help/main/c-activities/automated-traffic-allocation/assets/no-winner-new.png)

When a clear winner is declared, [!DNL Target] displays the "Winner: Experience *X*" badge.

![Winner badge](/help/main/c-activities/automated-traffic-allocation/assets/winner-new.png)

The winner badge also appears in the information pop-up of an activity in the **[!UICONTROL Activities]** list, so you can see the status of an **[!UICONTROL Auto-Allocate]** activity without opening it.

>[!NOTE]
>
>**[!UICONTROL Auto-Allocate]** activities are designed to find the best experience among all options, not only to make pairwise comparisons with the control.

## Statistical guarantees of [!UICONTROL Auto-Allocate] {#statistical-guarantees}

At the end of an A/B activity, **[!UICONTROL Auto-Allocate]** guarantees that the determined winner has an effective false-positive rate of 5%. This means that only 5% of the time, the determined winner is not actually the best experience among all the experiences in the activity.

For an [A/A test](/help/main/c-activities/t-test-ab/aa-testing.md) (with identical experiences), [!DNL Target] concludes a test less than 5% of the time. The expected behavior for an A/A test is to run indefinitely, so the winner badge should never appear.

### Confidence and p-values {#confidence-p-values}

[!DNL Target] does not use p-value-based confidence for **[!UICONTROL Auto-Allocate]**. The **[!UICONTROL Confidence]** column in an **[!UICONTROL Auto-Allocate]** activity displays the probability of an experience being the winner within a 1% margin of error. The algorithm uses a minimum detectable effect of 1% between the best and the second-best conversion rates, and it uses the [Bernstein Inequality](https://en.wikipedia.org/wiki/Bernstein_inequalities_%28probability_theory%29) to compute this probability.

Normal A/B tests compute confidence based on p-values, which "loosely" compute the probability that a given experience is different from the control. These p-values can be used only to determine whether an experience might be different from the control. They cannot be used to determine whether an experience is different from another experience (not the control).

>[!IMPORTANT]
>
>[!DNL Target] shows a winner after a predefined minimum number of conversions. However, the final decision to pick the winner should always be based on the results of the [!DNL Adobe Target] Sample Size Calculator. [!DNL Target] does not consider the base conversion rates of a site and other important aspects that are fed into the calculator to determine the duration of the activity. As a result, [!DNL Target] might display a winner earlier than warranted based on a minimum number of conversions. For more information, see [Sample Size Calculator](/help/main/c-activities/t-test-ab/sample-size-determination.md#section_6B8725BD704C4AFE939EF2A6B6E834E6).

## Understand lift and confidence reporting {#lift-confidence}

The **[!UICONTROL Reports]** tab of an **[!UICONTROL Auto-Allocate]** activity shows the following figures:

| Figure | Description |
|---|---|
| **Control experience** | The first experience (named Experience A by default) is always defined as the "Control" experience on the **[!UICONTROL Reports]** tab. This experience is not treated as a true statistical control in the modeling used to determine the performance of experiences, but it is treated as a reference or baseline for some figures in the report. |
| **Lift** | The "Lift" value and the 95% bounds of each experience are always calculated with reference to the defined "Control" experience. The "Control" experience cannot have lift relative to itself, so the report shows a blank "---" value for this experience.<br>Unlike in A/B tests, in **[!UICONTROL Auto-Allocate]** tests, if an experience performs worse than the defined control, a negative lift value is not reported. Instead, "---" is displayed. |
| **Confidence intervals** | The displayed **[!UICONTROL Confidence Interval]** bars represent the 95% confidence interval around the mean estimate of the conversion rate of an experience. The bars are color-coded with respect to the defined "Control" experience:<ul><li>The bar of the "Control" experience is always gray.</li><li>The portions of confidence intervals below the confidence interval of the "Control" experience are red.</li><li>The portions of confidence intervals above the confidence interval of the "Control" experience are green.</li></ul> |
| **Winner** | A winner is found when the 95% **[!UICONTROL Confidence Interval]** of the leading experience does not overlap with any other experience. The winning experience is designated with a green star badge to the left of the experience name and in the "Winner" banner. When no star is visible, the banner reads "No Winner Yet" and a winner has not yet been found. |
| **Confidence number** | A "Confidence" number is also reported next to the currently leading or winning experience. This figure is reported only until the **[!UICONTROL Confidence]** of the leading experience reaches at least 60%.<ul><li>If two experiences are present in the **[!UICONTROL Auto-Allocate]** activity, the number represents the confidence level that the experience is performing better than the other experience.</li><li>If more than two experiences are present, the number represents the confidence level that the experience is performing better than the defined "Control" experience.</li><li>If the "Control" experience is winning, no "Confidence" figure is reported.</li></ul> |

## Frequently asked questions {#faq}

Consider the following answers to frequently asked questions.

+++ It has been a few days into the activity. Why are all confidence values still showing 0%?

Any of the following reasons describe why 0% displays in the **[!UICONTROL Confidence]** column of the report for all experiences:

* Manual A/B tests and **[!UICONTROL Auto-Allocate]** use different statistics to display **[!UICONTROL Confidence]** values.

  Manual A/B tests use p-values based on [Welch's t-test](https://en.wikipedia.org/wiki/Welch%27s_t-test). A p-value is the probability of finding the observed (or a more extreme) difference between an experience and the control, given that in reality there is no such difference. These p-values can be used only to determine whether observed data is consistent with a given experience and the control being the same. They cannot be used to determine whether an experience is different from another experience (not the control).

  **[!UICONTROL Auto-Allocate]** shows the probability of a given experience being a true winner across all experiences in the activity. Only a winning experience (which is most likely to be the winner) has a non-zero confidence value. All others are most likely to be losers and display 0%.

* **[!UICONTROL Auto-Allocate]** starts showing confidence only after the winning experience gathers 60% confidence. These confidence levels typically appear in about half the time that a normal A/B test would take to complete (although this time frame is not guaranteed). To determine how long a normal A/B test would run, use the [!DNL Adobe Target] [Sample Size Calculator](/help/main/c-activities/t-test-ab/sample-size-determination.md#section_6B8725BD704C4AFE939EF2A6B6E834E6): enter the conversion rate of the control in "Baseline conversion rate," "5%" for "Lift," and 95% for "Confidence." Typically, confidence starts showing after each experience has amassed at least 50% of the required samples per experience. This gives you an idea of when confidence starts appearing.

* If the report shows 0% across the board, it is likely too early in the activity.

+++

+++ Are the "No Winner," "Winner," and "star" badges available for [!UICONTROL Auto-Allocate] activities that use [!UICONTROL Analytics] as the reporting source (A4T)?

The "No Winner Yet" and "Winner" badges appear in the activity information pop-up in the **[!UICONTROL Activities]** list. They do not appear in the **[!UICONTROL A4T]** panel in [!DNL Analysis Workspace] or when you view the same report in [!DNL Target]. If a [!DNL Target] report for an A4T **[!UICONTROL Auto-Allocate]** activity shows a winner "star" badge, ignore it.

For more information about this and other limitations and notes, see [Auto-Allocate](/help/main/c-integrating-target-with-mac/a4t/a4t-at-aa.md#aa) in *A4T support for [!UICONTROL Auto-Allocate] and [!UICONTROL Auto-Target] activities*.

+++

{{$include /help/_includes/do-not-localize/c-activities/ai-augmented-automated-traffic-allocation-determine-winner.md}}
