---
keywords: targeting;a4t;geo;geotargeting;geotargeting accuracy;country;state;city;zip code;dma;mobile carrier;city codes;region codes;country codes;metro codes;profile scripts;geotargeting profile scripts;geotargeting mobile
description: Learn how to create audiences in [!DNL Adobe Target] to target users based on their geographical location.
title: Can I Target Visitors Based on Location?
feature: Audiences
role: User, Developer
level: Intermediate
solution: Target,Analytics
exl-id: e4a71a4d-e8f3-4f94-a1a7-fd250f4d5095
TQID: https://experienceleague.adobe.com/1ksd0-jtTMia-wqAfr6SxPqGVgd9t17dKSEyYrfYp1U
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: fd307ce7-56f5-4ee3-af68-a7833ff6e85e
    internal-label: API
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
---
# Geo {#geo}

>[!BEGINSHADEBOX]

**On this page:** Learn how to target users in an audience based on their geographical location, how accurate geo targeting is, and how to use geo information in profile scripts and tokens.

>[!ENDSHADEBOX]

Geo location parameters target activities and experiences based on the geography of visitors. Visitors can be included or excluded based on their country, state/province, city, zip/postal code, latitude, longitude, DMA or mobile carrier. This data is sent with each [!DNL Target] request and is based on the IP address of the visitor. These parameters are selected like any other targeting values.

## Create an audience with geo targeting {#create}

Create the audience to include or exclude visitors based on where they access an activity from.

1. In the [!DNL Target] interface, click **[!UICONTROL Audiences]** > **[!UICONTROL Create Audience]**.

1. Name the audience and add an optional description.

1. Drag and drop **[!UICONTROL Geo]** into the audience builder pane.

1. Click **[!UICONTROL Select]**, then select one of the following options:

   * **[!UICONTROL Country/Region]**
   * **[!UICONTROL State]**
   * **[!UICONTROL City]**
   * **[!UICONTROL Zip Code]**
   * **[!UICONTROL Longitude]**
   * **[!UICONTROL Latitude]**
   * **[!UICONTROL DMA]**
   * **[!UICONTROL Mobile Carrier]**

1. Specify an operator and the appropriate value.

1. (Optional) Set up additional rules for the audience.

1. Click **[!UICONTROL Done]**.

The following illustration shows an audience that targets users accessing the activity from a latitude greater than 44° and a longitude less than 22°.

![target_geo image](assets/target_geo.png)

### How geo information is determined {#geo-determined}

The geo information of a visitor is determined from the originating IP address of a [!DNL Target] location request (mbox request). The IP-to-geo resolution is done for the first call of a new session. This means that if the IP address of a visitor changes during a session, the geo information is still based on the IP address of the first call.

