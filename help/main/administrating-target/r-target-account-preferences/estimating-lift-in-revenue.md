---
keywords: revenue lift;revenue;estimating lift in revenue;calculate lift;estimated value
description: Estimate the lift that might be achieved if every visitor sees the winning experience, if the trends continue as they have during the test.
title: Estimate lift in revenue
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: a3c5e20e-f5d5-4b6f-b169-59d5916584ab
TQID: 'https://experienceleague.adobe.com/eWWLgz5vRvlFKz5k52nASWHGRx4uzbxbPqcWD8sSzBE'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Estimate lift in revenue {#estimating-lift}

>[!BEGINSHADEBOX]

**On this page:** Learn how [!DNL Target] estimates the revenue lift if all visitors see the winning experience, and when the estimate is not shown.

>[!ENDSHADEBOX]

>[!NOTE]
>
>Estimated lift is not available for **[!UICONTROL Experience Targeting]** (XT) activities at this time.

[!DNL Adobe Target] can estimate the revenue lift that would be attained if all visitors see the winning experience and the trends continue as they did during the test. The estimate is based on the lift achieved by the winning experience and on the total number of visitors over the life of the activity.

>[!IMPORTANT]
>
>The estimated lift is only an estimate. Its accuracy depends on a number of factors, including projected figures if current trends continue. The values are based on past performance and should not be used for financial guidance. Future results may vary.

The estimated lift feature is turned off by default. Only [!DNL Experience Cloud] Admin users can enable or disable it in the account preferences. For more information, see [Configure reporting](/help/main/administrating-target/reporting.md). When the feature is disabled, the corresponding fields do not appear in the interface. Disabling it does not result in a loss of data, including the data used for the estimates, because that data is collected whether or not the feature is enabled.

## How the estimate is calculated

The estimated lift in revenue is based on the Revenue Per Visit (RPV) of the **[!UICONTROL Primary Goal]** metric, using the following formula:

`(<winning experience RPV> - <control experience RPV>) * <total number of visitors in the activity>`

The result is condensed and rounded to a maximum of one decimal place when the condensed form has only one digit before the decimal. For example: $1.6M, $60K, $900, $8.5K, $205K.

Consider the following examples:

* The winning experience shows a lift of $0.59 and the control experience shows a lift of $0.15, a difference of $0.44 per visitor. With 75,000 visitors, the lift in revenue is $33,000 if all visitors see the winning experience and current trends continue.
* The winning experience shows a lift of $0.17 over the control experience, and the test has had 192,000 visitors. The expected revenue lift is $32,640 if current trends continue.

The estimated revenue if 100% of visitors view the winning experience appears at the top of the [!DNL Target] reports.

## Estimated value of a goal

When setting up the goals of an activity, the **[!UICONTROL Estimated Value]** field provides a monetary value for the goal. This value enables [!DNL Target] to calculate the estimated lift in revenue. The field is optional, but the incremental revenue of any non-revenue metric cannot be calculated without it. The data type is currency, and the field is shown progressively after the user indicates the action taken to satisfy the goal.

The estimated lift in revenue field shows "---" in the following circumstances:

* There have not been enough visitors to calculate a reasonable estimate.
* No estimated value has been provided for the metric on the metric setup page.
* The best performing experience is the control.

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-r-target-account-preferences-estimating-lift-in-revenue.md}}
