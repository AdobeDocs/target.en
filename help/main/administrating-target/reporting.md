---
keywords: report;reports;reporting;experience cloud solution;timezone;time zone;currency;exclude IPs;estimated lift in revenue;revenue;lift in revenue;fine-grained priorities;fine-grained
description: Use [!DNL Target], [!DNL Adobe Analytics], or [!DNL Adobe Customer Journey Analytics] as the reporting source, specify the default time zone and currency format, add IP addresses to exclude from reporting, and more.
title: Configure reporting in [!DNL Target]
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: fd83e60e-64a6-4d0e-909f-480d13bac32b
TQID: 'https://experienceleague.adobe.com/Vdi1o6bvCbgrhWUrJfCOyxqN3JkhEe3Rd9J-3NmLVyY'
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
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Configure reporting in [!DNL Target] {#reporting}

>[!BEGINSHADEBOX]

**On this page:** Learn how to configure the account-wide reporting settings: the reporting solution, the time zone and currency, the IP addresses to exclude, the estimated lift in revenue, and the fine-grained priorities.

>[!ENDSHADEBOX]

Configure the general settings used in [!DNL Adobe Target] reporting. These settings apply to the entire [!DNL Target] account.

{{permissions-update}}

To access the **[!UICONTROL Reporting]** configuration page, click **[!UICONTROL Administration]** > **[!UICONTROL Reporting].**

>[!NOTE]
>
>The time zone, currency, and IP addresses to exclude settings apply to activities that use [!DNL Target] reporting. These settings do not apply to activities that use [Analytics for Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md) or [!DNL Customer Journey Analytics] as the reporting source.

![Reporting page](/help/main/administrating-target/assets/reporting.png)

The following settings are available on this page, in addition to the [reporting solution](#solution):

* **Time zone for reporting:** Specify the time zone to use for reporting.
* **Currency for reporting:** Specify the currency to use for reporting.
* **IPs to exclude from [!DNL Target] reporting data:** Specify any IP addresses to exclude from the reporting data, entering each IP address on a new line. For example, excluding internal company addresses helps ensure that the reporting data reflects customer interactions on the website.
* **Show estimated lift in revenue:** The estimated lift in revenue can be shown when a monetary value is entered for the goal. [!DNL Target] can estimate the revenue lift that would be attained if all users view the winning experience. The estimated lift feature is disabled by default.

  Only [!DNL Experience Cloud] Admin users can enable or disable this feature. When estimated lift is disabled, the corresponding fields do not appear in the interface. Disabling the feature does not result in a loss of data, including the data used for the estimates, because the estimates are based on data that is collected whether or not the feature is enabled. For more information, see [Estimate lift in revenue](/help/main/administrating-target/r-target-account-preferences/estimating-lift-in-revenue.md).

* **Enable fine-grained priorities:** Allows numerical priority entries from 0 to 999. Depending on the settings, the UI and options for **[!UICONTROL Priority]** vary: the legacy settings of Low, Medium, or High are available, or fine-grained priorities from 0 to 999 can be enabled.

  The priority is used if multiple activities are assigned to the same location with the same audience. If two or more activities are assigned to the location, the activity with the highest priority displays.

## Reporting solution {#solution}

Set the options that determine what data is used for results and reports.

Select the reporting source for activities: [!DNL Target], [!DNL Adobe Analytics], or [!DNL Adobe Customer Journey Analytics]. The reporting source can also be selected per activity in the three-part guided workflow while creating the activity.

The account-level setting determines which activities can be created and activated:

|Account-level setting|Activities that can be created and activated|
|---|---|
|**[!DNL Adobe Target]**|Activities that use [!DNL Target] reporting|
|**[!DNL Adobe Analytics]**|Activities that use [!DNL Analytics] (A4T) reporting|
|**[!DNL Adobe Customer Journey Analytics]**|Activities that use [!DNL Customer Journey Analytics] reporting|
|**[!UICONTROL Select per activity]**|Any activity that is supported by the reporting source selected for it|

To use an activity with a different reporting source than the account-level setting, change the setting to **[!UICONTROL Select per activity]**.

Some activity types have exceptions:

* **[!UICONTROL Automated Personalization]** (AP): Creation and activation are allowed irrespective of the reporting source selected. AP activities are not supported when [!DNL Analytics] ([Adobe Analytics as the reporting source for Adobe Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md)) or [!DNL Customer Journey Analytics] ([Adobe Customer Journey Analytics as the reporting source](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md)) is chosen for an activity. Even when either of them is specified as the reporting source, [!DNL Target] is used as the reporting source for AP activities.
* **[!UICONTROL Auto-Target]**: Creation and activation are allowed irrespective of the reporting source selected at the account level. Auto-Target activities are not supported when [!DNL Customer Journey Analytics] is chosen as the reporting source for an activity. When [!DNL Customer Journey Analytics] is specified as the reporting source for Auto-Target activities, [!DNL Target] or [!DNL Analytics] can be used as the reporting source.
* **[!UICONTROL Auto-Allocate]**: These activities can use [!DNL Customer Journey Analytics] as the reporting source. See [Create an activity that uses [!DNL Customer Journey Analytics] as the reporting source](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md#create-an-activity-that-uses-customer-journey-analytics-as-the-reporting-source).

For a matrix of the supported activities, see [Supported activity types](/help/main/c-integrating-target-with-mac/a4t/a4t.md#section_F487896214BF4803AF78C552EF1669AA) for [!DNL Analytics] (A4T) and [Supported activity types](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md#supported-activities) for [!DNL Customer Journey Analytics].

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-reporting.md}}
