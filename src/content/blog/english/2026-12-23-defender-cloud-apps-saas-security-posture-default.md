---
title: "Defender for Cloud Apps turns on SSPM by default"
meta_title: ""
description: ""
date: 2026-12-23T10:00:00-05:00
image: "/images/blog/defender/defender_cloud_apps_saas_security_posture_default_thumbnail.png"
categories: ["Defender"]
author: "Maxime Hiez"
tags: ["Security"]
draft: false
---
---

##### Introduction
SaaS apps connected to a tenant carry their own security settings, which few teams ever review. *Microsoft Defender for Cloud Apps* now turns on SaaS Security Posture Management (SSPM) by default for the app connectors that support it, both new and already connected (*MC1578588*). The rollout starts in mid-December 2026 and should finish by the end of January 2027. No action is required.

---

##### What changes in the tenant
Until now, a connector's security recommendations had to be turned on by hand, instance by instance. The setting now switches to *On* by itself for the apps you have already connected and for those you connect later. Once SSPM is on for a connector, it stays on.

The message states that once SSPM is turned on for a connector, it stays on, and it describes no option to turn it off. Learn only documents the *Turn on Security recommendations* command. Disabling the connector itself stops its data collection (Learn), so probably these recommendations as well : that is my interpretation, and the documentation does not present it as a way out of SSPM.

---

##### Where to see the recommendations
The recommendations appear gradually in *Microsoft Secure Score* and in *Microsoft Security Exposure Management*. In Secure Score, the *Recommended actions* tab can be filtered by product, and a recommendation's *Implementation* tab gives the remediation steps. These recommendations follow Microsoft's frameworks and can take time to update.

For US government clouds (GCC, GCC High and DoD), Exposure Management is not available : Secure Score is the entry point.

The recommended starting point is the *SaaS Security* initiative, in the Defender portal : *Exposure Management*, *Initiatives*, *SaaS Security*. It groups 12 metrics that rank hundreds of recommendations. These recommendations also feed other initiatives, including *CIS Microsoft 365 Foundations Benchmark*, *Ransomware Protection*, *Identity Security*, *Business Email Compromise* and *Zero Trust*.

---

##### Which apps are affected
The message mentions supported connectors without naming them. According to the connector table on Learn, SSPM is supported, with no Preview mention, for *Atlassian*, *Citrix ShareFile*, *DocuSign*, *Dropbox*, *GitHub*, *Google Workspace*, *Microsoft 365*, *Okta*, *ServiceNow*, *Salesforce* and *Zendesk*, and in Preview for *NetDocuments*, *Workplace by Meta* and *Zoom*. Nothing says whether the Preview connectors are included in the change.

For the *Microsoft 365* connector, you need a license for each service whose recommendations you want to see : seeing the *Microsoft Forms* ones requires a license that supports Forms.

---

##### Licenses and controls
The organization's *Defender for Cloud Apps* licenses are still required, and the app must be connected. No price and no new license has been announced.

Learn still describes the manual setting : in *Settings*, *Cloud Apps*, *Connected apps*, *App Connectors*, an instance's drawer shows whether *Security recommendations* is *On* or *Off*. With several instances of the same app, each one is set separately. If an instance is *Off*, the *...* menu offers *Turn on Security recommendations*. The Learn page still describes this setting as a manual action, with no mention of the new default. The message does not say whether an instance set back to *Off* stays that way after the rollout.

---

##### Conclusion
The change asks nothing of you, but it adds recommendations to Secure Score and Exposure Management without you having decided it, and with no option to turn it off described in the message. The real work is planning who reads them and who handles them : identify the affected connectors, open the *SaaS Security* initiative and assign the follow-up before the recommendations arrive, between now and the end of January 2027.

---

##### Sources
[Microsoft Learn - What's new for SaaS security in Microsoft Defender](https://learn.microsoft.com/en-us/defender-cloud-apps/release-notes)

[Microsoft Learn - SaaS security posture management (SSPM) overview](https://learn.microsoft.com/en-us/defender-cloud-apps/posture-overview)

[Microsoft Learn - Connect apps ... SaaS security in Microsoft Defender](https://learn.microsoft.com/en-us/defender-cloud-apps/protect-connected-apps)

[Microsoft Learn - Use the SaaS Security Initiative](https://learn.microsoft.com/en-us/defender-cloud-apps/saas-security-initiative)

---


Did you enjoy this post ? If you have any questions, comments or suggestions, please feel free to send me a message from the contact form.

Don't forget to follow us and share this post.