For **[!UICONTROL Mobile Carrier]**, [!DNL Target] uses the IP address registration data (who owns the block of IP addresses) to determine the appropriate mobile carrier using [Mobile Country Codes (MCC) and Mobile Network Codes (MNC)](https://www.mcc-mnc.com).

## Accuracy {#accuracy}

The accuracy of geo targeting depends on several factors:

* WiFi connections are more accurate than cellular networks. Cell tower-based network connections might be less accurate than wired or WiFi connections.
* When a visitor is using a cellular data connection, the accuracy of the geo-lookup can be affected by location, the data relationship of the provider with [DeviceAtlas](https://deviceatlas.com/device-data/user-agent-tester), and other factors.
* The IP address of a visitor might be mapped to the location of the visitor's ISP, which might not be the same as the actual location of the visitor.

Some mobile geo-location issues can be solved using the [Geolocation API](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API).

The following table shows the accuracy of IP-based geographical information from [DigitalEnvoy](https://www.digitalelement.com/solutions/) for wired or WiFi Internet connections. Global accuracy is more than 99.9 percent at the country level and up to 97 percent at the city level. Accuracy information does not apply to cell tower-based networks.

| Country | State | City | Region |
|--- |--- |--- |--- |
|US|99.99%|96%|94%|
|Canada|99.99%|96%|94%|
|Europe|99.99%|||
|UK|99.99%||87%|
|Germany|99.99%|95%|93%|
|Scandinavia|99%|Low 90s|Mid 80s|
|Spain|99.99%|Around 90%|Mid to high 90s|
|Asia|99%|Mid 90s|Low 90s|
|Japan|99.99%|Mid 90s|Low 90s|
|Australia|99.99%|94%|91%|

## Use geo information in profile scripts and tokens {#profile-scripts-tokens}

Geo information can be used in profile scripts, and the `profile.geolocation` values can be used directly as tokens in offers, plugins and other places.

| Value | Profile script | Token |
| --- | --- | --- |
| Country | `profile.geolocation.country` | `${profile.geolocation.country}` |
| State | `profile.geolocation.state` | `${profile.geolocation.state}` |
| City | `profile.geolocation.city` | `${profile.geolocation.city}` |
| Zip code | `profile.geolocation.zip` | `${profile.geolocation.zip}` |
| DMA | `profile.geolocation.dma` | `${profile.geolocation.dma}` |
| Domain name | `profile.geolocation.domainName` | `${profile.geolocation.domainName}` |
| ISP name | `profile.geolocation.ispName` | `${profile.geolocation.ispName}` |
| Connection speed | `profile.geolocation.connectionSpeed` | `${profile.geolocation.connectionSpeed}` |
| Mobile carrier | `profile.geolocation.mobileCarrier` | `${profile.geolocation.mobileCarrier}` |
| Latitude | | `${profile.geolocation.latitude}` |
| Longitude | | `${profile.geolocation.longitude}` |

For example, a target expression called "From North America" can be written with the following code:

`return profile.geolocation.country == 'united states' || profile.geolocation.country == 'canada' || profile.geolocation.country == 'mexico';`

## Geo-targeting FAQ {#faq}

The following questions are frequently asked about geo-targeting.

+++ How do I specify latitude and longitude?

* The value for latitude and longitude should be a numeric value in degrees.
* The value for latitude and longitude can have a maximum precision of five decimal places.
* The value for latitude should be between -90 and 90.
* The value for longitude should be between -180 and 180.

+++

+++ How does geo-targeting work for mobile devices?

Most mobile device users access content via WiFi, which means [!DNL Target]'s IP-based geo targeting is as accurate as on a desktop. Cell tower-based connections might be less accurate because the IP address of the visitor is based on the tower where the signal is being picked up. Some mobile geo-location issues can be solved using the [Geolocation API](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API).

+++

+++ How does geo feature handle visitors from AOL?

Due to the way AOL proxies its traffic, [!DNL Target] can only target them at a country level. For example, a campaign targeted to France successfully targets AOL users in France. But a campaign targeted to Paris does not successfully target AOL users in Paris. To target AOL users specifically, set the region field to "aol." For example, US AOL users can be targeted by specifying two targeting conditions: country exactly matches "united states" and region exactly matches "aol."

+++

+++ What location granularity does geo-targeting provide?

* Country - global
* State/province/region - global
* City - global
* Zip/postal code - US, Germany, Canada
* DMA/ITV (UK) - US, UK
* Mobile carrier - global

+++

+++ How can activities be tested as if the visitor comes from a different location?

* **at.js 1.*x***: Override the IP address with an IP address from a different location by using the `mboxOverride.browserIp` URL parameter. For example, if a company is in the UK, but its global campaign targets visitors in Auckland, New Zealand, use this style of URL, assuming that `60.234.0.39` is an IP address in Auckland:

  `https://www.mycompany.com?mboxOverride.browserIp=60.234.0.39`

  Clear the cookies before testing the activity.

  >[!NOTE]
  >
  >`mboxOverride.browserIp` is supported in at.js 1.*x* only. This functionality is not supported in at.js 2.*x*.

* **at.js 2.*x***: To override the IP address with at.js 2.*x*, install a browser extension/plugin (such as X-Forwarded-For Header for Chrome or Firefox). This extension passes the x-forwarded-for header in page requests.

+++

+++ How are territories, such as Puerto Rico and Hong Kong, mapped into the geo-targeting structure?

Puerto Rico, Hong Kong, and other territories are treated as separate "Country" values.

+++

+++ Does [!DNL Target] capture (and store) information such as Zip Code when activity is targeted with geo-location targeting capabilities?

No, [!DNL Target] uses geo data during the session only, then the data is discarded.

+++

## Training video {#training-video}

+++ Creating audiences

This video includes information about using audience categories:

* Create audiences
* Define audience categories

>[!VIDEO](https://video.tv.adobe.com/v/17392)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-geo.md}}
