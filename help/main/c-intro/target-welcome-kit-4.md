---
keywords: welcome kit;target welcome kit;intro;introduction;getting started
description: Read tips from our panel of experts about using Adobe [!DNL Target] as part of your testing and personalization efforts.
title: "Chapter 4: Tips for using Target"
feature: Overview
role: User, Admin
level: Beginner, Intermediate
exl-id: 86437ad1-83ea-4670-b503-6c3c1fff0c16
TQID: 'https://experienceleague.adobe.com/c7wWYsy-0l8BCAlmPxtqthYjD1R6CiCsHEBrTYCjOR0'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2296997-5d79-4905-b32e-99b5aa892429
    internal-label: Search optimization
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: ff2b9b37-92e0-45fc-b853-379d44c08c89
    internal-label: Audience segmentation
---

# Chapter 4: Tips for using Target {#welcome-kit-4}

>[!BEGINSHADEBOX]

**On this page:** Learn 22 tips for getting more value from [!DNL Target], from using visitor data and audiences to designing tests and optimizing for mobile.

>[!ENDSHADEBOX]

Based on work with many [!DNL Target] users, this chapter summarizes ways to get more value from [!DNL Target]. Not all of these ideas apply right away, so keep this list at hand: as experience grows and the program matures, these tips help accomplish more with [!DNL Target].

## Data and audiences

The following tips explain how to deepen personalization by enriching visitor data and building better audiences.

+++ Deepen personalization by augmenting the visitor profile with additional data

Personalization with [!DNL Target] data works out of the box. Personalizing more deeply is possible by adding other data. The profile can be augmented with historical data from [!DNL Adobe Analytics] and real-time data from [!DNL Adobe Audience Manager]. Customer Attributes, a feature within the People core service in [!DNL Adobe Experience Cloud], also brings CRM data, second-party partner data, and third-party purchased data into [!DNL Target].

For example, purchase data from a point-of-sale system can be associated with a visitor profile. To do that, create a CSV file with up to 200 offline variables, and either upload it directly into [!DNL Adobe Experience Cloud] through a file upload, or use FTP to host the file and schedule regular updates. Once the Customer Attributes are in [!DNL Adobe Experience Cloud], they can be mapped to [!DNL Experience Cloud] solutions like [!DNL Adobe Analytics] and [!DNL Target], where they are available for analysis, testing, and personalization.

