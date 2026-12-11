---
title: "Entra SSPR limited to registered authentication methods"
meta_title: ""
description: ""
date: 2026-12-10T10:00:00-05:00
image: "/images/blog/entra/entra_sspr_registered_auth_methods_thumbnail.png"
categories: ["Entra ID"]
author: "Maxime Hiez"
tags: ["Security", "Password", "SSPR"]
draft: false
---
---

##### Introduction
*Microsoft Entra ID* self-service password reset (*SSPR*) currently accepts phone numbers and email addresses read from the directory, even if the user never registered them as authentication methods. That is about to end : only explicitly registered methods will be accepted. The *Message Center* announcement *MC1325414*, published May 28, 2026, still carries November 9, 2026 in its title, but that date is outdated. The message, updated December 8, 2026, puts enforcement and general availability in March 2027, while a *Microsoft Learn* page says February 2027.

---

##### What changes for users
Until now, a user whose directory entry contains a mobile phone, a business phone or an alternate email address can use it to reset their password without ever registering for the service. The *mobilePhone*, *businessPhone* and *otherMails* properties that were never registered will no longer work for SSPR verification. The Learn page isn't aligned yet either : further down, it still states that these values are used immediately, even without registration.

A user with no registered method when enforcement starts won't be able to complete a reset. They will have to register a method or go through an administrator. This is already the behavior when a user doesn't have the minimum number of methods required, one or two depending on the policy : SSPR then shows an error page.

About 86% of SSPR verifications already use registered methods. Most users won't notice anything, but the others will find out the day they forget their password.

---

##### What administrators need to prepare
The scope covers all users, administrators included, in tenants where SSPR is enabled. The message mentions the public cloud and the US clouds (*GCC*, *GCC High*, *DoD*), while its general availability line only lists worldwide, *GCC* and *GCC High*. It ties the change to the *Secure Future Initiative*.

In a hybrid tenant, values synchronized by *Entra Connect* are the first to be affected. With the default mapping, *telephoneNumber* feeds the office phone and *mobile* the mobile phone : this data no longer counts until the user has registered it themselves.

The recommended actions :
- Measure coverage in the *Microsoft Entra Admin Center*, under *Authentication methods* > *User registration details*
- Check that every user, administrators included, has at least one registered method that meets the SSPR policy
- Enable the SSPR registration campaign
- Plan for support to help with registrations
- Communicate with users and point them to *My Security Info*

<br/>

Users can register at *https://aka.ms/ssprsetup* or from *My Security Info*. The registration at sign-in option (*Require users to register when signing in*) prompts them to do so, with a reconfirmation interval of 0 to 730 days. Neither the message nor Learn mentions a switch to keep the old behavior. This is an inference from what is missing in the sources, not a confirmation. No license is mentioned either.

---

##### Diverging dates and sources
The content updated on December 8, 2026 says March 2027, with no specific day. The Learn page says February 2027, and its last update date isn't visible. So expect February or March 2027 depending on the source, and check the *Message Center* of your own tenant. The *Message Center* text doesn't cite any roadmap ID.

Another deadline in the same period : security questions are being removed from SSPR in March 2027. It isn't the same change, but it affects the same users. The retirement of Microsoft-provided SMS and voice calls is a third topic, with its own 50-day grace period for SSPR.

---

##### Conclusion
The change fits the direction Entra is taking : a password reset should rely only on methods the user has confirmed themselves. The delay buys some time, but not a reason to wait. Between now and February or March 2027, it's best to pull the *User registration details* report, find the accounts with no method (administrator accounts first) and launch the registration campaign. Users who don't register will end up at the help desk the day the change takes effect.

---

##### Sources
[Microsoft Learn - Prepopulate contact information for self-service password reset](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-sspr-authenticationdata)

[Microsoft Learn - Self-service password reset deep dive](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-sspr-howitworks)

[Microsoft Learn - Security questions authentication method](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-security-questions)

[Microsoft Learn - What happens when Microsoft-provided SMS and voice retire](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-sms-voice-retirement-experience)

---


Did you enjoy this post ? If you have any questions, comments or suggestions, please feel free to send me a message from the contact form.

Don't forget to follow us and share this post.