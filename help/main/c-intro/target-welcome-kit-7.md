---
keywords: welcome kit;target welcome kit;intro;introduction;getting started
description: Get started with a first activity in Adobe [!DNL Target] to obtain ROI on the investment.
title: "Chapter 7: Create and run your first [!DNL Target] activity"
feature: Overview
role: User
level: Beginner
exl-id: 4d07b088-a577-4c82-b35f-18d0be8428d8
TQID: 'https://experienceleague.adobe.com/q9wWzcT6SV-CjcPBnxGmf4Nqwh8hIFBclxBo5O8nQ-M'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
---

# Chapter 7: Create and run your first [!DNL Target] activity {#welcome-kit-7}

>[!BEGINSHADEBOX]

**On this page:** Learn how to choose a route, generate an idea, and plan a first [!DNL Target] activity with the Activity Planner before building and launching it.

>[!ENDSHADEBOX]

A first [!DNL Target] activity for a website, mobile site, or mobile app does not need to be overly complex, but it can provide quick ROI and show the potential of using [!DNL Target] to test and personalize. Depending on the organization and its focus, there are three routes for that first activity.

Key to a first activity is establishing a baseline of the business metric to improve, such as revenue, click throughs, form submissions, or completed registrations. In an A/B test, the current experience or offer can often be used as a "control", and the impact of a variant of that experience or offer is measured against it. With most personalization activities, the performance of the current experience is ideally determined before a personalized version launches. This makes it possible to measure the impact of personalization.

## Choose a route for the first activity

### Route 1: A/B testing to all visitor traffic

A basic [A/B Test activity](/help/main/c-activities/t-test-ab/test-ab.md) tests one variation of an offer or experience against one or more other variations to see which ones visitors prefer. When only the winning variant is needed, AI can deliver quicker results by selecting [Auto-Allocate](/help/main/c-activities/automated-traffic-allocation/automated-traffic-allocation.md) in the second step of the A/B test setup workflow.

Example: A media company tests its current copy for a gift subscription offer on its web or mobile site homepage to see which variation leads more visitors to purchase a gift subscription. With Auto-Allocate, the activity shifts more traffic to the winning variant as the test runs. Otherwise, the winning experience is pushed live manually after the test concludes.

### Route 2: Personalize to a specific audience

An [Experience Targeting](/help/main/c-activities/t-experience-target/experience-target.md) (XT) activity targets a specific audience that is known to be valuable with an offer or experience that is known to resonate with it.

Example: An airline targets its platinum level members with a special offer that doubles their points on their next flight purchase to reward them and further build customer loyalty.

### Route 3: Apply AI and automation to personalize at scale to individual visitors

An AI-driven activity can deliver the best experience out of several to each visitor by selecting [Auto-Target](/help/main/c-activities/auto-target/auto-target-to-optimize.md) in the second step of the A/B test setup workflow. Using Auto-Target for a first activity is useful when it is not known which experience will resonate with different visitors. With Auto-Target, machine learning evaluates and scores predictive attributes in real time and determines which attributes of visitors are most important in deciding which experience to deliver.

Example: A telco that sells multiple phone brands and models turns on Auto-Target to use automation and machine learning to determine which of four different experiences or offers on its homepage or mobile app opening screen will best resonate with its wide variety of visitors.

## Generate an activity idea

A basic button color or copy change test is possible, but a test that shows how [!DNL Target] can move the business metrics that matter is more valuable. Ideally, the activity also draws the attention of executives in the C-suite and leaders in the business units.

The following are a few ways to come up with activity ideas that are simple to implement but can make a big business impact:

* **Use what is already known.** Customers might already be well known, with a good sense of what will resonate with them. Use that to develop personalized experiences.
* **Use the analytics solution.** Look for places on the site where customers dropped out of a purchase flow or bounced off a page. Review the pages and hypothesize what might be causing them to exit before taking the desired action.
* **Use observation.** Look at a few key pages on the website and use gut feel to identify things that need improvement. A product details page might be too crowded and wordy, so simplify it. A purchase button might be hard to find, so move it to a more noticeable location.
* **Look at competitors.** A quick review of competitor websites might reveal designs, offers, copy, and other elements that appear highly effective in driving business results. Consider ways to try those approaches on the site.
* **Use customer feedback.** Customers might have suggested improvements to their experience through an online survey or on customer service calls. Identify a pain point that several have mentioned, and come up with an experience that might eliminate it.

