---
title: "Purview version trimming and last access in development"
meta_title: ""
description: ""
date: 2026-12-09T10:00:00-05:00
image: "/images/blog/purview/purview_version_trimming_retention_last_accessed_thumbnail.png"
categories: ["Purview"]
author: "Maxime Hiez"
tags: ["Governance", "Compliance", "eDiscovery"]
draft: false
---
---

##### Introduction
On *SharePoint* and *OneDrive*, retention protects files, but it also makes storage grow : everything that is retained, versions included, stays in place until the end of the period. Two Message Center announcements address this problem in *Microsoft Purview* Data Lifecycle Management. *MC1574655* lets you trim the versions that retention forces you to keep, and *MC999442* adds retention based on when a file was last accessed. Both are listed as "in development" on the roadmap : Preview is expected in January 2027, general availability between February and April 2027.

---

##### Trimming the versions kept by retention
Today, a file subject to a retention policy or an *eDiscovery* hold ignores its library's version limits until retention ends or the hold is released. A version trimming job that meets a retained version sets an expiration date on it instead of deleting it. Retained content lives in the *Preservation Hold* library, which counts against the site quota, and all the versions of a retained file are kept there in a single file.
*MC1574655* announces a policy-level setting that, once enabled, lets you trim the versions retention keeps, instead of keeping all of them. According to the announcement, some protected cases remain excluded, but their definition has not been published. The stated goal is to limit the storage consumed by retained versions while staying compliant.

This is not the version trimming that already exists at the tenant level. That one permanently deletes versions, without going through the recycle bin, and the *Learn* page describes it as in Public Preview, with a *SharePoint Advanced Management* or *Copilot* license. Nothing indicates that this requirement applies to the new setting.

---

##### Retention based on last access
*MC999442*, published in February 2025 and revised many times, most recently on December 1, 2026, announces the ability to apply a retention policy or label based on when a file was last accessed by someone in the organization. According to the announcement, the feature would be on by default and limited to Office file types, with other types not supported in this release. Both points need to be checked in your tenant's Message Center. The benefits cited are removing outdated data and better *Microsoft 365 Copilot* answers.

The start of the retention period can currently be chosen from creation, last modification (*SharePoint* and *OneDrive* files and *Microsoft 365* groups), labeling or an event. With modification, every change to the file resets the clock. Last access does not appear in the documentation yet : what counts as an access, and whether an access resets the clock, has not been published.

It also differs from the inactive files policy in *SharePoint Advanced Management*, which archives files based on their last access, but only on *SharePoint* (not *OneDrive*), in *PowerShell*, with no link to *Purview* retention. Nor is it the archive action of retention policies, which moves inactive files to *Microsoft 365 Archive* and requires a *Microsoft 365 E5* license.

---

##### Timeline, licensing and controls
- <u>Version trimming</u> : Preview in early January 2027, expected to end in mid-February 2027, then general availability from mid-February to mid-March 2027
- <u>Last-accessed retention</u> : Preview in late January 2027, expected to end in early March 2027, then general availability from early March to early April 2027

For version trimming, the Preview date comes from the roadmap (*575284*). For last-accessed retention (roadmap *472030*), the timeline has slipped again by about two weeks (announcement revised on December 1, 2026). The general availability dates come from the public disclosure of the roadmap.

Neither announcement names a license. For retention in general, the right to use it comes from *Microsoft 365 E3* or *E5* (and the *A* and *G* equivalents), *Business Premium* or *Microsoft Purview Suite*, and adaptive scopes require an *E5* level. Whether the new version setting also requires *SharePoint Advanced Management* or *Copilot* has not been stated.

As for controls, for last-accessed retention, no action is required before rollout and no toggle or opt-out is documented ; Microsoft recommends reviewing your current retention configuration and notifying users. For versions, the announcement points to the *Learn* page on version trimming. The roadmap mentions only *Worldwide (Standard Multi-Tenant)* tenants, with no *GCC*, *GCC High* or *DoD*.

---

##### Conclusion
Version trimming addresses a real quota problem, but it removes versions that retention used to protect. Wait for the *Learn* page to see what the protected cases cover before enabling anything. Last-accessed retention raises the same question, with higher stakes : without a definition of an access, it is hard to predict which files will be deleted. Between now and Preview, it is worth measuring the size of the *Preservation Hold* library on your largest sites and taking inventory of existing policies, then testing in a pilot tenant before any broad rollout.

---

##### Sources
[Microsoft 365 - Roadmap 575284](https://www.microsoft.com/en-us/microsoft-365/roadmap?id=575284)

[Microsoft 365 - Roadmap 472030](https://www.microsoft.com/en-us/microsoft-365/roadmap?id=472030)

[Microsoft Learn - Learn about retention for SharePoint and OneDrive](https://learn.microsoft.com/en-us/purview/retention-policies-sharepoint)

[Microsoft Learn - Learn about retention policies & labels to retain or delete](https://learn.microsoft.com/en-us/purview/retention)

[Microsoft Learn - Configure Microsoft 365 retention settings to automatically retain or delete content](https://learn.microsoft.com/en-us/purview/retention-settings)

[Microsoft Learn - Microsoft Purview service description](https://learn.microsoft.com/en-us/office365/servicedescriptions/microsoft-365-service-descriptions/microsoft-365-tenantlevel-services-licensing-guidance/microsoft-purview-service-description)

[Microsoft Learn - Version history limits for document library and OneDrive overview](https://learn.microsoft.com/en-us/sharepoint/document-library-version-history-limits)

[Microsoft Learn - Trim existing versions](https://learn.microsoft.com/en-us/sharepoint/trim-versions)

[Microsoft Learn - Manage inactive files policy with SharePoint Advanced Management](https://learn.microsoft.com/en-us/microsoft-365/archive/manage-inactive-files)

---


Did you enjoy this post ? If you have any questions, comments or suggestions, please feel free to send me a message from the contact form.

Don't forget to follow us and share this post.