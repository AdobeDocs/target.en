---
keywords: spa vec;triggerView;views;at.js 2.x;react;single page apps
description: Learn how to install at.js 2.x and call triggerView() on the Views of a single page application so that marketers can use them in the Adobe [!DNL Target] VEC.
title: Implement Views for the SPA VEC
feature: Visual Experience Composer (VEC)
role: Developer
level: Experienced
exl-id: 2eadb51c-4532-44af-8489-af74e9c8d130
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
  - id: f7501c88-b36a-590b-9cc4-dea607bda94b
    internal-label: Visual Experience Composer (VEC)
subfeature_v2:
  - id: df62f171-ac37-440f-8f0f-f41a72ebdd34
    internal-label: Analytics integration
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c18d9e03-ac7d-4811-9c92-3e92ddc70ade
    internal-label: Mobile experience
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Implement Views for the SPA VEC {#implement-views}

>[!BEGINSHADEBOX]

**On this page:** Learn how to install at.js 2.x and call `triggerView()` on the Views of a single page application, so that marketers can use them in the [!DNL Adobe Target] **[!UICONTROL Visual Experience Composer]** (VEC).

>[!ENDSHADEBOX]

The VEC detects only the Views that are defined in the code of the SPA. This one-time developer setup makes the Views available to marketers, who then use them to run A/B and XT tests in the VEC.

## Install at.js 2.x

at.js 2.x was developed with SPAs in mind. Earlier versions of at.js do not support Views and the VEC for SPAs.

Download at.js 2.x from the [!DNL Target] interface, in **[!UICONTROL Administration]** > **[!UICONTROL Implementation]**.

![Implementation details dialog box](/help/main/c-experiences/assets/imp-200.png)

at.js 2.x can also be deployed through tags in [Adobe Experience Platform](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/deploy-at-js/implement-target-using-adobe-launch.html){target=_blank}. However, the [!DNL Adobe Target] extension for tags is not currently up to date or supported.

## Call triggerView() on each View {#trigger-view}

After the Views of the SPA that run an A/B or XT test are defined, call the [triggerView()](https://experienceleague.adobe.com/docs/target-dev/developer/client-side/at-js-implementation/functions-overview/adobe-target-triggerview-atjs-2.html){target=_blank} function of at.js 2.x for each View, with the View name passed in as a parameter. This call allows marketers to design and run tests for those Views in the VEC.

When `triggerView()` is not called for a View, the VEC does not detect that View, so marketers cannot use it in an A/B or XT test.

**`adobe.target.triggerView(viewName, options)`**

The function takes two parameters:

* `viewName` (String, required): any string that represents the View. This name displays in the **[!UICONTROL Modifications]** panel of the VEC, where marketers create actions and run their A/B and XT activities. The name must meet the following rules:

    * It has no trailing spaces and is not empty.
    * It is unique for all pages.
    * It does not start or end with `/` (see the warning below).
    * The same View is not triggered consecutively multiple times with the `{page: true}` option.

* `options` (Object, optional): contains the following option:

    * `page` (Boolean, optional): controls whether the call counts as an impression. The following table lists the values.

>[!WARNING]
>
>The View name is generally extracted from the URL path, and "home" and "`/home`" are different View names.

| `page` value | Effect |
|---|---|
| **TRUE** (default) | Notifications are sent to the Edge servers to increment the impression count. |
| **FALSE** | Notifications are not sent to increment the impression count. Use this value to re-render only a component of a page with an offer. |

The following examples call `triggerView()` in React for the hypothetical e-commerce SPA.

+++ Home site

To run A/B tests on the whole home site, the View can be named "home", which is extracted from the URL.

![Home site in React](/help/main/c-experiences/assets/react1.png)

```javascript
function targetView() {
  var viewName = window.location.hash; // or use window.location.pathName if router works on path and not hash

  viewName = viewName || 'home'; // view name cannot be empty

  // Sanitize viewName to get rid of any trailing symbols derived from URL
  if (viewName.startsWith('#') || viewName.startsWith('/')) {
    viewName = viewName.substr(1);
  }

  // Validate if the Target Libraries are available on your website
  if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
    adobe.target.triggerView(viewName);
  }
}

// react router v4
const history = syncHistoryWithStore(createBrowserHistory(), store);
history.listen(targetView);

// react router v3
<Router history={hashHistory} onUpdate={targetView} >
```

+++

+++ Product site

To personalize the second row of the product site, for example by changing the price label color to red after a visitor clicks **[!UICONTROL Load more]**, the View is triggered when that button is clicked.

![Products site in React](/help/main/c-experiences/assets/react4.png)

```javascript
function targetView(viewName) {
  // Validate if the Target Libraries are available on your website
  if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
    adobe.target.triggerView(viewName);
  }
}

class Products extends Component {
  render() {
    return (
      <button type="button" onClick={this.handleLoadMoreClicked}>Load more</button>
    );
  }

  handleLoadMoreClicked() {
    var page = this.state.page + 1; // assuming page number is derived from component's state
    this.setState({page: page});
    targetView('PRODUCTS-PAGE-' + page);
  }
}
```

+++

+++ Checkout

To personalize content depending on the selected delivery preference, a View is created for each preference: "Normal Delivery" when **[!UICONTROL Normal Delivery]** is selected, and "Express Delivery" when **[!UICONTROL Express Delivery]** is selected.

![Checkout in React](/help/main/c-experiences/assets/react6.png)

```javascript
function targetView(viewName) {
  // Validate if the Target Libraries are available on your website
  if (typeof adobe != 'undefined' && adobe.target && typeof adobe.target.triggerView === 'function') {
    adobe.target.triggerView(viewName);
  }
}

class Checkout extends Component {
  render() {
    return (
      <div onChange={this.onDeliveryPreferenceChanged}>
        <label>
          <input type="radio" id="normal" name="deliveryPreference" value={"Normal Delivery"} defaultChecked={true}/>
          <span> Normal Delivery (7-10 business days)</span>
        </label>

        <label>
          <input type="radio" id="express" name="deliveryPreference" value={"Express Delivery"}/>
          <span> Express Delivery* (2-3 business days)</span>
        </label>
      </div>
    );
  }
  onDeliveryPreferenceChanged(evt) {
    var selectedPreferenceValue = evt.target.value;
    targetView(selectedPreferenceValue);
  }
}
```

+++

After the Views are implemented, marketers can create activities for them. For more information, see [Create activities in the VEC](/help/main/c-experiences/spa-visual-experience-composer.md#create-spa-activities).

{{$include /help/_includes/do-not-localize/c-experiences/ai-augmented-spa-implement-views.md}}
