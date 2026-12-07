---
keywords: Targeting;target categories;target conditions;audience manager;custom profile parameters;visitor profile;custom user parameters;target rules
description: Learn how to use categories (such as Browser, Geo, Network, Operating System, Visitor Profile) to target content.
title: Get started with categories for audiences
feature: Audiences
role: User
level: Beginner
exl-id: 37d6435d-4139-47c5-a871-6595e089d052
TQID: https://experienceleague.adobe.com/gdwPSImsbXfvaX2Z4bL9-hGyLwo0b0q-At0fokUfYN8
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
---
# Get started with categories for audiences {#get-started-categories}

>[!BEGINSHADEBOX]

**On this page:** Learn how to target visitors with the categories of the audience builder, how rules are combined, and how to search and sort the list of audiences.

>[!ENDSHADEBOX]

[!DNL Adobe Target] can target on any of several category attributes. To create targeting rules (or groups) for each attribute, drag and drop the desired attributes into the audience builder pane.

![Attributes for audiences](/help/main/c-target/c-audiences/assets/attributes.png)

When a particular category is selected, one or more targeting conditions can be applied. For example, in the **[!UICONTROL Geo]** category, define a rule like City=San Francisco. After a rule is created, click **[!UICONTROL Done]**. A summary of the rule displays next to the targeting link for the level that is targeted.

## Combine conditions and rules {#combine-rules}

A rule can be refined by adding more conditions or by creating additional rules in other categories:

* **Multiple values in a category:** Adding multiple values creates an OR condition. The visitor has to match only one of the values to meet the targeting condition. For AND conditions on the same parameter, create a custom expression target.
* **Rules across categories:** The rules created across categories are combined with the AND operator. For example, to target only Firefox users from San Francisco who access the site from Google, set the **[!UICONTROL Geo]** category to target users from San Francisco, the **[!UICONTROL Browser]** category to target users who use Firefox, and the **[!UICONTROL Traffic Sources]** category to target users who come from **[!UICONTROL From Google]**. To create complex targeting rules that include OR operations across categories, create an expression target.

## Target profile parameters {#profile-parameters}

Custom profile parameters and `user.` parameters can also be targeted. When adding an audience, drag and drop **[!UICONTROL Visitor Profile]**, and then choose the parameter to use to target the activity. If the desired parameter does not display, the parameter has not been fired by an mbox.

## Search and sort the list of audiences {#search-sort}

Use the search box to search the **[!UICONTROL Audiences]** list. A search can use any part of an audience name, or a specific string enclosed in quotes.

The **[!UICONTROL Audience]** list can be sorted by audience name or by the date when it was last modified. To sort by name or date, click the column header, and then select to display audiences in ascending or descending order.

## Training video {#training-video}

+++ Creating audiences

This video includes information about using audience categories:

* Create audiences
* Define audience categories

>[!VIDEO](https://video.tv.adobe.com/v/17392)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-target-rules.md}}
