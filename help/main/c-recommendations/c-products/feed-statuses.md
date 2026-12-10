---
keywords: recommendations feed;feed status;upload error;test connection;troubleshooting
description: Learn how to read the status of a feed, understand upload errors, and fix common feed failures in [!DNL Adobe Target] [!DNL Recommendations].
title: Feed Statuses and Upload Errors in [!DNL Target Recommendations]
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=en#premium newtab=true" tooltip="See what's included in Target Premium."
feature: Recommendations
role: User, Developer
level: Intermediate, Experienced
hide: true
hidefromtoc: true
exl-id: 2068cbdb-da07-4013-94fe-e28d8c1b4d68
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
---
# Feed statuses and upload errors {#feed-statuses}

>[!BEGINSHADEBOX]

**On this page:** Learn how to read the status of a feed, understand upload errors, and fix common feed failures.

>[!ENDSHADEBOX]

Use the feed statuses and indicators in the **[!UICONTROL Feeds]** list to follow the progress of a feed. For information about creating a feed, see [Feeds](/help/main/c-recommendations/c-products/feeds.md).

## Feed statuses {#status}

The following are possible statuses for a feed:

| Status | Description |
|--- |--- |
|**[!UICONTROL Syncing]**|Feed setup details are being saved to [!DNL Target].|
|**[!UICONTROL Sync Failed]**|Feed setup details could not be saved to [!DNL Target]. Try again.|
|**[!UICONTROL No Feed Run]**|You have created a feed but it has not been scheduled (the frequency is set to Never).|
|Scheduled at *date and time*|The feed has not been run, but is scheduled to run at the specified date and time.|
|**[!UICONTROL Waiting for Download]**|[!DNL Target] is preparing to download the feed file.|
|**[!UICONTROL Downloading Feed File]**|[!DNL Target] is downloading the feed file.|
|**[!UICONTROL Importing Items]**|[!DNL Target] is importing items from the feed file.|
|Feed Imported Successfully at *time*|[!DNL Target] has imported the feed file into its content delivery system. Changes to item attributes have been made in the content delivery system and will soon be reflected in delivered recommendations. If you do not see the expected changes, try again and refresh the page containing recommendations.<br>Notes:<ul><li>If changes to an item's attributes result in an item being excluded from recommendations, the exclusion is immediately reflected. If an item is newly added, or changes to attributes result in an item being *no longer* excluded from recommendations, it is not reflected until the next algorithm update, which occurs within 24 hours.</li><li>When this status is displayed, updates might not yet be reflected in the **[!UICONTROL Catalog Search]** UI. A separate status is listed in **[!UICONTROL Catalog Search]** indicating the last time that the searchable catalog was updated.</li></ul>|
|**[!UICONTROL Partially imported]**|Not all rows of the feed file were uploaded. See [Find out why a feed failed](#upload-errors).|
|**[!UICONTROL Failed to Index]**|The index operation failed. Try again.|
|**[!UICONTROL Server Not Found]**|FTP, SFTP or URL locations are invalid or otherwise unreachable.|

## Find out why a feed failed {#upload-errors}

When a feed fails to upload or imports only some of its items, the **[!UICONTROL Status]** column of the **[!UICONTROL Feeds]** list displays **[!UICONTROL Upload failed]**, **[!UICONTROL File parsing failed]**, or **[!UICONTROL Partially imported]**. To find out what went wrong, use one of the following options.

**Option 1: Open the feed details**

1. In the **[!UICONTROL Feeds]** list, select the feed with the **[!UICONTROL Upload failed]**, **[!UICONTROL File parsing failed]**, or **[!UICONTROL Partially imported]** status.

   The details dialog displays the date and time of the last attempt, the source type, the location of the feed file, and the number of items imported compared to the number of items in the file.

1. For a partially imported feed, click **[!UICONTROL Review failed items]** to display the items that failed to import and the reason for each failure, with the row and the entity ID.

    ![Create Feed page](../assets/feeds_7.png)

1. Click **[!UICONTROL View upload history]** to display the previous uploads of the feed.

1. If your organization has access to Coworker, you can also click **[!UICONTROL Ask coworker for help]** to get help to fix the error.

    ![Create Feed page](../assets/feeds_8.png)

**Option 2: Open the upload history**

1. In the **[!UICONTROL Feeds]** list, click the **[!UICONTROL More Actions]** icon ( ![More Actions icon](/help/main/assets/icons/MoreSmallList.svg) ) of the feed, then select **[!UICONTROL View upload history]**.

    ![Create Feed page](../assets/feeds_5.png)

1. Select **[!UICONTROL View error]** on the run that failed to see the reason.

    ![Create Feed page](../assets/feeds_6.png)

1. If your organization has access to Coworker, you can also click **[!UICONTROL Ask coworker for help]** to get help to fix the error.

After you find the reason, click **[!UICONTROL Edit feed]**, change the feed configuration or the feed file, then click **[!UICONTROL Save]**.

For the causes of common errors, see [Troubleshoot feed upload errors](#troubleshoot-upload-errors).


## Troubleshoot feed upload errors {#troubleshoot-upload-errors}

The following table lists the errors that can occur when a feed fails to upload or imports only some of its items, and how to fix them.

| Error | Solution |
|---|---|
| **File not found (404)** | No file was found at the feed URL. Check that the file path is correct and that the file still exists. |
| **Access denied (403)** | The server that hosts the file denied access. Make sure that the file is publicly accessible or that [!DNL Target] is allowed to download it. |
| **Authentication failed (401 or credentials)** | [!DNL Target] could not sign in to the server that hosts the file. Update the user name and password of the feed. |
| **Server not found (DNS)** | The server address could not be found. Check the host name in the feed URL. |
| **Connection refused or timed out** | [!DNL Target] could not connect to the server that hosts the file. Make sure that the server is online and accepting connections. |
| **Customer server error** | The server that hosts the file returned an error. Check that your server is working correctly. |
| **FTP or FTPS download failed** | [!DNL Target] could not download the file from your FTP server. Check the FTP host, the file path, and the credentials. |
| **File could not be retrieved** | [!DNL Target] could not retrieve the file. Check that the feed URL is correct and reachable. |
| **Unsupported file format** | The file is not in a supported format. Feeds must be CSV or [!DNL Google Product Feed] files. |
| **Missing or invalid header** | The header row is missing or incomplete. Make sure that the first line contains all the required column names. See the [CSV format](/help/main/c-recommendations/c-products/feeds.md#section_65CC1148C7DD448FB213FDF499D35FCA). |
| **FTP folder not found** | The FTP folder in the feed settings could not be found. Check the folder path. |
| **Analytics classification not found** | [!DNL Target] could not find the [!DNL Analytics] classification that the feed uses. Check the classification in the feed settings. |
| **Partially imported** | Some rows were skipped because they were invalid, so [!DNL Recommendations] might miss some items. Review the failed items, then correct the source file. See the [CSV format](/help/main/c-recommendations/c-products/feeds.md#section_65CC1148C7DD448FB213FDF499D35FCA). |
| **Flush failed** | Something went wrong on the [!DNL Adobe] side while saving the feed. Create a Customer Care ticket. |
| **Any other error** | If your organization has access to Coworker, click **[!UICONTROL Ask coworker for help]** to troubleshoot the error. |

After you fix the problem, edit the feed and use **[!UICONTROL Test Connection]** to confirm that [!DNL Target] can reach the feed, then save the feed.
