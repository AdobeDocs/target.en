---
keywords: host;hosts;host group;troubleshooting;best practices;ubox;redirects;redirect;whitelist;allowlist;blacklist;blocklist
description: Learn how to organize the websites and pre-production environments for easy management and separated reporting in Adobe [!DNL Target].
title: Hosts
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: 31c661c0-686d-440e-ad58-864fb853b1c4
TQID: 'https://experienceleague.adobe.com/xgqNVseu3l-0JjsJuUp74zkyYDAs3klz1YllL64vHWo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Hosts {#hosts}

>[!BEGINSHADEBOX]

**On this page:** Learn how [!DNL Target] recognizes hosts, how to manage them with sorting, searching, allowlists, and deletion, and how to troubleshoot common host problems.

>[!ENDSHADEBOX]

Organize the sites and pre-production environments for easy management and separated reporting in [!DNL Adobe Target]. The primary goal of host management is to ensure that no inactive content accidentally appears on websites. Host management also separates report data by [environment](/help/main/administrating-target/environments.md).

A host is any domain from which a [!DNL Target] request is made. On a website, it is usually the `location.hostname` property of the URL making the [!DNL Target] request.

By default, [!DNL Target] does not limit the hosts that can make [!DNL Target] requests and receive [!DNL Target] responses. When new hosts make requests, they automatically work. This process also enables testing on different domains that are unknown or cannot be anticipated. To override this default behavior, set up an allowlist or denylist to limit which hosts work with [!DNL Target].

{{permissions-update}}

To manage hosts, click **[!UICONTROL Administration]** > **[!UICONTROL Hosts]**.

## Recognize hosts {#recognizing-hosts}

>[!NOTE]
>
>The **[!UICONTROL Production]** environment cannot be deleted, even if it is renamed. It is assumed that this environment is where the final, active activities and tests are served. The default environment does not allow inactive campaigns to be viewed.

To recognize a host and add it to the **[!UICONTROL Hosts]** list, the following conditions must be met:

* At least one [!DNL Target] request must exist on the host.
* A page on the host must have an accurate at.js reference and a [!DNL Target] request or an auto-generated global [!DNL Target] request.
* The page with the [!DNL Target] request must be viewed in a browser.

After the page is viewed, the host is listed in the **[!UICONTROL Hosts]** list. This allows the host to be managed in an environment, and activities and tests to be previewed and launched. This includes any personal development servers.

To make sure that a host is recognized after it is added to the **[!UICONTROL Hosts]** list:

1. Click **[!UICONTROL Administration]** > **[!UICONTROL Hosts]**.

    ![Host menu](assets/hosts.png)

1. If the host is not listed, refresh the browser.

   By default, a newly recognized host is placed in the **[!UICONTROL Production]** environment. The **[!UICONTROL Production]** environment is the safest environment because it does not allow inactive activities to be viewed from these hosts.

1. If needed, click the **[!UICONTROL Move]** icon ( ![move icon](/help/main/assets/icons/MoveTo.svg) ) to move the host into the **[!UICONTROL Development]**, **[!UICONTROL Staging]**, or other environment.

1. To sort the **[!UICONTROL Hosts]** list, click any column header (**[!UICONTROL Name]**, **[!UICONTROL Environment]**, or **[!UICONTROL Last Requested]**) to sort the list in ascending or descending order.

1. To search the **[!UICONTROL Hosts]** list, type a search term in the **[!UICONTROL Search Hosts]** box.

1. From the **[!UICONTROL Hosts]** list, click the **[!UICONTROL Delete]** icon ( ![Delete icon](/help/main/assets/icons/DeleteOutline.svg) ).

1. Click **[!UICONTROL Delete]** to confirm the deletion.

    >[!NOTE]
    >
    >The host is listed again if anyone browses to a page that contains a [!DNL Target] request on the host.

## Create an allowlist {#allowlist}

An allowlist specifies the hosts (domains) that are authorized to send [!DNL Target] requests to [!DNL Target]. All other hosts generating requests get a commented-out authorization error response.

By default, any host that contains a [!DNL Target] request registers with [!DNL Target] in the **[!UICONTROL Production]** environment and has access to all active and approved activities. When this approach is not desired, use the allowlist to record the specific hosts that are eligible to make [!DNL Target] requests and receive [!DNL Target] content. All hosts continue to display in the **[!UICONTROL Hosts]** list, and environments can still group these hosts and assign different levels to each, such as whether the host can see active and inactive activities.

>[!IMPORTANT]
>
>**Security best practices:** When the ubox functionality of [!DNL Target] is used, this allowlist also controls the list of domains to which the [redirectors](https://experienceleague.adobe.com/docs/target-dev/developer/implement-email/working-with-redirectors.html){target=_blank} can navigate. Add any domains to which redirects are wanted when ubox is part of the implementation. If the allowlist is left unspecified, [!DNL Adobe] is not able to verify the redirect URLs and protect against potential malicious redirects.
>
>The allowlist takes precedence over environments. Clear out all hosts before using the allowlist feature, so that only the hosts allowed by the allowlist appear in the hosts list. The hosts can then be moved into the desired environment.

To create an allowlist:

1. From the **[!UICONTROL Hosts]** list, click **[!UICONTROL Authorize Hosts]**.

    ![Host menu](assets/host_create.png)

1. Enable the **[!UICONTROL Enable Authorized Hosts for content delivery]** toggle.

1. Add the desired hosts in the **[!UICONTROL Host contains]** box.

   Multiple hosts can be listed, each on its own line.

    ![Host menu](assets/host_create_2.png)

1. To create a denylist of hosts (domains) that cannot send [!DNL Target] requests to [!DNL Target], add the desired hosts in the **[!UICONTROL Host does not contain]** box.

   Multiple hosts can be listed, each on its own line.

1. Click **[!UICONTROL Save]**.

If a [!DNL Target] request is made on an unauthorized host, the call responds with `/* no display - unauthorized mbox host */`.

When `mboxHost` is passed in an API call, the conversion is recorded for the environment that is passed in. If no environment is passed, the host in the call defaults to **[!UICONTROL Production]**.

>[!NOTE]
>
>The **[!UICONTROL Authorized Hosts]** list is used for both [!DNL Target] hosts and default redirect hosts. Add all existing domains approved to use the [!DNL Adobe Target] JavaScript SDK (at.js) *and* all domains used in ubox default redirect URLs. Add any new similar domains to the allowlist in the future.


## Troubleshoot hosts {#troubleshooting-hosts}

Try the following troubleshooting tips when problems occur with hosts:

* **The host does not appear in the list for the account.**

    * Refresh the **[!UICONTROL Hosts]** page in the browser.
    * Confirm that the [!DNL Target] request is correct, including the at.js reference.
    * Try browsing to one of the [!DNL Target] requests on the host. It is possible that no [!DNL Target] request on the host was ever rendered in a browser.

* **Random or unknown domains appear in the Hosts list.**

  A domain appears in the list when a request to [!DNL Target] is made from the domain, that is, when the domain calls at.js. For example, when somebody copies a web page to another server, that domain appears in the list. Domains from spider engines, language translator sites, or local disk drives might also appear. When the listed domain is not one that the team uses, click **[!UICONTROL Delete]** to remove it.

* **A [!DNL Target] request returns `/* no display - unauthorized mbox host */`.**

  This response means that the request was made on a host that is not authorized. See [Create an allowlist](#allowlist).

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-hosts.md}}
