---
keywords: variables;profiles;parameters;built in profiles;methods;url variables;geo profiles;third party profiles;mbox variables;campaign variables;customer attributes
description: View a list of various profiles, variables, and parameters that are useful in profile scripts in Adobe Target.
title: Which Profiles, Variables, and Parameters Are Used in [!DNL Target]?
feature: Audiences
role: User, Developer
level: Experienced
exl-id: 96ef9a56-fe76-428e-a164-c01829fdf45d
TQID: https://experienceleague.adobe.com/YMF4eXnu758kloK--c2mBzP-rwLBNRO2jLoV6s-P5JM
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
---
# Profile and variable glossary {#profile-variable-glossary}

>[!BEGINSHADEBOX]

**On this page:** Find the built-in profiles, variables and parameters that are useful in profile scripts in [!DNL Adobe Target].

>[!ENDSHADEBOX]

This page lists profiles, variables and parameters that are useful in profile scripts.

## Built-in profiles {#built-in-profiles}

### User profiles {#user-profiles}

| Profile | Notes |
|--- |--- |
|user.activeActivities<br>user.activeCampaigns|Return the campaign ID for all campaigns/activities that the user is in, even if the user has not interacted with the campaign/activity in the current session.|
|user.pcId||
|user.sessionId||
|user.categoryAffinity||
|user.categoryAffinities|Return an array of the affinities that a visitor has populated|
|user.isFirstSession||
|user.isNewSession||
|user.daysSinceLastVisit||
|user.browser|The user agent|
|user.browserType|Returns the browser type, for example, safari, chrome, and so on.|
|user.parameter|Persistent profile attributes created from profile scripts. Also references "system" profiles like geolocation, visit count, and so on.|

### Request header profiles {#header-profiles}

| Profile | Notes |
|--- |--- |
|user.header|All `user.header` profiles are built-in from mbox request header data|
|user.header('x-forwarded-for')|The public-facing IP address of the network connection that the visitor is on.<br>This address can be obtained in several ways, for example [whatismyip.com](https://www.whatismyip.com/). The IP address is not the NAT address (internal address), starting with 10., 192.168., or 172.<br>Note: user.header('x-cluster-client-ip') has been deprecated. |
|user.header('host')|Website hostname|
|user.header('cookie')|Visitor cookie data|
|user.header('user-agent')|Visitor browser user-agent|
|user.header('accept-language')|Visitor language|
|user.header('accept-encoding')|Visitor character encoding|
|user.header('accept')|Visitor language and character encoding|
|user.header('connection')|Server connection. For example:  keep-live|
|user.header('referrer')|Website URL of visitor current page. Does not work for Internet Explorer.|

### Methods {#methods}

| Method | Notes |
|--- |--- |
|user.getLocal('param_name');|Retrieve the value that was set using `user.setLocal`.|
|user.setLocal('param_name','value')|Create persisted profile values within a profile script. These values persist just like a profile script, but they can be accessed only within the script in which they were set.|
|user.get('param_name')||
|profile.get('param_name')|The correct way to obtain a profile parameter to use in a profile script is the profile.get('param_name') method.|
|profile.param('param_name');||
|profile.parameter('parameter_name');|Mbox parameters that are made persistent due to their  profile.  prefix.|

### Other profiles {#other-profiles}

| Profile | Notes |
|--- |--- |
|profile.browserTime|The visitor's local browser time. For system time, create a new date object in the profile script|
|profile.averageDaysBetweenVisits||
|profile.sessionCount||
|profile.mobile.isTablet|Visitor device is a tablet.<P>**NOTE**: This profile replaces the deprecated legacy Browser is iPad audience category. See [Browser](/help/main/c-target/c-audiences/c-target-rules/browser.md#profile-scripts) for more information.|
|profile.mobile.isMobilePhone|Visitor device is a mobile phone.<P>**NOTE**: This profile replaces the deprecated legacy Browser is iPhone audience category. See [Browser](/help/main/c-target/c-audiences/c-target-rules/browser.md#profile-scripts) for more information.|
|parameter=|Generic term for additional values passed with an mbox, usually as name/value pairs. Not persistent unless made so with `profile.parameter` or `user.parameter`.|

## URL variables {#url-variables}

|  `landing`  | `referrer`  | `page`  |
|---|---|---|
|  `landing.url`  | `referrer.url`  | `page.url`  |
|  `landing.domain`  | `referrer.domain`  | `page.domain`  |
|  `landing.protocol`  | `referrer.protocol`  | `page.protocol`  |
|  `landing.param`  | `referrer.param`  | `page.param`  |
|  `landing.query`  | `referrer.query`  | `page.query`  |

## Geo and mobile carrier profiles {#geo-profiles}

The following profiles are available. For more information, see [Geo](/help/main/c-target/c-audiences/c-target-rules/geo.md#profile-scripts-tokens).

* `profile.geolocation.country`
* `profile.geolocation.state`
* `profile.geolocation.city`
* `profile.geolocation.zip`
* `profile.geolocation.dma`
* `profile.geolocation.domainName`
* `profile.geolocation.ispName`
* `profile.geolocation.connectionSpeed`
* `profile.geolocation.mobileCarrier`
* `profile.geolocation.latitude`
* `profile.geolocation.longitude`

## Mbox variables {#mbox-variables}

| Variable | Notes |
|--- |--- |
|`mbox.name`||
|mbox.param('param_name')||
|Parameters automatically passed with every request:<ul><li>mbox.param('browserHeight')</li><li>mbox.param('browserTimeOffset')</li><li>mbox.param('browserWidth')</li><li>mbox.param('colorDepth')</li><li>mbox.param('mboxXDomain')</li><li>mbox.param('mboxTime')</li><li>mbox.param('screenHeight')</li><li>mbox.param('screenWidth')</li></ul>||
|Parameters passed with order mboxes:<ul><li>mbox.param('orderId')</li><li>mbox.param('orderTotal')</li><li>mbox.param('productPurchasedId')</li></ul>||
|mbox3rdPartyId|An mbox parameter to sync a customer ID to Target's mboxPCID. A customer ID is an ID that a company uses to track visitors, such as a CRM ID, membership ID, or something similar. This ID can then be used to add information via the Profile APIs and [Customer Attributes](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/customer-attributes.html){target=_blank}.|
|mboxPageValue|In each mbox call the page is assigned a value.|
|mboxDebug|Only used for debug info. Added to the page url where the at.js looks for it.|
|mboxOverride.browserIp|Sets a different geo than the actual location to test how something would look in another location. See the note below.|

>[!NOTE]
>
>Using `mboxOverride` parameters should be done only while testing the activity and not in production. The use of any `mboxOverride` parameters can cause reporting discrepancies when using [Analytics for Target](/help/main/c-integrating-target-with-mac/a4t/a4t.md) (A4T). Use [Activity QA mode](/help/main/c-activities/c-activity-qa/activity-qa.md) while testing to ensure that the activity works as expected before pushing the activity into the live environment.

## Customer attributes {#customer-attributes}

Customer attributes can be referenced in profile scripts, formatted as `crs.get('<Datasource Name>.<Attribute name>')`.

These attributes are also available as tokens in profile scripts and directly in offers without first requiring a profile script. The token should be in the form: `${crs.datasourceName.attributeName}`. Note that spaces in the `datasourceName` should be stripped from any API call.

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-variables-profiles-parameters-methods.md}}
