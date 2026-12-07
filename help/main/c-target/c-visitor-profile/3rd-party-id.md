---
keywords: mbox;mbox3rdPartyId;profile syncing;profile synch;PCID
description: Learn how to use the mbox3rdPartyId, which is your organization's visitor ID, such as membership ID or your organization's loyalty program.
title: How Do I Use Real-Time Profile Syncing for mbox3rdPartyId?
feature: Audiences
role: Developer
level: Intermediate, Experienced
exl-id: ed409225-fa35-49da-87d1-1770221f2ae0
TQID: https://experienceleague.adobe.com/72tenrUdLD52p36hO1O70-zhr1Cg0jTVLfKXUR7iNhU
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
---
# Real-time profile syncing for mbox3rdPartyId {#real-time-profile-syncing}

>[!BEGINSHADEBOX]

**On this page:** Learn how [!DNL Adobe Target] merges the profile of a visitor who logs in with the `mbox3rdPartyId`, and how to send customer IDs to [!DNL Target].

>[!ENDSHADEBOX]

The `mbox3rdPartyId` in [!DNL Adobe Target] is the visitor ID of a company, such as the membership ID for the loyalty program of the company.

When a visitor logs in to a company's site, the company typically creates an ID that is tied to the account, loyalty card, membership number or other applicable identifiers of the visitor.

When a visitor accesses a page on which [!DNL Target] is enabled, that visitor is assigned a [!DNL Target] PCID. If the visitor then logs in, and the implementation passes the `mbox3rdPartyId` to [!DNL Target], [!DNL Target] connects the `mbox3rdPartyId` of that visitor with the [!DNL Target] PCID.

## How profiles are merged {#how-merged}

The following rules apply when the PCID and the `mbox3rdPartyId` of a visitor are connected:

* Updates are synced with the profile store every 5-10 minutes.
* When the session of the visitor ends, the merged data replaces the previous data associated with the `mbox3rdPartyId`, creating a complete record of the actions of that visitor.
* If the same attribute exists in both IDs, the attribute stored in the `mbox3rdPartyId` overwrites the attribute from the PCID. For example, the PCID has category=hats and the `mbox3rdPartyId` has category=skis, or the visitor saw experience A before logging in, but experience B is stored in the `mbox3rdPartyId`.
* If the visitor was in one activity or experience before logging in, but a different activity and experience are stored in the `mbox3rdPartyId`, after logging in, that visitor is placed into the `mbox3rdPartyId` activity and experience.

|  PCID (Not Logged In)  | mbox3rdPartyId (Logged In)  | Merged and Saved to mbox3rdPartyId  |
|---|---|---|
|  category=hats  | category=skis  | category=skis  |
|   | store=94103  | store=94103  |
|  Activity 1, Experience A  | Activity 1, Experience B  | Activity 1, Experience B  |
|  Activity 1  |  | Activity 1  |

When the visitor logs out, the merged profile is maintained.

## Limitations with other identifiers {#limitations}

To distinguish between authenticated (logged-in) users and non-authenticated users, use the [!DNL Adobe Experience Cloud Identity Service] (ECID) instead of mbox3rdPartyID. After a user is associated with mbox3rdPartyID, it remains associated with the user even after signing out.

[!DNL Adobe Analytics] goals are not tracked in cases where the [!DNL Adobe Experience Cloud] ID (ECID) changes (for example, the visitor changes devices), even though the [!DNL Target] profile might be merged based on the mbox3rdPartyId and still has activity information. For visitors identified with the same ECID (those who access the page with the same device), [!DNL Analytics for Target] (A4T) should work as expected.

## Considerations {#considerations}

### Pages with several mboxes {#several-mboxes}

If a page contains several mboxes and only some use `3rdPartyID`, [!DNL Target] does not have a separate visitor profile/context for each visitor request. The `3rdPartyID` context takes priority over the PCID context. It is enough for one mbox to pass `3rdPartyId` for its context to take priority over PCID.

For example, a visitor accesses a page before logging in and sees an experience. The global mbox does not use `3rdPartyID`. After logging in, the visitor sees one of three experiences with child mboxes, some of which use `3rdPartyID`. The visitor visits various pages on the site and then uses the Back button to return to the main page accessed before logging in and sees a different experience. In this scenario, the global mbox did not pass `3rdPartyID`, but one or more of the child mboxes did. `3rdPartyID` took priority over PCID.

### Send customer IDs to [!DNL Target] {#send-customer-ids}

The customer IDs of visitors can be sent to [!DNL Target] using two approaches:

| | `mbox3rdPartyId`/`thirdPartyId` | `setCustomerId`/`customerIds` |
| --- | --- | --- |
| **Parameter names** | `mbox3rdPartyId` is the parameter name when using `targetPageParams` or `targetPageParamsAll`. `thirdPartyId` is the parameter name set in the Delivery API payload directly. | `setCustomerId` is a function that can be used on client-side (browser) implementations when VisitorAPI.js is available on the page. `customerIds` is the parameter name used when it is set in the Delivery API payload directly, usually on server-side or IOT (Internet of Things) implementations. |
| **Number of IDs** | Only one value can be sent in this parameter. | Multiple IDs can be sent as a list. [!DNL Target] supports only a single customer ID per TnT Id, so it uses the first ID in the list with a known alias (alias configured in the Customer Attributes UI). |
| **When to use** | If [!DNL Target] is the only [!DNL Adobe Experience Cloud] solution and Customer Attributes is not used. | For all other cases, use `setCustomerId`/`customerIds` to send customer IDs. |

>[!IMPORTANT]
>
>Using both approaches interchangeably for a single visitor can result in incorrect profile merges of the unauthenticated and authenticated [!DNL Target] profiles.
>
>Adobe does not recommend using both `mbox3rdPartyId`/`thirdPartyId` and `setCustomerID`/`customerIds` together.
>
>If both approaches must be used interchangeably, ensure that the first ID in the list used by `setCustomerID`/`customerIds` is what is used by `thirdPartyId`/`mbox3rdPartyId` and vice versa.

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-3rd-party-id.md}}
