---
keywords: reports;statistical methodology;statistical calculations;stats;mean;conversion rate;revenue per visitor;rpv;confidence interval;lift;welch t-test;offline calculations
description: Learn about the statistical calculations used in manual [!UICONTROL A/B Test] activities in [!DNL Adobe Target].
title: How Can I Learn About the Statistical Calculations Used in [!UICONTROL A/B Test] Activities?
feature: Reports
role: User
level: Experienced
exl-id: 5f7377b9-0567-4b6f-8968-4696b2088d0a
TQID: 'https://experienceleague.adobe.com/LEFFg6KjhxYM0jMRGOPcHwLzZ07SOBh-Faf3JK3Pfn4'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: e8a43148-398f-56c7-9433-6564f96999c2
    internal-label: Reports
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
---
# Statistical calculations in A/Bn tests {#statistical-calculations}

>[!BEGINSHADEBOX]

**On this page:** Learn how [!DNL Adobe Target] calculates the conversion rate, the lift, and the confidence of manual A/Bn tests with the Welch's t-test and Bayesian methodologies.

>[!ENDSHADEBOX]

This article documents the detailed statistical calculations used in manual A/Bn tests in [!DNL Adobe Target]. It provides definitions for **[!UICONTROL Conversion Rate]**, **[!UICONTROL Confidence Interval of Conversion Rate]**, **[!UICONTROL Lift]**, **[!UICONTROL Confidence Interval for Lift]**, **[!UICONTROL Confidence]**, and the **[!UICONTROL Bayesian]** decision metrics.

## Statistical methodologies

An **[!UICONTROL A/B Test]** (Manual) activity supports two statistical methodologies, which you select per activity in [Goals & Settings](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_statistical-methodology):

