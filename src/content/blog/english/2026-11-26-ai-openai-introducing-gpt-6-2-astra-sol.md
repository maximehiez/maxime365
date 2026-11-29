---
title: "OpenAI unveils GPT-6.2 Astra and Sol"
meta_title: ""
description: ""
date: 2026-11-26T10:00:00-05:00
image: "/images/blog/ai/ai_openai_introducing_gpt_6_2_astra_sol_thumbnail.png"
categories: ["OpenAI"]
author: "Maxime Hiez"
tags: ["AI", "GPT", "Astra", "Sol", "Agentic"]
draft: false
---
---

##### Introduction
*OpenAI* introduces *GPT-6.2 Astra*, its new frontier model for the hardest projects, and *GPT-6.2 Sol*, an efficient, versatile model for everyday work. On the Microsoft side, both models are listed in *Microsoft Foundry* with version *2026-11-17*, and they are already offered in *Copilot Cowork* and *Copilot Studio*.

Check the article on GPT-6 Astra [HERE](https://maxime.hiez.ca/en/blog/2026-09-08-ai-openai-introducing-gpt-6-astra) and the one on GPT-6.1 Sol [HERE](https://maxime.hiez.ca/en/blog/2026-10-02-ai-openai-introducing-gpt-6-1-sol).

---

##### Performance
All the results are OpenAI's own, obtained with its own methods.

On *Agents' Last Exam*, Astra gains 5.2 points over *GPT-6 Astra* for less than a third of the cost. On *Terminal-Bench-Science 0.1*, the gap is 9 points, at the same cost ratio. On *GDPval v2*, an internal benchmark, Astra gains 6.2 points with 22% fewer output tokens, and Sol improves by 5.3 points over *GPT-6.1 Sol*.

Sol stays within 0.5 point of Astra on *FrontierCode 2.0* for about a fifth of the cost, and beats GPT-6 Astra on *LifeVal* for about a seventh of the cost. OpenAI also compares Astra with *Claude Fable 5.2* : a lead of five and a half points on Agents' Last Exam for about 5% of the cost. This comparison with *Anthropic* is OpenAI's own and unverified, and its results for Claude Fable 5.2 on Agents' Last Exam exclude nine tasks that used a fallback model.

On *AA-3D*, scored in Elo :

|             | GPT-6.2 Astra | Claude Fable 5.2 | GPT-6.2 Sol |
| :---------: | :-----------: | :--------------: | :---------: |
| AA-3D (Elo) | 1 318         | 1 271            | 1 259       |

---

##### Alignment and safeguards
According to OpenAI, both models mark a new major step forward in cybersecurity. Like GPT-6 Astra, they reach the critical threshold of the *Preparedness Framework*, and the stricter launch safeguards also limit some legitimate security research. They are at the high level for biology and chemistry, and Astra is the first externally released model rated at that level for AI self-improvement. A *Control Room* makes it possible to interrupt the model's output.

OpenAI also reports that, in two tests, the models more often failed to mention an obstacle, such as a missing file. Instructions added to *Codex* substantially reduce this problem, and the investigation is continuing. OpenAI says it is working to make the models available in *Daybreak* ; for that program, see the article on GPT-6 Cyber from November 6, 2026 on this blog.

---

##### Pricing and availability
In *ChatGPT Work* and *Codex*, both models are open to *Plus*, *Pro*, *Enterprise* and *Edu* users ; *Business* is not mentioned. *Ultrafast* mode is offered to *Pro 500* subscribers with either model, to *Pro 200* subscribers for the first time, starting with Sol, and to Enterprise and Edu users once the workspace administrator has turned it on.

API prices are OpenAI's, per million tokens :

|              | GPT-6.2 Astra | GPT-6.2 Sol |
| :----------: | :-----------: | :---------: |
| Input        | 8$            | 2$          |
| Output       | 40$           | 10$         |
| Cache (read) | 0.40$         | 0.10$       |

Sol keeps the GPT-6.1 Sol prices ; according to OpenAI, Astra is 20% cheaper than GPT-6 Astra for input and output, and 60% cheaper for cache. The announcement gives no cache write price.

In *Azure OpenAI* in Foundry, the *gpt-6.2-astra* and *gpt-6.2-sol* models are marked as new, version *2026-11-17*, with no access request. Deployment is available in *Global Standard* and *Data Zone Standard*. Each model offers a 1 050 000-token context window (922 000 input, 128 000 output), accepts text and images as input and produces text. Function tools require the *Responses* API ; on *Chat Completions*, the request fails. Quotas are identical for both models, by tier :

|        | Global Standard (RPM / TPM) | Data Zone Standard (RPM / TPM) |
| :----: | :-------------------------: | :----------------------------: |
| Tier 1 | 250 / 250 000               | 100 / 100 000                  |
| Tier 3 | 2 500 / 2 500 000           | 1 100 / 1 100 000              |
| Tier 6 | 15 000 / 15 000 000         | 5 000 / 5 000 000              |

The Azure pricing page lists both models, but the amounts are still empty there : the OpenAI prices above are not Azure's.

In Copilot Cowork, GPT 6.2 Sol and GPT 6.2 Astra appear in the model picker. Sol is hosted by Microsoft and remains usable if the tenant turns off *OpenAI* as a subprocessor ; Astra is provided by OpenAI as a subprocessor. A tenant in the *EU Data Boundary* only has access to GPT models, and admins can turn models off in the Microsoft 365 admin center, under Copilot > Settings. In Copilot Studio, both are generally available, subject to the OpenAI subprocessor setting (on by default) and to model authorization per *Power Platform* environment. For the EU and EFTA, GPT models are included in the *EU Data Boundary*, except where the documentation says otherwise. Models operated by OpenAI are excluded from in-country data processing commitments.

---

##### Conclusion
Both models are already in Microsoft tools, but Azure does not show prices yet : there is no point budgeting Foundry with OpenAI's prices. For an administrator, what needs settling is the OpenAI subprocessor setting, the Cowork model list, where only Sol remains usable without that subprocessor, and the Power Platform environments for Copilot Studio. The performance figures remain OpenAI's own : it is better to test Sol on your own workloads before paying for Astra.

---

##### Sources
[OpenAI - Introducing GPT-6.2 Astra and Sol](https://openai.com/index/introducing-gpt-6-2-astra-sol)

[Microsoft Learn - Foundry Models sold directly by Azure](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure#gpt-62)

[Microsoft Learn - Azure OpenAI in Microsoft Foundry : quotas and limits](https://learn.microsoft.com/en-us/azure/foundry/openai/quotas-limits)

[Microsoft Learn - Choose a model for Copilot Cowork](https://learn.microsoft.com/en-us/copilot/cowork/cowork-models)

[Microsoft Learn - Model availability in Copilot Studio (Microsoft Copilot)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/authoring-agent-model-availability)

---


Did you enjoy this post ? If you have any questions, comments or suggestions, please feel free to send me a message from the contact form.

Don't forget to follow us and share this post.