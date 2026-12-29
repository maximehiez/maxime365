---
title: "Purview DLP for Cowork prompt files in development"
meta_title: ""
description: ""
date: 2026-12-29T10:00:00-05:00
image: "/images/blog/purview/purview_dlp_cowork_prompt_files_thumbnail.png"
categories: ["Purview"]
author: "Maxime Hiez"
tags: ["DLP", "AI", "Sensitivity Labels", "SIT", "Data protection"]
draft: false
---
---

##### Introduction
Today, the *Microsoft Purview* DLP policies that protect *Copilot Cowork* don't look at the content of a file uploaded directly in a prompt : a user can therefore attach a sensitive document without the policy evaluating it. Roadmap item *580459*, tied to message *MC1606436* published on December 25, 2026, closes this gap. It is *"In development"*, with a preview planned from mid-January to early February 2027 and general availability in early March 2027. Nothing is available yet.

---

##### Which files and which conditions ?
DLP policies for *Cowork* now evaluate the files a user uploads, references or attaches in a prompt, including for web search. The roadmap lists local files, *OneDrive* or *SharePoint* files, linked files and files stored in the cloud. No limit on file size, type or number of files is published.

Three conditions are possible :
- <u>Sensitive information types</u> : Built-in or custom
- <u>Sensitivity labels</u> : Specific labels
- <u>Unlabeled files</u> : Files that carry no label, with the *"Content is not labeled"* condition

---

##### What does the policy do with a matching file ?
Two actions are described : block the file, in which case *Cowork* doesn't use its content at all, or block web search only, in which case *Cowork* can still answer from internal sources but doesn't send the file to the web. In the rule, you choose the *Processing prompts* activity, then *Files in prompt*, and the *Block* or *Block web search only* action.

Blocking a file doesn't change the user's access to that file. Matches appear in *Activity Explorer* and in the audit logs.

---

##### What to prepare before the preview
The message states that this update changes how existing sensitivity label policies apply to prompt files. Review the existing *Copilot* and *Cowork* DLP policies that use sensitivity labels, then, before the update reaches your tenant, add a label condition with the same labels to a rule for the *Processing prompts* activity and turn that rule on right away, otherwise there is a protection gap.

The rest is standard :
- <u>Separate rules</u> : Conditions on sensitive information types and on labels can't be combined in the same rule
- <u>Simulation mode</u> : Policies can be tested there before they are turned on
- <u>Pilot group</u> : Conditions on sensitive information types and on unlabeled files can match a lot of files, so it pays to validate them on a small group first
- <u>Support team</u> : Let the support team know that *Copilot* may refuse to use some files in a prompt

The feature arrives without any admin action, and nothing changes as long as no policy targets it.

---

##### Licenses, roles and limits
The conditions on labels, on unlabeled files and on files require *Microsoft 365 E5*. The message doesn't clearly say whether detecting sensitive information types in an uploaded file also falls under that license. To edit or view a DLP policy for *Microsoft 365 Copilot*, the account must belong to a required role group, and the *Data Security AI Admin* role can also edit it.

Only the *Worldwide (Standard Multi-Tenant)* cloud is listed : *GCC*, *GCC High* and *DoD* aren't. On the documentation side, *Microsoft Learn* still states, at the time of writing, that DLP can't scan the content of files uploaded directly in prompts.

Not to be confused with item *582559*, which covers content already stored and classified with sensitive information types, excluded from *Cowork* grounding. Here, files are scanned at prompt time.

---

##### Conclusion
For an organization that lets its users attach files to *Cowork*, this is the missing piece of today's DLP, which is limited to typed text and stored content. Before the preview, it's best to list the rules that rely on labels and prepare the label condition to add to them, then test the sensitive information types in simulation mode on a pilot group. Since the conditions on labels and on unlabeled files require *Microsoft 365 E5*, the license is the first thing to check.

---

##### Sources
[Microsoft 365 - Roadmap 580459](https://www.microsoft.com/en-us/microsoft-365/roadmap?id=580459)

[Microsoft Learn - Microsoft Purview DLP for Microsoft 365 Copilot and Cowork](https://learn.microsoft.com/en-us/purview/dlp-microsoft365-copilot-location-learn-about)

---


Did you enjoy this post ? If you have any questions, comments or suggestions, please feel free to send me a message from the contact form.

Don't forget to follow us and share this post.