| Methodology | Details | Availability |
|--- |--- |--- |
|[Welch's t-test](#welchs-t-test)|A frequentist methodology that reports a **[!UICONTROL Confidence]** percentage and a confidence interval, based on a fixed-sample-size hypothesis test.|Used for activities with a **[!UICONTROL Revenue]** or **[!UICONTROL Engagement]** primary goal.|
|[Bayesian](#bayesian-statistics)|A methodology that reports results as probabilities, such as **[!UICONTROL Chance to Beat Control]** and credible intervals, computed from the full posterior distribution of the goal metric of each experience.|Available only for activities whose primary goal metric is **[!UICONTROL Conversion]**.|

## Welch's t-test {#welchs-t-test}

The following sections explain the calculations behind the columns of the report shown in the following illustration.

![Target report showing the [!UICONTROL Conversion Rate], [!UICONTROL Average Lift and Confidence Interval], and [!UICONTROL Confidence] of an A/B Test activity.](/help/main/c-reports/statistical-methodology/img/target_report.png)

### Conversion rate and Revenue Per Visitor (RPV)

The following illustration shows the **[!UICONTROL Conversion Rate]**, the **[!UICONTROL Confidence Interval of Conversion Rate]**, and the number of **[!UICONTROL Conversions]** in a [!DNL Target] report. For example, the first line shows that, for Experience A, the **[!UICONTROL Conversion Rate]** is 25.81%, the **[!UICONTROL Confidence Interval]** is ±7.7%, and 32 conversions were recorded. Given that 124 visitors saw the experience, this equates to 32/124 = 25.81%.

<p style="text-align:center;"><img width=25% src="img/conv_rate.png"></p>

The conversion rate, or **mean**, *μ<sub>ν</sub>*, of each experience *ν* in an experiment is defined as the ratio of the sum of the metric to the number of units assigned to that metric, *N<sub>ν</sub>*:

<p style="text-align:center;"><img width=125px src="img/mean_definition.png"></p>

In this formula:

* *Y<sub>iν</sub>* is the value of the metric for each unit *i* that has been assigned to a given experience *ν*.

* The sum over the units *i* depends on the choice of counting methodology:

    * If **[!UICONTROL Visitors]** is used as the counting methodology, each unit is a unique visitor, defined as a unique participant in the activity for the life of the activity.
    * If **[!UICONTROL Visits]** is used as the counting methodology, each unit is a unique visit, defined as a unique participant in an experience during a [!DNL Target] session (with a unique `sessionId`). When the `sessionId` changes, or the visitor reaches the conversion step, a new visit is counted.
    * If **[!UICONTROL Activity Impressions]** is used as the counting methodology, each unit is a unique impression, defined as each time a visitor loads any page of the activity.

### Confidence interval of the mean (conversion rate)

The confidence interval of the conversion rate is the range of possible conversion rates that is consistent with the underlying data.

When you run an experiment, the conversion rate of an experience is an *estimate* of the "true" conversion rate. To quantify the uncertainty in this estimate, [!DNL Target] uses a confidence interval. [!DNL Target] always reports a 95% confidence interval, which means that, in the end, 95% of the confidence intervals calculated include the true conversion rate of the experience.

A 95% confidence interval of the conversion rate *μ<sub>ν</sub>* is defined as the range of values:

<p style="text-align:center;"><img width=30% src="img/confidence_interval.png"></p>

The standard error for the mean is defined as:

<p style="text-align:center;"><img width=75px src="img/se_conv_continuous.png"></p>

An unbiased estimate of the sample standard deviation is used:

<p style="text-align:center;"><img width=200px src="img/stdev_definition.png"></p>

When the campaign is a conversion rate campaign (that is, when the conversion metric is binary), the standard error reduces to:

<p style="text-align:center;"><img width=150px src="img/se_conv.png"></p>

### Lift

The following illustration shows the **[!UICONTROL Lift]** and the **[!UICONTROL Confidence Interval of Lift]** in a [!DNL Target] report. The number represents the average of the range of the lift bounds, and the arrow reflects whether the lift is positive or negative. The arrow displays in grey until the confidence passes 95%. After the confidence passes this threshold, the arrow is green or red, based on a positive or negative lift.

<p style="text-align:center;"><img width=35% src="img/lift.png"></p>

The lift between an experience *ν* and the control experience *ν<sub>0</sub>* is the relative "delta" in conversion rates, defined as:

<p style="text-align:center;"><img width=15% src="img/lift_definition.png"></p>

The individual conversion rates are as defined above. More simply:

```
Lift(Experience N) = (Performance_Experience_N - Performance_Control)/ Performance_Control
```

If the conversion rate of the control experience *ν<sub>0</sub>* is 0, there is no lift.

### [!DNL Confidence Interval of Lift]

The boxplot graph in the **[!UICONTROL Average Lift and Confidence Interval]** column represents the average value and the 95% **[!UICONTROL Confidence Interval of Lift]**. The boxplot is grey when the confidence interval of a non-control experience overlaps with the confidence interval of the control experience. The boxplot is green or red when the confidence interval of an experience is above or below the confidence interval of the control experience.

The standard error of the lift between an experience *ν* and the control experience *ν<sub>0</sub>* is defined as:

<p style="text-align:center;"><img width=35% src="img/se_lift.png" alt="metric-mean"></p>

The 95% confidence interval of the lift is then:

<p style="text-align:center;"><img width=40% src="img/lift_CI.png"></p>

This calculation uses the "Delta" method, which is described [in more detail in this document](/help/main/assets/confidence_interval_lift.pdf).

### [!UICONTROL Confidence]

The last column of a [!DNL Target] report shows the confidence. A **[!UICONTROL Confidence]** number is reported next to the currently leading or winning experience. This figure is reported only until the **[!UICONTROL Confidence]** of the leading experience reaches at least 60%. If two experiences are present in the activity, the number represents the confidence level that the experience is performing better than the other experience. If more than two experiences are present, the number represents the confidence level that the experience is performing better than the defined "Control" experience. If the "Control" experience is winning, no **[!UICONTROL Confidence]** figure is reported.

The confidence of an experience is a probability (denoted as a percentage) of obtaining a result as extreme as the one that is observed, given that the null hypothesis is true. In terms of p-values, the confidence displayed is *1 - p-value*. Intuitively, higher confidence means that it is less likely that the control and non-control experiences have equal conversion rates.

[!DNL Target] performs a two-tailed **Welch's t-test** between the test experience and the control experience to test whether the means of the two experiences are the same. The sample sizes and the variances of the two groups are usually not known to be the same before the experiment runs, and [!DNL Target] also allows you to send unequal percentages of traffic to each experience. For these reasons, the variance of each experience is not assumed to be equal, and Welch's t-test is chosen instead of Student's t-test.

The calculation has four steps:

1. Calculate the *t*-statistic. It is defined as the difference of the means of any two independent random variables, *ν* and *ν<sub>0</sub>*, divided by the standard error of the difference:

   <p style="text-align:center;"><img width=100px src="img/t_value.png"></p>

   Here, *μ<sub>v</sub>* and *μ<sub>v0</sub>* are the means of *ν* and *ν<sub>0</sub>* respectively, and the standard error of the difference between *μ<sub>v</sub>* and *μ<sub>v0</sub>* is given by:

   <p style="text-align:center;"><img width=150px src="img/standard_error_diff.png"></p>

   Here, *σ<sup>2</sup><sub>v</sub>* and *σ<sup>2</sup><sub>v<sub>0</sub></sub>* are the variances of the two experiences *ν* and *ν<sub>0</sub>* respectively, and *N<sub>v</sub>* and *N<sub>v<sub>0</sub></sub>* are the sample sizes of *ν* and *ν<sub>0</sub>* respectively.

1. Calculate the degrees of freedom. For Welch's t-test, the degrees of freedom are calculated as follows:

   <p style="text-align:center;"><img width=180px src="img/degree_of_freedom.png"></p>

   The degrees of freedom of *ν* and *ν<sub>0</sub>* are defined as:

   <p style="text-align:center;"><img width=100px src="img/df_v.png"></p>

   <p style="text-align:center;"><img width=100px src="img/df_v0.png"></p>

1. Compute the p-value from the area in the tails of the *t*-distribution:

   <p style="text-align:center;"><img width=20% src="img/p_value.png"></p>

1. Calculate the confidence reported in [!DNL Target]:

   <p style="text-align:center;"><img width=20% src="img/confidence.png"></p>

## Bayesian statistics {#bayesian-statistics}

Instead of computing a p-value from an approximated distribution, the report of a **[!UICONTROL Bayesian]** activity expresses results as probabilities, computed from the full posterior distribution of the goal metric of each experience. As a result, you can monitor a **[!UICONTROL Bayesian]** report continuously, since there is no statistical penalty for checking results before a fixed sample size is reached, and it can converge faster on smaller samples than **[!UICONTROL Welch's t-test]**.

The **[!UICONTROL Bayesian]** methodology also lets marketers feed in a hypothesis based on their past experimentation and results for the control variant.

The **[!UICONTROL Bayesian]** methodology is available only for activities whose primary goal metric is **[!UICONTROL Conversion]**. Activities with a **[!UICONTROL Revenue]** or **[!UICONTROL Engagement]** primary goal always use **[!UICONTROL Welch's t-test]**. For more information about selecting a methodology, see [Goals and settings](/help/main/c-activities/t-test-ab/t-test-create-ab/ab-goals-and-settings.md#section_statistical-methodology).

### Average lift and credible interval

<p style="text-align:center;"><img width=35% src="img/bayesian_1.png"></p>

Average lift and the credible interval together measure the performance improvement and its uncertainty in a **[!UICONTROL Bayesian]** activity. Average lift is the mean percentage change between a treatment and the control, while the credible interval defines the range within which the true lift falls at a specified probability.

### [!UICONTROL Chance to Beat Control]

<p style="text-align:center;"><img width=35% src="img/bayesian_2.png"></p>

**[!UICONTROL Chance to Beat Control]** is the probability that the goal metric of an experience outperforms the **[!UICONTROL Control]** experience, for example, "92% chance B beats A". This is the primary decision metric for a **[!UICONTROL Bayesian]** activity: a challenger experience is a candidate to replace **[!UICONTROL Control]** when its **[!UICONTROL Chance to Beat Control]** meets the decision threshold of the activity.

## Perform calculations offline

The [downloaded CSV report](/help/main/c-reports/c-report-settings/downloading-data-in-csv-file.md) includes only raw data. It does not include calculated metrics, such as revenue per visitor, lift, or the confidence used for A/B tests.

To compute these statistical quantities, download the [!DNL Target] [Complete Confidence Calculator](/help/main/assets/complete_confidence_calculator.xlsx) Excel file and enter the values of the activity.

{{$include /help/_includes/do-not-localize/c-reports/ai-augmented-statistical-methodology-statistical-calculations.md}}
