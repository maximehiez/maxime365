---
title: "One tab per line in Teams call history"
meta_title: ""
description: ""
date: 2026-12-07T10:00:00-05:00
image: "/images/blog/teams/teams_calls_new_call_history_multi_line_thumbnail.png"
categories: ["Teams"]
author: "Maxime Hiez"
tags: ["Telephony", "Roadmap"]
draft: false
---
---

##### Introduction
Until now, a user with several numbers in *Microsoft Teams* found all their calls in a single history in the *Calls* app. Two Message Center announcements change that : *MC1484013* adds one tab per line for multi-line users, and *MC1485056* extends the history and groups missed calls with their voicemail. The rollout is underway, but in its December 1, 2026 updates Microsoft pushed the end of general availability back to late January 2027.

---

##### One tab per line for multi-line users
*Teams Phone* users with *multi-line calling* get a dedicated tab in the Calls app for each phone line assigned to them. Call history, voicemails and recordings appear under the line they belong to.

Only users who have multi-line calling enabled and several numbers assigned are affected. For everyone else, this announcement changes nothing. The change is announced for *Teams* on Windows and Mac, as well as Teams on the web.

For context, the Learn page on multi-line says a user can be assigned up to 11 numbers (1 primary, 1 private and up to 9 alternate), and each alternate number already shows up as a separate tab in the Calls app on desktop and web. The history tabs simply extend that per-line layout.

---

##### A longer history and grouped missed calls
*MC1485056* covers the Calls app on Windows and Mac desktop and on the web, and mentions no restriction to multi-line users. The history goes from 100 records to 3 000 records or 6 months, whichever limit is reached first. A missed call and its voicemail are also grouped into a single history entry.

The platforms listed are Windows and Mac desktop and the web. The announcement doesn't say whether the new limit applies to Teams Phone devices or to clouds other than the worldwide cloud.

---

##### Rollout timeline
Both announcements follow the same path, with slightly different dates :
- <u>MC1484013</u> : Targeted Release in early November 2026 (originally early October 2026) ; general availability (*Worldwide*, *GCC*, *GCC High*, *DoD*) from early November 2026 to late January 2027 (originally late November 2026)
- <u>MC1485056</u> : Targeted Release in mid-November 2026 ; general availability (*Worldwide*) from early November 2026 to late January 2027 (originally late November 2026)

<br/>
The Microsoft Learn release notes list the multi-line tabs under November 18, 2026. As of December 7, 2026, the rollout is therefore underway but not finished : general availability runs until late January 2027. For *MC1485056*, only the worldwide cloud is listed for general availability ; don't assume GCC, GCC High or DoD.

---

##### What administrators need to know
No action is required, and neither announcement describes any policy, *Microsoft Teams Admin Center* setting or PowerShell parameter. The changes turn on automatically for the users concerned. Neither announcement mentions licensing ; multi-line calling itself relies on Teams Phone.

What's still worth doing is communication : give the help desk a heads-up, inform users and update internal documentation. Voicemails and recordings now sit under each line's tab, and a missed call no longer appears separately from its voicemail.

One caveat about the documentation : in one version consulted, the Learn page on multi-line describes a single history for all lines and a single shared voicemail box. That doesn't necessarily contradict the announcement, which talks about voicemails shown under the relevant line, but nothing confirms separate voicemail boxes per line. Check it in a tenant before training users.

---

##### Conclusion
For a user with several numbers, a history sorted by line saves guessing which number a missed call was for, and according to the announcement, the 3 000-record or 6-month history also applies outside multi-line. There's nothing to configure, so nothing to prepare apart from the help desk. What remains is to compare, in a pilot tenant, what the documentation says about voicemail with what the interface shows, then to keep an eye on the timeline : the end of the rollout has already slipped by two months.

---

##### Sources
[Microsoft Learn - Release notes for Microsoft Teams](https://learn.microsoft.com/en-us/officeupdates/teams-admin)

[Microsoft Learn - Configure multi-line in Microsoft Teams](https://learn.microsoft.com/en-us/microsoftteams/multi-line)

---


Did you enjoy this post ? If you have any questions, comments or suggestions, please feel free to send me a message from the contact form.

Don't forget to follow us and share this post.