For step-by-step instructions, see [Custom attributes](https://experienceleague.adobe.com/docs/target/using/audiences/visitor-profiles/working-with-customer-attributes.html).

**Good to know:** [!DNL Target] is an open and agnostic platform that works well with different technologies, so CRM or purchased data can be added in many different ways. This allows choosing the method that works best for the organization.

For more information, see [Methods to get data into Target](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html){target=_blank}.

+++

+++ Personalize more deeply by blending Target audiences with other Adobe Experience Cloud audiences

Blending audiences that live in different [!DNL Adobe Experience Cloud] solutions provides a much broader understanding of customers and the ability to personalize more deeply. For example, although [!DNL Target] provides real-time audience data, [!DNL Adobe Analytics] provides historical audience data. Combining the two can help identify when the behavior of a customer is consistent, and when there might be an opportunity to act on a new behavior. To do this, click the drop-down menu next to **[!UICONTROL All Visitors]** when creating an activity, select the check boxes of up to twenty audiences, click **[!UICONTROL Combine Multiple Audiences]**, and click **[!UICONTROL Save]**.

For step-by-step instructions, see [Combining multiple audiences](/help/main/c-target/combining-multiple-audiences.md).

**Good to know:** [!DNL Adobe Audience Manager] audiences are available in [!DNL Target] automatically. [!DNL Adobe Analytics] audience sharing requires some manual setup: select the check box labeled **[!UICONTROL Make this an Experience Cloud audience]** during the audience building process in [!DNL Analytics]. Then, from [!DNL Target], click **[!UICONTROL Import Experience Cloud audiences]**.

+++

+++ Export data from Target to use with third-party tools

With response tokens, administrators can get data out of [!DNL Target] and into third-party tools. This can be helpful to add [!DNL Target] data to data collected in a survey tool. For example, if a survey shows that a sample of a population scored an experience a "9" and another scored an experience a "4", the [!DNL Target] data shows who saw experience A and who saw experience B. Response tokens can also export [!DNL Target] data to an internal data warehouse. To do this, click **[!UICONTROL Administration]**, then toggle the switch next to the desired response token to the on position. Next, create an activity. The data is then ready to be transferred to the third-party vendor. Debugging tools verify that [!DNL Target] is exporting the data.

For step-by-step instructions, see [Response tokens](/help/main/administrating-target/response-tokens.md).

**Helpful hint:** Before an administrator can activate a response token associated with a third party, a developer needs to set up a partnership with that third-party company.

**Do this first:** Make sure that at.js version 1.1 or later is used. With a previous version, the response tokens are visible, but at.js cannot use them.

+++

+++ Build audiences from these key variables to increase the value of an activity

When building audiences for targeting or testing promotions and offers, first consider these variables:

* **Behavioral:** site visit patterns and purchase patterns
* **Referrer:** referring sites and campaigns
* **Temporal:** times of day, days of the week, and seasonal factors
* **Offline:** visit and purchase patterns at physical stores
* **Environment:** country of origin, operating system, and browser type

+++

## Administration and activity setup

The following tips cover user access, activity setup options, and QA.

+++ Give users the level of access needed to do their job

[!DNL Target Premium] allows administrators to control the level of access given to different internal and external teams, which makes it possible to work with the data of the organization while keeping it safe.

For more information, see [Enterprise user permissions](/help/main/administrating-target/c-user-management/property-channel/property-channel.md).

**Helpful hint:** When adding users, if the name of a team member has not been previously added to the organization, such as might be the case with a third-party agency employee, entering their email address and password triggers an email invitation to join the workspace of a team.

In [!DNL Target Standard], [three levels of access](/help/main/administrating-target/c-user-management/c-user-management/user-management.md) can still be assigned, with read-only, editor, and approver roles.

+++

+++ Discover how an offer performs across a customer journey by testing it across each page in the journey

Testing an offer, such as free shipping, across each page of a customer journey shows how the offer performs during a journey that takes place across multiple pages of a website.

For step-by-step instructions, see [Multipage activity](/help/main/c-experiences/c-visual-experience-composer/multipage-activity.md).

**Helpful hint:** Changing the URL after a page range is specified resets the experience, so the variations that were specified no longer appear. When the URL needs to change, redefine the experience.

+++

+++ Test an offer with different audiences to discover if audiences have different preferences

With Experience Versions, one test can run with variations for as many audiences as needed. For example, a banner ad offering free shipping can use imagery and currency variations for customers in the U.S., U.K., and the U.A.E. without running tests for three different audiences.

For step-by-step instructions, see [Multiple experience audiences in an A/B Test](/help/main/c-activities/t-test-ab/t-test-create-ab/target-experience-to-multiple-audiences.md).

+++

+++ Save time by replicating activity experiences on similar pages

A variation created on one web page, such as a new button color, can be applied automatically to all pages that share the same template. Pages can be specified, or the variations can be applied to all similar pages across the website.

For step-by-step instructions, see [Include the same experience on similar pages](/help/main/c-experiences/c-visual-experience-composer/temtest.md).

+++

+++ Reduce clutter in the Audience Library by creating one-time audiences

When targeting a segment that is known not to be targeted again, for example customers affected by an unexpected weather event, a one-time-use audience helps get the job done without adding clutter to the Audience Library. This makes it easier to find audiences that are used over and over again.

For step-by-step instructions, see [Create an activity-only audience](/help/main/c-target/creating-activity-only-audience.md).

**Highly requested capability:** Customers asked for the ability to keep single-use audiences from being automatically saved to the Audience Library. They no longer have to delete audiences manually to keep their libraries organized.

+++

+++ Run simple tests faster by not putting them through the standard QA process

Waiting weeks for an activity that is ready to go to complete the standard QA process slows down testing. Most activities can be QA-tested by passing a few QA links to colleagues to try them on various browsers. Efforts that dramatically change site function most likely need more QA testing, but there should be fewer of those activities and far more basic activities. Adding better rights controls so that fewer people can push things fully live also adds meaningful limits and makes it possible to accomplish what is needed without sacrificing speed and efficiency. Another option is to designate an IT resource to provide timely oversight of the QA process.

For step-by-step instructions, see [Activity QA](/help/main/c-activities/c-activity-qa/activity-qa.md).

+++

## Test design and traffic

The following tips cover where to test, how complex a test should be, and where in the funnel to test.

+++ Run tests on high-traffic pages so they reach statistical significance quicker

Many marketers launch optimization programs for audience segmentation and targeting without checking whether the traffic levels and the audiences represented provide significant results within the testing time frame for their optimization and conversion goals. To avoid this common mistake, determine the following in advance:

* The number of daily unique visitors of the page
* The conversion rate of the page
* How long the test is expected to run before it can confidently be called complete

**Helpful tip:** Use the [!DNL Adobe Target] [Sample Size Calculator](/help/main/c-activities/t-test-ab/sample-size-determination.md#section_6B8725BD704C4AFE939EF2A6B6E834E6) to determine the sample size needed for a successful test.

+++

+++ Design simpler tests to make sure they can be created and implemented

After all aspects of test design are considered, a plan can get very complex. Based on where the business is with testing, and on the ability of the group to design, code, execute, and analyze the results, determine whether the test seems too ambitious. If it is, reduce its scope and complexity. It is better to start small than not to perform the test at all, because impactful lift cannot be delivered if the test never launches. It is important to balance the aspirations of the team with the realities of resources and abilities.

+++

+++ Break complex tests into smaller test activities to make them achievable

Instead of developing one large test with multiple variables and complex development, develop a series of smaller, less complex tests with minimal variables. This allows a deeper understanding of test performance based on specific variables. It also reduces the technical issues that come with the development of larger projects.

![Break complex tests illustration](/help/main/c-intro/assets/break-complex-tasks.png)

+++

+++ Maximize test impact by testing closer to the end of the conversion funnel

Testing as close as possible to the page where visitors click Complete Purchase, Submit Application, or otherwise complete a conversion tends to deliver the most impactful results. Visitors who reach the end of the funnel are more qualified, have invested more time, and are ready to purchase, so testing insights about their preferences and actions can help make profitable changes. Pages on the purchase path are critical to conversion rates, so tests conducted on those pages should be socialized to key stakeholders before they are rolled out.

![Conversion funnel illustration](/help/main/c-intro/assets/conversion-funnel.png)

+++

## Results, iteration, and communication

The following tips cover how to act on test results and how to share them.

+++ Constantly update tests to make iterative improvements

If the hypothesis did not prove to be true, think of ways to improve the test. Even if none of the tested experiences performed better, the experiment was not a waste of time. A successful test does not always mean a boost in revenue or conversions. If the test supported the hypothesis, the work is on the way to developing a general theory. Even when there is a clear winning result, do not stop there. Too often, marketers test once and then bank on those results without understanding what led to the success. Instead, plan to iterate on those results to figure out why the front-runner was ahead. This leads to deeper insights for future campaigns.

+++

+++ Compare tests and personalization activities for ideas to improve targeting

Comparing the conversion performance of different audiences within different tests at different locations can help focus and refine the optimization strategy of a company. Test comparisons identify which audiences are most valuable to test, which should receive targeted experiences, and what types of experiences are most likely to elicit a response.

For example, a financial services customer ran a promotional campaign for a credit card that involved professional sporting event incentives. Through partial factorial multivariate testing of its landing pages, the customer was able to optimally balance messaging about credit card benefits with sporting incentives to target distinct audiences from its customer base. This approach allowed the company to capitalize on and maximize conversion during a time-sensitive window surrounding a major sporting event.

+++

+++ Make tests useful by launching them only if the data can be acted on

A test is pointless without clarity about how to act on the data. This includes knowing the key success metric, what needs to happen to push a winner, how to follow up on test results, and what to do with the audience information. For a speedy and successful test, every group involved in the test (developers, creatives, testing specialists, and others) needs to be aware of its role before the test launches.

+++

+++ Before launching a test, be sure the business supports pushing the winner

Successful optimization organizations believe in the concept of testing and understand that professional opinions about which experience will win a test do not always prove true. They determine the winner based on a solid foundation of data, and are eager and willing to push the winning experience live after the results are in, even if it is not in line with expectations or seems counterintuitive.

For example, an Adobe healthcare services customer recently demonstrated the value of testing by showing that a hero banner that the team had considered certain to succeed actually negatively impacted conversion. If an organization has not yet fully embraced testing, it is best to first conduct simpler, smaller scope tests so that changes from test results can be made incrementally.

+++

+++ Announce the launch of a test to avoid concern when the site changes

One of the benefits of setting up activities to use QA parameters is that the links can be shared with everyone on the team. This makes more people aware of the activity and ensures that they do not assume the site is not functioning properly when they encounter a test variant.

After the tests finish, communicating campaign launches, test results, and especially lessons learned builds awareness of and interest in the test results. Sharing the results with everyone in the organization also avoids retesting a hypothesis, educates everyone about what works, and helps them fundamentally challenge their own ideas of what works based on the findings. It is a good idea to prepare a template to use each time for sharing findings and key learnings. Then consider creating a sharable book or Microsoft PowerPoint deck that cumulatively captures these learnings.

+++

## Mobile

The following tips cover mobile activities, search, and campaigns.

+++ Tap into mobile functionality to create more innovative mobile activities

The tablet and smartphone user experiences need to focus on touch-driven controls as the primary visitor interaction rather than mouse clicks and keyboard controls. Take advantage of mobile display controls, including finger swipe, touch, drag, pinch, and zoom. Use simple, large buttons to designate interactions and navigation, such as a large shopping cart or video play button. When designing for mobile retail, incorporate rich product visualization that is optimized for the device type. Always look for opportunities to shift the user experience focus to embedded, large viewers or full-screen interactive zoom and pan, 360-degree spin, and enhanced video functionality.

+++

+++ Help mobile visitors find what they want by optimizing mobile search

Mobile users have high intent. The majority of them use search before they do anything else on m-commerce sites, which makes mobile site search optimization crucial. To improve search engine optimization (SEO) for mobile, use explicit navigational cues for easy browsing. Also implement auto-suggest and autocorrect in search input boxes to address the difficulty of mobile typing. Provide compelling, relevant search results optimized for screen size and location.

+++

+++ Reach mobile audiences better using time-of-day targeting for mobile SEM campaigns

Day parting mobile campaigns into different segments throughout the day helps understand how and when to reach the audience and how to better manage the daily advertising spend.

Many marketers make the mistake of failing to allocate enough budget to capture that share of voice in the hours when the use of particular devices is heaviest, which forgoes a lot of revenue and leads.

For instance, tablet usage typically spikes in the evening hours, and many users browse while watching television. In contrast, smartphone users typically access content on the go. Peak conversion times also vary by industry, so it is important to understand when the unique customers of a business are most likely to act.

+++

## Keep in mind

The following ideas are worth considering before moving on to [Chapter 5: Inspiration for testing and personalization activities](/help/main/c-intro/target-welcome-kit-5.md).

### Be intentional when creating tests

* Control the flow with intentional eye paths focused on conversion points.
* Use real estate to advantage.
* Use image focus so that images work for the test and are not decoration.
* Reduce clutter, friction, and blur with simplified copy.
* Include effective calls to action when the user needs to take action.
* Add credibility through user-generated content where possible.

### Simplify the website

* Do not "make" customers read. They will not.
* Make content easy to scan.
* Use bulleted copy blocks.
* Ensure that the copy follows a clear, sequential thought process.

### Use effective calls to action (CTAs)

* Consider the perspective of the customer.
* Use action-oriented language.
* Consider the motivation for conversion.
* Address the result of conversion.
* Make sure that CTAs are seen.

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-welcome-kit-4.md}}
