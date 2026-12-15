---
title: "Purview DLP for Foundry agents in development"
meta_title: ""
description: ""
date: 2026-12-13T10:00:00-05:00
image: "/images/blog/purview/purview_dlp_foundry_agents_thumbnail.png"
categories: ["Purview"]
author: "Maxime Hiez"
tags: ["DLP", "AI", "Data protection"]
draft: false
---
---

##### Introduction
Agents built in *Microsoft Foundry* handle prompts, responses and tool calls that can contain sensitive data, and the current *Microsoft Purview* protection covers only part of these exchanges. Roadmap item *582698*, created on December 8, 2026, announces a DLP policy dedicated to *Foundry* agents. Its status is *"in development"*, with a *Preview* expected in March 2027 and general availability in June 2027.

---

##### What is announced
Administrators create a DLP policy for a new location named *Agents*, scoped to specific *Foundry* agents. This policy blocks sensitive information in user prompts, in agent responses, and in supported tool calls and their results.

Matches and actions appear in DLP alerts and in *Activity Explorer*, and the alerts also surface in *Defender*. The item doesn't link to any *Message Center* post for now.

Several points are not published : the supported tools, the sensitive information types covered, the default behavior, whether a simulation mode exists, and actions other than blocking.

---

##### What already exists today
Inline DLP for prompts in *Foundry* apps and agents is already available in Public Preview, through *MC1304291* and roadmap item *558565*. According to *MC1304291*, the Public Preview rolled out from mid-May to early June 2026. General availability was targeted for October 2026 (after a delay from mid-June), but the roadmap item is still in development : check the status in your tenant.

This protection remains limited : it blocks prompts only, based on sensitive information types. It is configured with the *New-DlpComplianceRule* cmdlet, attached to an AI app registered in *Microsoft Entra*, which enforces the rule through the *Purview* APIs. It applies only to API calls authenticated by *Entra ID* with a user-context token, or that explicitly include that context. Other scenarios show up only in *Audit* and in *Activity Explorer* of *DSPM for AI*. On the *Foundry* side, you need to turn on *Microsoft Purview Data Security* in the portal's Control Plane, or in *Defender for Cloud*.

So item *582698* brings two things : an *Agents* location to target specific agents, and coverage that extends to responses and tools, not just prompts.

---

##### Licensing and controls
The roadmap names no license for the new item. For the current feature, managing *Foundry* policies in *Purview* requires turning on *Pay-As-You-Go* billing in the organization. Nothing says whether this prerequisite will carry over.

On the control side, the policy has to be created and scoped : the default behavior is not published. For agents already in place, the *Compliance* tab of the *Foundry* portal (*Manage*, new portal only) can flag *Agents without the intended data loss prevention coverage*. The roadmap mentions only the *Worldwide (Standard Multi-Tenant)* cloud.

Two neighboring items should not be confused with this one : DLP for local agents on devices (*RM577862*, Preview in January 2027, general availability in March 2027) and DLP for *Copilot Studio* agents (*RM582697*, Preview in January 2027, general availability in June 2027).

---

##### Conclusion
The direction is right : targeting specific agents and inspecting responses and tool calls too closes the main gap in the current prompt-only DLP. But with no known information types, supported tools, simulation mode or license, it is too early to plan a deployment. Before the March 2027 Preview, it is worth setting up *DSPM for AI*, checking that *Pay-As-You-Go* billing is possible in your organization, and testing the current inline DLP on a pilot agent.

---

##### Sources
[Microsoft 365 Roadmap - ID 582698](https://www.microsoft.com/microsoft-365/roadmap?id=582698)

[Microsoft Learn - Use Microsoft Purview to manage data security & compliance for Microsoft Foundry](https://learn.microsoft.com/en-us/purview/ai-azure-foundry)

[Microsoft Learn - Monitor AI governance and compliance in Microsoft Foundry](https://learn.microsoft.com/en-us/azure/ai-foundry/control-plane/how-to-manage-compliance-security)

[Microsoft Learn - Use Microsoft Purview to manage data security & compliance for AI agents](https://learn.microsoft.com/en-us/purview/ai-agents)

---


Did you enjoy this post ? If you have any questions, comments or suggestions, please feel free to send me a message from the contact form.

Don't forget to follow us and share this post.