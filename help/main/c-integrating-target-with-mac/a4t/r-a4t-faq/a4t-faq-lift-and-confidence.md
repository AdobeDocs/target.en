---
keywords: faq;frequently asked questions;analytics for target;a4T;lift;ad hoc;report builder;confidence
description: Find answers to questions about lift and confidence when using Analytics for [!DNL Target] (A4T). A4T enables Analytics reporting for [!DNL Target] activities.
title: Lift and confidence - A4T FAQ
feature: Analytics for Target (A4T)
role: User
level: Intermediate, Experienced
exl-id: 42fd179b-944a-4a0a-b299-85ea4a7ea244
TQID: 'https://experienceleague.adobe.com/QirHdzsM8SfNeGdQPEPM51KUqD5TDFUQmaB4th4-htY'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: 891742a5-242d-5099-966a-ca76c17cd2d2
    internal-label: Analytics for Target (A4T)
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
---
# Lift and confidence - A4T FAQ {#a4t-faq-lift-and-confidence}

>[!BEGINSHADEBOX]

**On this page:** Learn the answers to frequently asked questions about lift and confidence when [!DNL Analytics] is used as the reporting source for [!DNL Target] (A4T).

>[!ENDSHADEBOX]

This page answers frequently asked questions about lift and confidence when [!DNL Adobe Analytics] is used as the reporting source for [!DNL Adobe Target] (A4T).

+++ Offline calculations for A4T

Offline calculations can be performed for A4T, but they require a step with data exports in [!DNL Analytics]. For more information, see [Statistical calculations in A/Bn tests](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

+++

+++ How lift and confidence are calculated

**Lift** is the percent difference between the results of the control page and a successful test variant.

**Confidence** is a probability, expressed as a percentage, that is equal to `1 - p-value`, where the `p-value` is computed from a t-test. For more information, see [Statistical calculations in A/Bn tests](/help/main/c-reports/statistical-methodology/statistical-calculations.md).

+++

+++ Lift and confidence not available on calculated metrics

Calculated metrics are not currently supported in lift and confidence functions. [!DNL Analytics] calculates metrics at an aggregate level, rather than at a visitor level. Confidence, in particular, is a visitor-level calculation.

Non-calculated (standard) events are supported in lift and confidence. They become the numerator in the lift function. The numerator cannot be a calculation itself. The denominator is the normalizing metric (impressions, visits or visitors). Some examples of standard events include orders, revenue, activity conversions, custom events 1-1000, and so on. Common optimization metrics, such as conversion rate (Orders/Visitor) and RPV (Revenue/Visitor), are supported in lift and confidence.

Examples of unsupported metrics or use cases include:

* Average Order Value (Revenue/Order, per Visitor). AOV is not supported because the numerator is a calculated metric. Instead, the recommendation is to consider the two influencing metrics of AOV: Revenue Per Visitor and Conversion Rate.
* Calculated metrics that are the sum of standard events. For example, ten different lead forms can be tracked in ten separate events, and then added together to get the total lead submissions. A recommended method to track these events is to implement a single lead submission event in [!DNL Analytics] and then use an eVar to collect the type of lead form. This method requires fewer variables and ensures that the single lead submission metric can be used in lift and confidence functions.

+++

+++ Confidence calculations in A4T

[!DNL Adobe Analytics] treats all metrics as non-binary, and therefore computes confidence and p-values in a manner that is different from the use of binary metrics in a regular t-test. Specifically, the calculations used by A4T allow for each user to have a continuous metric outcome (not just 1 or 0 for each user), so that the variance (or, relatedly, the standard deviation) for each experience must be calculated appropriately. Extreme orders are not considered. Also, the confidence calculation does not apply a Bonferroni correction for multiple offers.

+++

+++ Lift and confidence in Ad Hoc Analysis and Report Builder

Lift and confidence do not work in Ad Hoc Analysis or Report Builder, and they cannot be calculated manually for continuous variables. It is possible to calculate them manually for binary metrics.

+++

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-a4t-r-a4t-faq-a4t-faq-lift-and-confidence.md}}
