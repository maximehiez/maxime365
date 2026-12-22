---
title: "PSTN explicit consent now covers Copilot in Teams"
meta_title: ""
description: ""
date: 2026-12-22T10:00:00-05:00
image: "/images/blog/teams/teams_copilot_explicit_consent_pstn_participants_thumbnail.png"
categories: ["Teams"]
author: "Maxime Hiez"
tags: ["Telephony", "Recording", "Transcription", "Roadmap", "AI"]
draft: false
---
---

##### Introduction
A participant who joins a *Microsoft Teams* meeting by phone already hears a prompt when recording or transcription starts, if explicit consent is required. Announcement *MC1593027* extends this mechanism to *Copilot* for participants who join over the public switched telephone network (PSTN), in meetings as well as in one-on-one calls. A single prompt will cover recording, transcription and Copilot. The rollout is due to start in mid-January 2027 and finish at the end of January 2027 in the *Worldwide* cloud ; roadmap item *582700* is in development. Nothing is rolling out yet.

Check the article on consent for PSTN call recording [HERE](https://maxime.hiez.ca/en/blog/2026-10-30-teams-pstn-recording-transcription-consent).

---

##### What changes for the PSTN participant
The participant presses 1 to consent and speak, or 2 to decline and stay muted. This single decision applies to recording, transcription and Copilot : they are not asked again when another feature starts later in the same meeting or call.

The keys remain those of audio conferencing today :
- <u>1</u> : Give consent and unmute
- <u>2</u> : Decline and stay muted
- <u>*6</u> : Unmute, with a consent prompt
- <u>*5</u> : Raise your hand

<br/>
In a meeting where a policy mutes everyone on arrival, the participant must first raise their hand with *5 before giving consent again.

---

##### What the administrator controls
No action is required : the consent experience applies automatically when the relevant explicit consent policy is turned on. No new setting appears ; the existing setting remains the meeting policy one, *Require participant agreement for recording and transcription* in the *Microsoft Teams Admin Center*, which is the *ExplicitRecordingConsent* parameter of *Set-CsTeamsMeetingPolicy*. It is turned off by default. For one-on-one calls, the same parameter exists in the calling policy, with *New-CsTeamsCallingPolicy*.

The consequence concerns tenants where this setting is already turned on : their PSTN participants will also be asked to consent for Copilot, with no further action, and anyone who declines will stay muted.

Each participant's choice is recorded in the *Microsoft Purview* audit log, with the *Added information about meeting participants* filter for meetings and *Added information about call participants* for calls.

---

##### Timeline and scope
Roadmap item 582700 is in development, with general availability planned for January 2027. According to *MC1593027*, the rollout also starts in mid-January 2027 in the *GCC*, *GCC High* and *DoD* clouds, and is due to finish in mid-February 2027. It covers the *Worldwide (Standard Multi-Tenant)*, *GCC*, *GCC High* and *DoD* clouds, and carries the *Android* and *iOS* platform tags. *MC1593027* states that the change only affects PSTN participants and does not change the Teams client experience ; the roadmap's *Android* and *iOS* platform tags therefore remain unexplained.

---

##### Licensing and limits
The announcement mentions no license for the consent itself. Copilot in calls, however, requires a *Microsoft Copilot* add-on license.

Explicit consent is not supported for call queue calls.

---

##### Conclusion
The change requires no configuration, which makes it easy to miss : an organization that already requires explicit consent will see its PSTN callers prompted to accept Copilot from mid-January 2027. Until then, it is worth listing the meeting and calling policies where the setting is turned on, warning the teams that receive external callers and updating the documentation for support. As the rollout approaches, the clouds and the reason for the roadmap's *Android* and *iOS* tags remain to be checked.

---

##### Sources
[Microsoft 365 Roadmap - ID 582700](https://www.microsoft.com/en-us/microsoft-365/roadmap?id=582700)

[Microsoft Learn - Manage participant agreement for recording and transcription](https://learn.microsoft.com/en-us/microsoftteams/participant-agreement-recording-transcription)

[Microsoft Learn - Set up call recording, transcription and captions in Teams](https://learn.microsoft.com/en-us/microsoftteams/call-recording-transcription-captions)

[Microsoft Learn - Explicit consent for recording and transcription for audio conferencing](https://learn.microsoft.com/en-us/microsoftteams/conferencing-recording-consent)

[Microsoft Learn - Manage Microsoft Copilot calls in Teams](https://learn.microsoft.com/en-us/microsoftteams/copilot-teams-calling-transcription)

---


Did you enjoy this post ? If you have any questions, comments or suggestions, please feel free to send me a message from the contact form.

Don't forget to follow us and share this post.