A proposed test idea should be explainable, ideally with data, in terms of why it can improve the customer experience and the metrics that matter to the business.

## Plan the activity with the Activity Planner

The [Adobe Target Activity Planner](/help/main/assets/activity-planner.pdf) is included as a standalone PDF that can be saved and used over and over again. Click the link to view the PDF file, and right-click to download it. Each area of the planner needs to be completed to run an effective activity. Use the planner when brainstorming ideas for testing and personalization activities with others.

![Adobe Target Activity Planner](/help/main/c-intro/assets/activity-planner.png)

The following list describes the type of thought that goes into each area of the planner:

* **What can be improved?**

  Select the channel or touchpoint to improve. Add the URL for the item or describe it. In this case, add the URL of the web page for which a test variation or personalized experience is planned.

* **What is your hypothesis?**

  Clearly explain the issue with the current web page experience, including any data or source used to identify the issue. Explain what is planned to change and why the change is believed to improve the customer experience. Finally, explain the expected result and describe the business value, in terms of business success metrics, that the new experience is believed to deliver.

* **What type of activity is needed?**

  Select the check box of the activity type to run. [Target activity types](/help/main/c-activities/target-activities-guide.md) and [Chapter 2: Target at a glance](/help/main/c-intro/target-welcome-kit-2.md) describe the different activity types available.

* **Who is the target audience?**

  In an A/B test with a control experience and a variant, for example, the entire visitor population can be included. By default, [!DNL Target] delivers 50 percent to the control and 50 percent to the variant. When personalizing, describe the audience or audiences to personalize to. When using AI, note that AI personalizes to the individual. The hypothesis should state why a specific audience is chosen for an activity, if one is chosen.

* **What are the primary and secondary metrics for measuring the impact of the activity?**

  Describe the business metrics that indicate the success of the activity, for example increased revenue per visitor (RPV), conversion rate, or average order value (AOV). The more the impact ties to the business bottom line, the better, so tying the impact to revenue is ideal.

  The secondary metrics follow the same approach. Select a metric that helps measure the impact of the activity on the business.

* **What resources and teams need to be involved?**

  If the activity requires the assistance of a designer, a web developer, or a data analyst, document that here, explaining what each needs to do as part of the activity.

* **If running a test, how long does this test need to run to reach significance?**

  A certain number of visitors in the test population is needed to draw a statistically significant conclusion from the test. With only two participants, for example, there would be little confidence in the results.

  [!DNL Target] relies on statistical principles to determine whether the results of a test are statistically valid. The [!DNL Adobe Target] [Sample Size Calculator](/help/main/c-activities/t-test-ab/sample-size-determination.md#section_6B8725BD704C4AFE939EF2A6B6E834E6) helps determine how long to run a test, based on the confidence needed in the results. Click the **[!UICONTROL Learn More]** link in this box of the planner to open and use the calculator.

* **How important is this activity?**

  No organization has unlimited resources to run all the testing and personalization activities it wants. Use this area to assign a number, for example from 1 to 5, or a label such as low, medium, or high, that reflects the relative importance of the activity to the business. In many cases, an activity is prioritized by considering the level of effort, time, and cost of setting it up against the level of payoff it might deliver.

* **What are the results?**

  After the activity completes, document the results, tying them to the original hypothesis, any important audiences used in the activity, and the primary and secondary success metrics noted above. [Chapter 8: Communicate your activity results](/help/main/c-intro/target-welcome-kit-8.md) describes how to communicate those results.

* **What needs to be refined in the activity? What are the next steps?**

  Activity results often provide insights into the next actions. If an experience variation was wildly successful, it might be worth hard-coding it into the website. There might be opportunities to apply that success on other similar pages. The results might also point to more work needed to improve the customer experience on the page. Use this area to document key learnings from the activity and what will be done based on those learnings.

## Open Target and create and launch the activity

After the Activity Planner is completed, build the activity in [!DNL Target]. In [!DNL Target], a web page can be modified in the [Visual Experience Composer](/help/main/c-experiences/c-visual-experience-composer/visual-experience-composer.md#vec-overview). For step-by-step instructions, see [Create an A/B Test activity](/help/main/c-activities/t-test-ab/t-test-create-ab/test-create-ab.md#create-ab-activity).

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-welcome-kit-7.md}}
