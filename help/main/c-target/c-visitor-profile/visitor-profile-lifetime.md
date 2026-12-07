---
keywords: Overview and Reference
description: Learn when a visitor profile expires in Adobe Target and how to extend the profile lifetime.
title: Visitor profile lifetime
feature: Audiences
role: Admin
level: Beginner
exl-id: 70cb5e3b-ed6d-450d-8c6e-f1bfe8d26e54
TQID: https://experienceleague.adobe.com/yMfacKgQthOmpfhFiuO-jGGPWZh5VrliOSi0TQ-uis0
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
# Visitor profile lifetime {#visitor-profile-lifetime}

>[!BEGINSHADEBOX]

**On this page:** Learn when a visitor profile expires in [!DNL Adobe Target] and how to extend the profile lifetime.

>[!ENDSHADEBOX]

By default, a visitor profile in [!DNL Adobe Target] expires after 14 days of inactivity for that visitor. This profile lifetime can be extended to as many as 90 days at no additional cost. To extend it, [contact Client Care or the Adobe consultant](/help/main/cmp-resources-and-contact-information.md#reference_ACA3391A00EF467B87930A450050077C).

Extending the profile lifetime does not require downloading a new [!DNL Platform Web SDK] file or at.js file.

The expiration date is not reset for existing profiles:

* If a previous visitor does not return for 15 days, that profile expires.
* If a previous visitor returns before the original two-week profile expires, the profile is reset to the extended lifetime.
* All new visitor profiles are set to the extended profile lifetime.
