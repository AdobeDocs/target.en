---
keywords: Targeting;network;target network;isp;domain name;connection speed;target isp;target domain name;target connection speed
description: Learn how to create audiences in [!DNL Adobe Target] based on network details.
title: Can I Target Visitors Based on Network Options?
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 0a479d6d-ca17-43b8-9a42-8e68f31d4d54
TQID: https://experienceleague.adobe.com/x6w2aeBu4enUJGJOFRIMidl2RaXRf-ZEwUErbB95yrY
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
---
# Network {#network}

>[!BEGINSHADEBOX]

**On this page:** Learn how to create an audience in [!DNL Adobe Target] based on network details, such as ISP, domain name and connection speed.

>[!ENDSHADEBOX]

The [!UICONTROL Network] category of the audience builder targets visitors based on network details, such as ISP, domain name and connection speed.

## Create an audience based on network details {#create}

Create the audience to include or exclude visitors based on the network they use to access the site.

1. In the [!DNL Target] interface, click **[!UICONTROL Audiences]** > **[!UICONTROL Create Audience]**.

1. Name the audience and add an optional description.

1. Drag and drop **[!UICONTROL Network]** into the audience builder pane.

1. Click **[!UICONTROL Select]**, then select one of the following options. For more information, see [Network options](#network-options).

   * **ISP:** The organization that provides internet access to the visitor.
   * **Domain Name:** The domain name for the IP address of the visitor.
   * **Connection Speed:** The type of internet connection of the visitor.

1. (Optional) Set up additional rules for the audience.

1. Click **[!UICONTROL Done]**.

The following illustration shows an audience that targets visitors using AT&T with a connection speed of **[!UICONTROL Mobile]**.

![Network target](assets/target_network.png)

## Network options {#network-options}

### ISP {#isp}

An ISP is an organization that provides internet access to its subscribers, usually at a monthly or yearly fee. Many ISPs provide additional services, such as web hosting or email. The ISP field is either a commercial ISP (such as Comcast or TimeWarner) or another entity such as a business or educational institution.

>[!NOTE]
>
>When targeting based on ISP, use the ISP name, not the popular name. Ensure that the rule is built to be case-insensitive, or always use lowercase format.

The ISP and domain name values can be tested. [https://www.whoismyisp.org](https://www.whoismyisp.org) is a good resource for targeting purposes. Use the sample IP addresses given in the following table, or enter another IP address. Then use the `mboxOverride.browserIp=` URL parameter to mimic that IP address.

The following are some examples of popular ISPs in the United States:

|  Popular Name  | ISP Name  | Domain Name  | Sample IP Address  |
|---|---|---|---|
|  Cablevision  | Cablevision Systems Corp.  | &#42;.optonline.net  | 68.196.130.239  |
|  CenturyLink  | Qwest Communications Company, LLC  | &#42;.centurylink.net  | 64.40.65.0  |
|  Charter Communications  | Charter Communications  | &#42;.charter.com  | 71.85.225.124  |
|  Comcast  | Comcast Cable Communications, Inc.  | &#42;.comcast.net  | 76.27.24.28  |
|  Cox  | Cox Communications Inc.  | &#42;cox.net  | 68.224.174.22  |
|  Speakeasy  | MegaPath Corporation  | &#42;.speakeasy.net  | 66.93.240.0  |
|  Time Warner  | Time Warner Cable Internet LLC  | &#42;.res.rr.com  | 72.229.28.185  |
|  Verizon FiOS  | MCI Communications Services, Inc. d/b/a Verizon Business  | &#42;.fios.verizon.net  | 173.68.112.34  |
|  Vivint  | Smartrove Inc.  | &#42;.vivintwireless.net  | 170.72.26.105  |
|  AT&T Wireless  | AT  | &#42;.mycingular.net  |  |
|  Sprint mobile  | Sprint Personal Communications Systems  | ip address  |  |
|  T-Mobile  | T-Mobile USA, Inc.  | ip address  | 208.54.86.0  |
|  Verizon Wireless  | Cellco Partnership DBA Verizon Wireless  | &#42;.myvzw.com  | 70.195.74.199  |

### Domain Name {#domain-name}

The domain name is the domain name for the IP address of the visitor. It is not the domain name of the website used with [!DNL Target]. This domain name is related to the IP address of the visitor and is sometimes called a hostname. It is similar to the ISP name. Sometimes the hostname references older names of companies that have rebranded their ISP name but not the domain name.

### Connection Speed {#connection-speed}

The connection speed is the speed of the connection of the visitor to the internet. Options include: broadband, cable, dialup, mobile, oc3, oc12, satellite, t1, t2, wireless and xdsl.

This field is based on the type of connection and not the actual speed itself. [!DNL Target] cannot determine the exact connection speeds of connections. The Broadband connection type is used when there is no indication of other connection types, so a specific type cannot be chosen.

## Training video {#training-video}

+++ Creating audiences

This video includes information about using audience categories:

* Create audiences
* Define audience categories

>[!VIDEO](https://video.tv.adobe.com/v/17392)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-network.md}}
