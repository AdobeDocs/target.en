---
keywords: Overview and Reference
description: Learn how to use Adobe [!DNL Target] with Adobe Campaign to optimize email content.
title: Integrate Target with Adobe Campaign
feature: Integrations
role: User, Admin
level: Intermediate
exl-id: 605b8fe4-e32f-43bc-9131-245008b655e1
TQID: https://experienceleague.adobe.com/RMW9ijj8UqzrDr1-PKwwfw5aWfH4YmtSi1HR7rLDSZ4
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
---
# Integrate [!DNL Target] with Adobe Campaign {#campaign-target-integration}

>[!BEGINSHADEBOX]

**On this page:** Learn how [!DNL Target] and [!DNL Adobe Campaign] work together to optimize email content, including the limitations and the steps to include a [!DNL Target] offer in an email.

>[!ENDSHADEBOX]

[!DNL Target] with [!DNL Adobe Campaign] optimizes email content. A redirect offer is created in [!DNL Target], and [!DNL Adobe Campaign] manages the email offers. For example, different offers can be displayed for male and female recipients.

## How the integration works {#how-it-works}

The integration takes place when the email is opened. When the customer opens the email, a call is made to [!DNL Target] and a dynamic version of the content appears. The content consists of a static image supported by all browsers. [!DNL Target] tracks the reaction to the offer at the audience or session level, and that data is available in [!DNL Target] reports.

[!DNL Target] can track the following data:

* User agent
* IP address
* Geographical location
* Segment associated with the visitor's ID in [!DNL Target] (subject to legal approval)
* Data from [!DNL Campaign] Datamart

Both solutions are used to set up different parts of the integration:

| Solution | Part of the integration |
|---|---|
| [!DNL Target] | The raw box and the experience |
| [!DNL Campaign] | The delivery |

>[!NOTE]
>
>When using a rawbox and [!DNL Target], see the important security notice under [Create allowlists that specify hosts that are authorized to send mbox calls to Target](/help/main/administrating-target/hosts.md#allowlist).

## Limitations {#limitations}

The integration has the following limitations:

* Content cannot be personalized, because only an image can be used.
* Tracking is not consolidated in [!DNL Adobe Campaign].
* There is no unified user experience.

## Before you begin {#section_FF19BF1BCA064260930BF6C141313B0E}

Before [!DNL Adobe Campaign] is used to set up the targeted email offers, set up the following in [!DNL Target]:

* Two or more [!DNL Target] redirect offers

  See [Create redirect offer](/help/main/c-experiences/c-manage-content/offer-redirect.md).

* A [!DNL Target] activity with an experience for each offer and the desired [success metric](/help/main/c-activities/r-success-metrics/success-metrics.md).

  See [Redirect to a URL](/help/main/c-experiences/c-visual-experience-composer/redirect-offer.md).

Start the activity in [!DNL Target] before setting up the [!DNL Campaign] portion of the integration.

## Include a [!DNL Target] offer in an [!DNL Adobe Campaign] email {#section_B201BBE27A704E18AF0D553F35695837}

A [!DNL Target] offer is included in an email in [!DNL Adobe Campaign] as a dynamic image served by [!DNL Adobe Target].

1. Create an email in [!DNL Adobe Campaign].

1. In the email properties, click **[!UICONTROL Include]** > **[!UICONTROL Dynamic image served by Adobe Target]**.

1. Select the default image from the shared assets.

1. Specify the location (rawbox).

1. Add any other decisioning parameters, such as the gender of the recipient.

1. Preview the email, selecting at least one recipient for each offer (in this case, a male and a female).

1. In [!DNL Campaign], define the [!DNL Target] Edge server that is used to control the activity and the name of the tenant.

1. Specify the external account used for the [!DNL Adobe Experience Cloud], so that the resources in the [!DNL Experience Cloud] can be accessed.

For more information, refer to the [!DNL Adobe Campaign] documentation.

## Video: Integrate [!DNL Target] with [!DNL Campaign] {#video}

>[!VIDEO](https://video.tv.adobe.com/v/35149)

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-campaign-and-target.md}}
