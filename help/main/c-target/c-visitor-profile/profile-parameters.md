---
keywords: Profile script;profile script attributes;profile script best practices;debug;debugging;scripts;profile scripts;attributes;attribute;parameter
description: Learn about visitor-specific attributes that are stored in the visitor's profile to provide information about that can be used in your Adobe [!DNL Target] activities.
title: What Are Profile Attributes?
feature: Audiences
role: User, Developer
level: Intermediate, Experienced
exl-id: 6c689629-bbd3-461e-9a68-5b16d4eb4250
TQID: https://experienceleague.adobe.com/jW4BCxf12N2GRN4ZsxNR1xBd0upkEc-FjuTEQ4KvKis
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Profile attributes {#profile-attributes}

>[!BEGINSHADEBOX]

**On this page:** Learn about the visitor-specific profile attributes in [!DNL Adobe Target], how to create and debug profile scripts, and the best practices and JavaScript reference for scripts.

>[!ENDSHADEBOX]

Profile attributes in [!DNL Adobe Target] are parameters that are specific to a visitor. These attributes are stored in the visitor's profile to provide information about the visitor that can be used in activities.

A user profile contains demographic and behavioral information of a web page visitor. This information can include age, gender, products purchased, last time of visit, and so on. [!DNL Target] uses this information to personalize the content served to that visitor. As a visitor browses the website, or when the visitor returns for another session, the saved profile attributes can be used to target content or log information for segment filtering.

## Profile attribute types {#attribute-types}

The following types of profile attributes are available:

| Parameter Type | Description |
|--- |--- |
|mbox|Passed in directly through page code when creating the mbox. See [Pass Parameters to a Global Mbox](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/global-mbox/pass-parameters-to-global-mbox.html){target=_blank}.<P>**Note**: [!DNL Target] has a limit of 50 unique profile attributes per mbox call. If more than 50 profile attributes must be passed to [!DNL Target], pass them using the **[!UICONTROL Profile Update API]** method. For more information, see [Update profiles](https://experienceleague.adobe.com/docs/target-dev/developer/api/profile-apis/profile-api-overview.html){target=_blank}.|
|Profile|Defined directly with a JavaScript code snippet. These snippets can store running totals, such as total money spent by consumer, and are executed on each mbox request. See [Profile scripts](#profile-scripts).|

## Profile scripts {#profile-scripts}

Define a profile script attribute with its associated JavaScript code snippet. Profile scripts capture visitor attributes across multiple visits. They are code snippets defined within [!DNL Target] using a form of server-side JavaScript. For example, a profile script can capture how frequently a visitor visits the site, and when that visitor last visited.

Profile scripts are not the same as profile parameters. Profile parameters capture information about visitors using the mbox code implementation of [!DNL Target].

### Create a profile script {#create}

Create a profile script to capture a visitor attribute with a JavaScript code snippet. Profile scripts are available under the **[!UICONTROL Audiences]** tab in the [!DNL Target] interface.

1. Click **[!UICONTROL Audiences]** > **[!UICONTROL Profile Scripts]**.

   ![Profile Scripts tab](/help/main/c-target/c-visitor-profile/assets/create-script.png)

1. Choose one of the following options:

   * **Create a new profile script:** Click **[!UICONTROL Create Script]**, then write the script.
  
      ![Create Profile Script dialog box](/help/main/c-target/c-visitor-profile/assets/profile-script.png)

   * **Copy an existing profile script:** From the **[!UICONTROL Profile Scripts]** list, click the advanced menu for the desired script, then click **[!UICONTROL Duplicate]**. The copy can then be edited to create a similar profile script.

      ![Create Profile Script dialog box](/help/main/c-target/c-visitor-profile/assets/profile-script-2.png)

### How profile scripts run {#how-scripts-run}

Profile scripts run profile attribute "catchers" on each location request. When a location request is received, [!DNL Target] determines which activity should run and displays content that is appropriate to that activity and that experience. [!DNL Target] also tracks the success of the activity and runs any relevant profile scripts. This process makes it possible to track information about the visit, such as the location of the visitor, time of day, number of times that visitor has been to the site, whether the visitor has purchased before, and so on. This information is then added to the visitor's profile to better track the activity of that visitor on the site.

Profile script attributes have the `user.` tag inserted before the attribute name. For example:

```
if (mbox.name == 'Track_Interest') { 
    if (profile.get('model') == "A5" &&; profile.get('subcat') == "KS6") { 
        return (user.get('A5KS6') || 0) + 1; 
    } 
}
```

Keep the following information in mind:

* Refer to profile script attributes (including itself) in the code with `user.get('parameterName')`.
* Save variables that can be accessed the next time the script is run (on the next mbox request) with `user.setLocal('variable_name', 'value')`. Reference the variable with `user.getLocal('variable_name')`. This process is useful for situations that need the date and time of the last request.

  These values persist just like a profile script, but they can be accessed only within the script in which they were set.

* Parameters and values are case-sensitive. Match the case of the parameters and values received during the activity or test.
* See the [JavaScript reference for script profile parameters](#javascript-reference) for more JavaScript syntax.
* The parameter remains in the profile after disabling the script. Users whose profiles already contain a parameter that is used in the audience of an activity qualify in that activity.
* Profile scripts cannot be deleted while they are being used in an activity.
* Creating dependent profile scripts that use the result of one profile script in another profile script is not recommended. The order of profile script execution is not guaranteed.

### Profile script information cards {#info-cards}

Profile script information pop-up cards, similar to offer information cards, show the activities that reference the selected profile script, along with other metadata. To open a card, click the **[!UICONTROL Info]** icon for the desired profile script in the list (**[!UICONTROL Audiences]** > **[!UICONTROL Profile Scripts]**).

The **[!UICONTROL Script Info]** tab contains the name, the description and the script code of the profile script.

![Profile Script info card](assets/profile_script_info_card.png)

The **[!UICONTROL Script Usage]** tab shows the audiences and activities that reference the selected profile script. Click **[!UICONTROL View full details]** to open it.

![Profile Script info card > Script Usage tab](assets/profile_script_info_card_usage_tab.png)

>[!NOTE]
>
>The **[!UICONTROL Script Usage]** tab does not display activities that reference the selected profile script in the following situations:
>
> * The activity is in the **[!UICONTROL Draft]** state.
> * The content or offer used in the activity uses script variables (either an inline offer within the activity or an offer within the Offer library).

### Profile scripts disabled by Target {#disabled}

[!DNL Target] automatically disables profile scripts in certain situations, such as if they take too long to execute or have too many instructions.

When a profile script is disabled, a yellow alert icon ![profile_script_invalid image](assets/profile_script_invalid.png) displays next to the profile script in the Target UI, as illustrated below:

On hover, details on the error display, as illustrated below:

![profile_script_hover image](assets/profile_script_hover.png)

Typical reasons for the system to disable profile scripts include the following:

* An undefined variable is referenced.
* An invalid value is referenced. This error is often caused by referencing URL values and other user-inputted data without proper validation.
* Too many JavaScript instructions are used. [!DNL Target] has a limit of 2,000 JavaScript instructions per script, but this limit cannot be calculated by manually reading the JavaScript. For example, Rhino treats all function calls and "new" calls as 100 instructions. Any call to any function consumes 100 instructions. Also, the size of any entry data, such as URL values, can impact the instructions count.
* The items highlighted in the [best practices](#best) section are not followed.

## Best practices {#best}

The following guidelines help write simplified profile scripts that fail gracefully, so that the scripts are processed without forcing a system-script-halt. These guidelines result from best practices that have been proven to run efficiently, and are to be applied alongside the principles and recommendations of the Rhino development community.

### Write simple scripts {#write-simple}

* Set the current script value to a local variable in the user script, and set a failover to a blank string.
* Validate the local variable by ensuring it is not a blank string.
* Use string-based manipulation functions instead of regular expressions.
* Use limited for loops instead of open-ended for or while loops.
* Keep profile scripts small and as simple as possible.
* Avoid regular expressions or use only simple regular expressions. Even simple expressions can take many instructions to evaluate.
* In a regex, having dot-star in the beginning (for example: `/.*match/`, `/a|.*b/`) is almost never needed. The regex search starts from all positions in a string (unless bound with `^`), so dot-star is already assumed. The script execution can be interrupted if such a regex is matched to a long enough input data (which can be as low as several hundred characters).
* Avoid recursion.
* If profile scripts become too complex, consider using [response tokens](/help/main/administrating-target/response-tokens.md) instead.

### Stay within the limits {#limits}

Profile scripts can execute a limited number of instructions. Counting the number of instructions is not obvious, but scripts exceeding 2,000 instructions are automatically disabled.

| Limit | Value |
| --- | --- |
| Characters in a script | Do not exceed 1,300 |
| Loop iterations in a script | Do not exceed 50 |
| JavaScript instructions per script | Do not exceed 2,000. See [Profile scripts disabled by Target](#disabled) for how instructions are counted. |
| JavaScript instructions in total | [!DNL Adobe] recommends fewer than 5,000 |
| Active profile scripts | Should not exceed 300 |

Be mindful of not only the performance of a script, but the combined performance of all scripts. Each script is executed with every single mbox call, so run only as many scripts as needed.

### Test and handle failures {#test-failures}

* Performance-test profile scripts before adding them to [!DNL Target]. All profile scripts execute on every mbox request. If profile scripts do not execute correctly, mbox requests take longer to execute, which can impact traffic and conversion.
* If all fails, wrap the script in a try/catch.

For more information, see the JS Rhino engine documentation.

## Debug profile scripts {#debug}

>[!NOTE]
>
>Using [!DNL console.log] within a profile script does not output the profile value, because profile scripts execute server-side.

The following methods can be used to debug profile scripts:

* **Add profile scripts as response tokens:** In [!DNL Target], click **[!UICONTROL Administration]**, click **[!UICONTROL Response Tokens]**, then enable the profile script to debug.

  Whenever a page of the site with [!DNL Target] on it is loaded, part of the response from [!DNL Target] contains the value for the given profile script, as shown below:

  ![debug_profile_script_1 image](assets/debug_profile_script_1.png)

* **Use the mboxTrace debugging tool:** This method requires an authorization token that can be generated by clicking **[!UICONTROL Target]** > **[!UICONTROL Administration]** > **[!UICONTROL Implementation]** > **[!UICONTROL Generate Authorization Token]** in the **[!UICONTROL Debugger tools]** section.

  Then add these two parameters to the page URL after the "?": `mboxTrace=window&authorization=YOURTOKEN`.

  Adding these parameters is a little more informative than the response token, because it shows a before-executed snapshot and an after-snapshot of the profile. It also shows all available profiles.

  ![debug_profile_script_2 image](assets/debug_profile_script_2.png)

## Capture data from a data layer {#data-layer}

Profile scripts are unable to read a page directly, including a page that resides in a data layer, because they are executed server side. The data must be passed in through an mbox request or through other [methods of getting data into Target](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html){target=_blank}. After the data is in [!DNL Target], profile scripts can read the data as an mbox parameter or profile parameter.

## JavaScript reference for script profile parameters {#javascript-reference}

Basic JavaScript knowledge is required to use script profile parameters effectively. This section serves as a quick reference for this functionality.

Script Profile Parameters are found under the mboxes/profiles tab. JavaScript programs can be written that return any JavaScript type (string, integer, array, and so on).

### Script profile parameter examples {#examples}

**Name:** *user.recency*

```
var dayInMillis = 3600 * 24 * 1000;
if (mbox.name == 'orderThankyouPage') {
    user.setLocal('lastPurchaseTime', new Date().getTime());
}
var lastPurchaseTime = user.getLocal('lastPurchaseTime');
if (lastPurchaseTime) {
    return ((new Date()).getTime() - lastPurchaseTime) / dayInMillis;
}
```

Creates a variable for day as measured in milliseconds. If the mbox name is `orderThankyouPage`, set a local (invisible) user profile attribute named `lastPurchaseTime` to show the value of the current date and time. The value of last purchase time is read, and if defined, [!DNL Target] returns the time that has passed since the last purchase time, divided by the number of milliseconds in a day (which results in the number of days since the last purchase).

**Name:** *user.frequency*

```
var frequency = user.get('frequency') || 0;
if (mbox.name == 'orderThankyouPage') {
    return frequency + 1;
}
```

Creates a variable called `frequency`, initializing it to either the previous value or 0, if there was no previous value. If the mbox name is `orderThankyouPage`, the incremented value is returned.

**Name:** *user.monetaryValue*

```
var monetaryValue = user.get('monetaryValue') || 0;
if (mbox.name == 'orderThankyouPage') {
    return monetaryValue + parseInt(mbox.param('orderTotal'));
}
```

Creates a variable called `monetaryValue`, looking up the current value for a given visitor (or set to 0 if there was no previous value). If the mbox name is `orderThankyouPage`, new monetary value is returned by adding the previous one and the value of the `orderTotal` parameter passed to the mbox.

**Name:** adobeQA

```
if (page.param("adobeQA"))
     return page.param("adobeQA");
else if (page.param("adobeqa"))
     return page.param("adobeqa");
else if (mbox.param("adobeQA"))
     return mbox.param("adobeQA");
```

Creates a variable called `adobeQA` to track a user for [Activity QA](/help/main/c-activities/c-activity-qa/activity-qa.md).

### Objects and methods {#objects}

The following objects and methods can be referenced by script profile parameters:

|Object or Method|Details|
| --- | --- |
|`page.url`|The current URL.|
|`page.protocol`|The protocol used for the page (http or https).|
|`page.domain`|The current URL domain (everything before the first slash). For example, `www.acme.com` in `http://www.acme.com/categories/men_jeans?color=blue&size=small`.|
|`page.query`|The query string for the current page. Everything after the '?'. For example, `blue&size=small` in `http://www.acme.com/categories/mens_jeans?color=blue&size=small`.|
|`page.param('<par_name>')`|The value of the parameter indicated by `<par_name>`. For example, for the URL `http://www.google.com/search?hl=en& q=what+is+asdf&btnG=Google+Search`, `page.param('hl')` returns "en".|
|`page.referrer`|The same set of operations as above apply for referrer and landing (for example, referrer.url is the URL address of the referrer).|
|`landing.url`, `landing.protocol`, `landing.query`, and `landing.param`|Similar to that of page, but for the landing page.<P>For the landing page URL to work as expected, set the `context` > `browser` > `host`.|
|`mbox.name`|The active mbox's name.|
|`mbox.param('<par_name>')`|An mbox parameter by the given name in the active mbox.|
|`profile.get('<par_name>')`|The client-created user profile parameter by the name `<par_name>`. For example, if the user sets a profile parameter named "gender", the value can be extracted using "profile.gender". Returns the value of the "`profile.<par_name>`" set for the current visitor; returns null if no value has been set. Note that `profile.get(<par_name>)` is qualified as a function call.|
|`user.get('<par_name>')`|Returns the value of the "`user.<par_name>`" set for the current visitor; returns null if no value has been set.|
|`user.categoryAffinity`|Returns the name of the best category.|
|`user.categoryAffinities`|Returns an array with the best categories.|
|`user.isFirstSession`|Returns true if it is the visitor's first session.|
|`user.browser`|Returns the user-agent in the HTTP header. For example, an expression target can target Safari users only: `if (user.browser != null && user.browser.indexOf('Safari') != -1) { return true; }`|

### Common operators {#operators}

All standard JavaScript operators are present and usable. JavaScript operators can be used on strings and numbers (and other data types). A quick briefing:

|Operator|Description|
| --- | --- |
|`==`|Indicates equality. Holds true when operands on either side are equal.|
|`!=`|Indicates inequality. Holds true when operands on either side are not equal.|
|`<`|Indicates that the variable on the left is less than the variable on the right. Evaluates to false if the variables are equal.|
|`>`|Indicates that the variable on the left is greater than the variable on the right. Evaluates to false if the variables are equal.|
|`<=`|Same as `<` except if the variables are equal then it evaluates to true.|
|`>=`|Same as `>` except if the variables are equal then it evaluates to true.|
|`&&`|Logically "ANDs" the expressions to the left and right of it – is only true when both sides are true (false otherwise).|
|`\|\|`|Logically "ORs" the expressions to the left and right of it – is only true if one of the sides is true (false otherwise).|
|`//`|Checks if source contains all elements from target boolean contains (Array source, Array target).<br>`//` extracts substring from target (corresponding to regexp) and decodes it `Array/*String*/ decode(String encoding, String regexp, String target)`.<br>The feature also supports the use of constant string values, grouping (`condition1 \|\| condition2) && condition3`), and regular expressions (`/[^a-z]$/.test(landing.referring.url)`).|

## Training video {#training-video}

+++ Profile scripts

This video includes information about using and creating profile scripts:

* Explain what a profile script is
* Explain how a profile script is different from a profile parameter
* Create a simple profile script
* Use the Available Token menu to access available options
* Enable and disable profile scripts

>[!VIDEO](https://video.tv.adobe.com/v/17394)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-profile-parameters.md}}
