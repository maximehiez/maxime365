---
title: "Claude Enterprise supports Purview sensitivity labels"
meta_title: ""
description: ""
date: 2026-12-11T10:00:00-05:00
image: "/images/blog/ai/ai_anthropic_purview_sensitivity_labels_thumbnail.png"
categories: ["Anthropic"]
author: "Maxime Hiez"
tags: ["AI", "Claude", "Security", "Sensitivity Labels", "Governance"]
draft: false
---
---

##### Introduction
When an organization connects an AI assistant to *Microsoft 365*, the admin wants to know whether labeled files will stay out of its reach. On December 9, 2026, *Anthropic* announced that *Claude Enterprise* supports *Microsoft Purview* sensitivity labels, in three parts : blocking in the Microsoft 365 connector and add-ins is generally available ; file checks through *inference hooks* and label IDs in the *Compliance API* are in beta.

---

##### Block labeled files and emails
Blocking applies to the Microsoft 365 connector and to the *Claude for Excel*, *PowerPoint*, *Word* and *Outlook* add-ins. It is reserved for Enterprise plans and excludes organizations with HIPAA or FERPA, hybrid deployments, government or national clouds, and zero data retention.

Nothing is blocked until an owner has connected the *Entra* tenant and chosen the labels. The path is *Organization settings*, *Data and privacy*, *Blocked sensitivity labels*, then *Connect tenant*. Only the *Owner* and *Primary Owner* roles can manage labels ; the *Admin* role can't. The connection is used only to check roles and read the label list. It requires one of the following Entra roles : *Global Administrator*, *Privileged Role Administrator*, *Compliance Administrator*, *Compliance Data Administrator*, *Security Administrator* or *Azure Information Protection Administrator*. The list holds at most 48 labels per tenant, across all connected Claude organizations ; a change usually reaches the connector within 30 minutes.

On the Microsoft side, a few prerequisites :
- <u>Co-authoring</u> : Enabled for labeled files, with support for PDFs and videos (MP4)
- <u>Emails</u> : Included in the scope of each label to block
- <u>Multi-Geo</u> : *Set-SPOTenant -EnableAIPIntegration $true* in each geography

<br/>

On a blocked file, Claude receives a notice instead of the content ; a blocked email is refused for both reading and actions. Blocking relies only on the labels Microsoft reports : content that is unlabeled, mislabeled or whose label isn't registered yet can get through.

---

##### What blocking doesn't cover
Users' Microsoft 365 access doesn't change : they still open the content directly. Also out of scope :
- Direct uploads in chat, *Projects* or *Cowork*
- *Teams* messages, the calendar, meeting transcripts and *SharePoint* pages
- Pasted text, external users and personal Microsoft accounts
- *Purview DLP* and *Copilot* policies, which aren't evaluated

<br/>

The local *Claude Desktop* connector, add-ins on third-party platforms and locally added MCP servers aren't covered either.

---

##### Check files with inference hooks
*Inference hooks* call a server that the organization hosts before Claude processes a request ; they are generally available on Enterprise. Their file-checking part (*File checks*) is in beta and off by default. Organizations with a HIPAA-ready Enterprise plan can't use it. The server receives the file metadata, its labels and the member ID ; on a deny, Anthropic doesn't store the file and doesn't pass it to Claude.

With *Send file content* turned off (the default), no content is sent : only the Purview labels of Word, Excel, PowerPoint and PDF files are read. A rule reads *file.sensitivity_labels.type*, which is *"found"*, *"unreadable"*, *"not_applicable"* or *"not_checked"*. The organization decides what to do with each response, in particular *"unreadable"* and *"not_checked"*, which a user can trigger.

The settings require the *organization:manage* permission (owners). The verdict timeout ranges from 1 to 10 000 ms, and the maximum size from 1 to 30MB ; beyond that, the file is blocked, unless the *Allow with no check* option is set.

Two limits. The rule is advisory : anyone who can edit a file can change or remove its labels, so it catches mistakes, not a member determined to get around it. And a server not updated for files normally answers *allow* to unknown frames, so it lets everything through. Coverage is also partial : *Claude Code*, Cowork and the *Files API* are excluded.

---

##### Label IDs in the Compliance API
For compliance, Anthropic reads the labels of Word, Excel, PowerPoint and PDF files uploaded to a chat or a project. Nothing needs to be enabled. The *purview_sensitivity_labels* field appears in file metadata, chat messages and the activity feed. It holds up to 16 labels, each with a *label_id* (GUID). Some organizations, such as those with zero data retention or a HIPAA-ready plan, don't receive them.

The API returns no label name : you have to map the GUIDs in Purview. Access requires the *read:compliance_user_data* scope on a Compliance access key, not an Admin API key.

The announcement also mentions Claude's security center (GA) and connector visibility in the *Admin API* and the *Compliance API* (beta).

---

##### Conclusion
For a Microsoft 365 admin, this is a useful guardrail, not a protection boundary : users keep their access, direct uploads escape blocking, and label rules can be bypassed by editing or encrypting the file. To do : connect the tenant, collect the GUIDs of the labels and their sublabels, validate the SharePoint prerequisites, then test with a labeled file. The beta parts need testing before any decision, as availability varies by organization.

---

##### Sources
[Anthropic - Claude Enterprise supports Microsoft Purview sensitivity labels (MIP)](https://claude.com/resources/articles/microsoft-purview-sensitivity-labels)

[Anthropic - Block files and email from Claude by sensitivity label](https://support.claude.com/en/articles/18549037-block-files-and-email-from-claude-by-sensitivity-label)

[Anthropic - File checks (beta)](https://platform.claude.com/docs/en/manage-claude/inference-hooks-file-checks)

[Anthropic - Configure Inference hooks](https://platform.claude.com/docs/en/manage-claude/inference-hooks-configuration)

[Anthropic - Retrieve and delete chats, files, and projects](https://platform.claude.com/docs/en/manage-claude/compliance-content-data)

[Chat with Claude](https://claude.ai)

---


Did you enjoy this post ? If you have any questions, comments or suggestions, please feel free to send me a message from the contact form.

Don't forget to follow us and share this post.