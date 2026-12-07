---
keywords: customer relationship management;customer record service;crs;crm;mbox3rdpartyid;customer attributes;targeting;csv;crm;adobe experience cloud people
description: Learn how to use enterprise customer data from a customer relationship management (CRM) database for content targeting in [!DNL Adobe Target].
title: What Are Customer Attributes and How Do I Use Them?
feature: Audiences
role: User, Admin, Developer
level: Intermediate, Experienced
exl-id: 4a36230a-ae86-42a2-b6fe-60e7ab45e1a8
TQID: https://experienceleague.adobe.com/Ahg5FSw4ugzcnpccVs6s5r5JMe37Oet4lEbC8CS21u4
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
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Customer attributes {#customer-attributes}

>[!BEGINSHADEBOX]

**On this page:** Learn how to use enterprise customer data from a customer relationship management (CRM) database for content targeting in [!DNL Adobe Target], and how to solve the most frequent issues.

>[!ENDSHADEBOX]

Enterprise customer data from Customer Relationship Management (CRM) databases can be used for content targeting in [!DNL Adobe Target] by using Customer Attributes service.

Enterprise customer data collected through multiple sources and stored inside CRM databases can be used in [!DNL Target] to strategically deliver the most relevant content to customers, specifically focusing on returning customers. Audiences and Customer Attributes bring together data collection and analysis with testing and optimization, making data and insights actionable.

## How customer attributes work {#overview}

[Customer Attributes](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/attributes.html) service is part of the [!DNL Adobe Experience Cloud] and provides enterprises a tool to push their customer data to the [!DNL Experience Cloud] platform.

Data onboarded to the [!DNL Experience Cloud] is available for all [!DNL Experience Cloud] workflows. [!DNL Target] uses this data for targeting returning customers based on attributes. [!DNL Adobe Analytics] consumes these attributes, and they can be used for analysis and segmentation.

![crs example](/help/main/c-target/c-visitor-profile/assets/crs.png)

## Before you begin {#before-you-begin}

Consider the following information when working with customer attributes and [!DNL Target].

### Prerequisites and uploads {#prerequisites-uploads}

* Some prerequisite requirements must be met before using the **[!UICONTROL Customer Attributes]** service. For more information, see [Customer Attributes](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/attributes.html#section_BD38693AFBF34926BA28E964963B4EA0).
* Be aware of the limitations concerning file uploads, as documented in [Customer Attributes data files and sources](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/crs-data-file.html?lang=en). As best practice:

  * Upload single large files (within the [limits specified](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/crs-data-file.html?lang=en)). Single large files are preferred over multiple smaller files.
  * If the upload must be split into several files, ensure that each file in a batch is fully processed before submitting the next file in the batch.

### Data availability {#data-availability}

* [!DNL Adobe] does not guarantee that 100% of customer attribute (visitor profile) data from CRM databases will be onboarded to the [!DNL Experience Cloud] and, thus, be available for use for targeting in [!DNL Target]. In the current design, there is a possibility that a small percentage of data (up to 0.1% of large production batches) might not be onboarded.
* The lifetime of Customer Attributes data imported from [!DNL Experience Cloud] to [!DNL Target] depends on the lifetime of the visitor profile, which is 14 days by default. For more information, see [Visitor profile lifetime](/help/main/c-target/c-visitor-profile/visitor-profile-lifetime.md#visitor-profile-lifetime).

### Visitor identification {#visitor-identification}

* If the `vst.*` parameters are the only thing identifying the visitor, the existing "authenticated" profile is not fetched as long as `authState` is UNAUTHENTICATED (0). The profile comes into play only if `authState` is changed to AUTHENTICATED (1).

  For example, if the `vst.myDataSource.id` parameter is used to identify the visitor (where `myDataSource` is the data source alias) and there is no MCID or third-party ID, using the parameter `vst.myDataSource.authState=0` does not fetch the profile that might have been created through a Customer Attributes import. If the desired behavior is to fetch the authenticated profile, the `vst.myDataSource.authState` must have the value of 1 (AUTHENTICATED).

* The following characters cannot be sent in `mbox3rdPartyID`: plus sign (+) and forward slash (/).

## Use CRM data in [!DNL Target] {#use-crm-data}

Use CRM data in [!DNL Target] by uploading a customer data file to the [!DNL Customer Attributes] service and subscribing [!DNL Target] to the attributes.

Complete the following steps to use CRM data in [!DNL Target], as illustrated below:

![crm workflow](/help/main/c-target/c-visitor-profile/assets/crm_workflow.png)

Detailed instructions for completing each of the following tasks can be found in [Create a customer attribute source and upload the data file](https://experienceleague.adobe.com/docs/core-services/interface/services/customer-attributes/t-crs-usecase.html).

1. In [!DNL Experience Cloud], click the menu icon ( ![menu icon](/help/main/c-target/c-visitor-profile/assets/menu-icon.png) ) then click **[!UICONTROL Customer Attributes]**.

   ![People](/help/main/c-target/c-visitor-profile/assets/people.png)

1. Create a data file.

   Export customer data from the CRM to CSV format to create a .csv file. Alternately, a zip or gzip file can be created for uploading. Ensure that the first row of the CSV file is the header and all rows (customer data) have the same number of entries.

   The following illustration shows a sample enterprise customer data file:

   ![crs sample](/help/main/c-target/c-visitor-profile/assets/CRS_sample.png)

   The following illustration shows a sample enterprise customer .csv file:

   ![csv sample](/help/main/c-target/c-visitor-profile/assets/CRS_CSV_sample.png)

1. Create the attribute source and upload the data file.

   Specify a Name and Description of the data source and the alias ID. The alias ID is a unique ID to be used in the Customer Attribute code in `VisitorAPI.js`.

   >[!IMPORTANT]
   >
   >The data source name and the attribute name cannot contain a period.

   The data file must comply with the file Upload Requirements and must not exceed 100 MB. If the file is too large, or data must be uploaded on a recurring basis, the files can be uploaded through FTP instead.

   * **HTTPS:** Drag and drop the .csv data file or click **[!UICONTROL Browse]** to upload from the file system.
   * **FTP:** Click the FTP link to [upload the file through FTP](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/t-upload-attributes-ftp.html). First, provide a password for the Adobe-provided FTP server. Specify the password, then click **[!UICONTROL Done]**.

   Then transfer the CSV, ZIP or GZIP file to the FTP server. After this file transfer is successful, create a file with the same name and a `.fin` extension. Transfer this empty file to the server. This indicates an End Of Transfer, and the [!DNL Experience Cloud] starts to process the data file.

1. Validate the schema.

   The validation process makes it possible to map display names and descriptions to uploaded attributes (strings, integers, numbers, and so on). Map each attribute to its correct data type, display name and description.

   Click **[!UICONTROL Save]** after the schema validation is complete. The file upload time varies depending on the size.

   ![Validate schema](/help/main/c-target/c-visitor-profile/assets/SchemaValidate.png)

1. Configure subscriptions and activate the attribute source.

   Click **[!UICONTROL Add Subscription]**, then select the solution to subscribe these attributes. [Configure subscriptions](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/subscription.html) sets up the data flow between the [!DNL Experience Cloud] and solutions. Activating the attribute source allows the data to flow to subscribed solutions. The customer records that have been uploaded are matched up with incoming ID signals from the website or application. For the limits that apply to this step, see [Limits](#limits).

### Limits {#limits}

Be aware of the following limitations when uploading data files and subscribing to attributes:

| Limit | Value |
| --- | --- |
| Maximum file size for each upload using the HTTP method | 100 MB |
| Maximum file size for each upload using the FTP method | 4 GB |
| Number of attributes allowed to subscribe | 5 for [!DNL Target Standard] and 200 for [!DNL Target Premium] |

## Use customer attributes in [!DNL Target] {#use-in-target}

Customer attributes can be used in [!DNL Target] in the following ways.

### Create targeting audiences {#targeting-audiences}

In [!DNL Target], select a customer attribute from the **[!UICONTROL Visitor Profile]** section when creating an audience. All customer attributes have the prefix &lt; data_source_name &gt; in the list. Combine these attributes as required with other data attributes to build audiences.

![Target Audience](/help/main/c-target/c-visitor-profile/assets/TargetAudience.png)

### Create profile scripts using tokens {#profile-scripts}

Customer attributes can be referenced in profile scripts using the format `crs.get('<Datasource Name>.<Attribute name>')`.

This profile script can be used directly in offers for delivering attributes that belong to the current visitor.

### Use mbox3rdPartyID in the website {#mbox3rdpartyid}

For a successful implementation, pass `mbox3rdPartyId` as a parameter to the global mbox inside the `targetPageParams()` method. The value of `mbox3rdPartyId` should be set to the customer ID that was present in the CSV data file.

```javascript
<script type="text/javascript">
            function targetPageParams() {
               return 'mbox3rdPartyId=2000578';
            }
</script>
```

### Use the Experience Cloud ID Service {#experience-cloud-id}

If the Experience Cloud ID service is used, a Customer ID and Authentication State must be set to use customer attributes in targeting. For more information, see [Customer IDs and Authentication State](https://experienceleague.adobe.com/docs/id-service/using/reference/authenticated-state.html).

For more information about using Customer Attributes in [!DNL Target], see [Create and upload customer attribute data](https://experienceleague.adobe.com/docs/core-services/interface/customer-attributes/t-crs-usecase.html).

## Issues frequently encountered {#issues}

The following issues might be encountered when working with customer attributes and [!DNL Target].

| Issue | Details |
| --- | --- |
| Customer attributes are removed because the profile is too large | There is no character limit on a particular field in the profile of the user, but if the profile gets larger than 64 K, it is truncated by removing the oldest attributes until the profile is below 64 K again. |
| Attributes not listing in the Audience Library in [!DNL Target], even after several days | This is usually a Pipeline connection problem. As a resolution, ask the Customer Attributes team to republish the feed. |
| Delivery not working based on the attribute | The profile has not been updated on the edge yet. As a resolution, ask the Customer Attributes team to republish the feed. |
| Implementation issues | The Visitor ID was not passed correctly (the ID was passed in `mboxMCGVID` instead of `setCustomerId`), or the Visitor ID was passed correctly but the AUTHENTICATION state was not set to Authenticated, or `mbox3rdPartyId` was not passed correctly. |
| `mboxUpdate` not performed properly | `mboxUpdate` was not performed properly with `mbox3rdPartyId`. |
| Customer attributes are not being imported into [!DNL Target] | If Customer Attributes data cannot be found in [!DNL Target], ensure that the import occurred within the last *x* days, where *x* is the [!DNL Target] [Visitor Profile Lifetime](/help/main/c-target/c-visitor-profile/visitor-profile-lifetime.md) value (14 days by default). |

## Training video {#training-video}

+++ Upload offline data using Customer Attributes

This video shows how to import offline CRM, help desk, point-of-sale, and other marketing data into the [!DNL Customer Attributes] service and associate it with visitors using their known IDs.

>[!VIDEO](https://video.tv.adobe.com/v/17802t1/)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-visitor-profile-working-with-customer-attributes.md}}
