---
keywords: IP address;IP addresses;whitelist;allowlist;firewall;recs;feed;servers;adobe marketing cloud;recommendations
description: View a list of IP addresses used in [!DNL Target] Recommendations feed-processing servers to help you configure your firewall to allow IP addresses originating from Adobe servers.
title: What IP Addresses Do Recommendations Feed-Processing Servers Use?
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="See what's included in Target Premium."
feature: Recommendations
role: Admin
level: Intermediate
exl-id: a666cfc4-ed74-44e8-9ff5-212e4fd65c03
TQID: 'https://experienceleague.adobe.com/-EhfjK6jTuHX33utQig-XYhf-nzkWlxb58VRmK9fLWo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
---
# IP addresses used by [!DNL Recommendations] feed-processing servers {#recs-ip-addresses}

>[!BEGINSHADEBOX]

**On this page:** Find the IP addresses that the [!DNL Adobe Target] [!DNL Recommendations] feed-processing servers use, to configure a firewall that allows the IP addresses originating from [!DNL Adobe] servers.

>[!ENDSHADEBOX]

>[!IMPORTANT]
>
>The [!DNL Target] team is currently updating the NAT gateway addresses for downloading [!DNL Recommendations] feeds. When IP allowlisting is implemented, allowlist the following new AWS hosts. The existing hosts are scheduled to be decommissioned on June 30, 2024. To ensure a smooth transition, allowlist all nine addresses. There is no urgency to remove the existing addresses.

[!DNL Target] **[!UICONTROL Recommendations]** activities use the following AWS hosts when accessing the FTP servers of customers.

**New hosts**:

| Location | Host |
| --- | --- |
| Oregon | `52.40.124.129` |
| Oregon | `54.148.219.69` |
| Oregon | `54.189.208.212` |
| Oregon | `44.230.236.35` |
| Oregon | `54.190.78.243` |
| Oregon | `52.41.73.133` |

**Existing hosts**:

| Location | Host |
| --- | --- |
| Oregon | `44.241.237.28` |
| Oregon | `44.232.167.82` |
| Oregon | `52.41.252.205` |

The [!DNL Target] **[!UICONTROL Recommendations]** APIs also use the same AWS hosts. 
