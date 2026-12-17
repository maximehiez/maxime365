---
title: "OpenAI unveils GPT-6.3 Astra"
meta_title: ""
description: ""
date: 2026-12-15T10:00:00-05:00
image: "/images/blog/ai/ai_openai_introducing_gpt_6_3_astra_thumbnail.png"
categories: ["OpenAI"]
author: "Maxime Hiez"
tags: ["AI", "GPT", "Astra", "Multimodal", "Agentic"]
draft: false
---
---

##### Introduction
*OpenAI* introduces *GPT-6.3 Astra*, which replaces *GPT-6.2 Astra* as its flagship model, at the same price. The model now understands audio and video, works faster and offers a persistent mode for long tasks.

Check the article on GPT-6.2 Astra and Sol [HERE](https://maxime.hiez.ca/en/blog/2026-11-26-ai-openai-introducing-gpt-6-2-astra-sol).

---

##### What changes compared to GPT-6.2 Astra
In the API, the standard and fast modes are served 25% faster. In *ChatGPT*, usage is tripled compared to GPT-6.2 Astra for *Plus*, *Pro* and *Business* subscribers, with no stated numeric limits. On 855 website requests, evaluators prefer the ones from GPT-6.3 Astra in nearly four comparisons out of five.

---

##### Audio and video
The model reads sound directly as tokens, not just through a transcript. For video, it encodes frames together to reduce the number of tokens and can go back to short segments with more frames per second. The feature is coming to *ChatGPT* and *Codex*, and developers can reach it through OpenAI's *Responses* and *Agents* APIs.

---

##### Persistent mode
In Codex and OpenAI's Responses API, *persistent mode* gives Astra more time on a request, even at maximum effort : hours, sometimes more than a day. With up to 24 hours per problem, OpenAI reports 78.5% on open research problems in mathematics (67.3% at maximum effort) and 76.5% on *KernelGen 1P* (60.8%).

---

##### Performance
Each cell in OpenAI's table gives the score and, in parentheses, the cost per task. Without a GPT-6.2 Astra column, no gap with the previous version can be drawn from it. OpenAI claims that at medium effort, GPT-6.3 Astra leads on the main benchmarks, at the lowest cost per task. The table does not specify the effort of each cell, and *Claude Fable 5.2* has a better score and *Gemini 4 Neon* a lower cost on some rows (see below).

Excerpt of six of OpenAI's nine benchmarks :

|                              | GPT-6.3 Astra  | Claude Opus 5.5 | Claude Fable 5.2      | Gemini 4 Neon         |
| :--------------------------: | :------------: | :-------------: | :-------------------: | :-------------------: |
| Vals Index v2.3              | 71.7% (15.94$) | 68.6% (24.93$)  | 70.4% (17.93$)        | 69.8% (7.36$)         |
| AA Intelligence Index v5.0.2 | 64.0 (6.13$)   | 59.1 (10.04$)   | 64.8 (26.54$)         | 61.5 (6.44$)          |
| Terminal-Bench 4.1           | 67.3% (4.40$)  | 65.8% (14.30$)  | 65.8% (49.98$)        | 61.2% (5.82$)         |
| FrontierCode-AA 2.0          | 48.4% (7.78$)  | 46.9% (13.46$)  | 48.8% (43.37$)        | 44.4% (8.65$)         |
| Terminal-Bench-Science 0.1   | 78.9% (10.28$) | 63.3% (23.21$)  | 74.6% (not disclosed) | 70.5% (not disclosed) |
| Data Science (internal)      | 51.0% (13.83$) | 38.9% (15.74$)  | 43.5% (42.31$)        | 45.7% (5.24$)         |

In detail, *Claude Fable 5.2* keeps a higher score on *AA Intelligence Index* and *FrontierCode-AA*, at a much higher cost, and *Gemini 4 Neon* costs less on *Vals Index* and *Data Science*.

---

##### Alignment and safeguards
The *Preparedness Framework* thresholds are those of GPT-6.2 Astra : critical for cybersecurity, high for biology, chemistry and AI self-improvement. Alignment is close, with low-severity regressions : the model more often continues despite warnings or goes beyond the request, and, when authorization was required, it is more likely to continue without asking for it.

Because the model is better at turning known vulnerabilities into working exploits, the default restrictions on risky cybersecurity help are stricter, and the safeguards can block legitimate work. The reduced refusals are limited, at launch, to the group approved for *Daybreak Red*. For the program, see the [article on GPT-6 Cyber](https://maxime.hiez.ca/en/blog/2026-11-06-ai-openai-introducing-gpt-6-cyber).

---

##### Pricing and availability
In ChatGPT and Codex, the rollout is under way for Plus, Pro, Business, Edu and Enterprise users. In the API, the model is *gpt-6.3-astra*, at OpenAI's unchanged rates, per million tokens :

|              | GPT-6.3 Astra |
| :----------: | :-----------: |
| Input        | 8$            |
| Output       | 40$           |
| Cache (read) | 0.40$         |

---

##### Conclusion
The price per million tokens does not change. The model's more autonomous behavior is a reason to keep approvals in the environment that runs it, though. Since the figures are OpenAI's, it is best to test on your own workloads before migrating from GPT-6.2 Astra.

---

##### Sources
[OpenAI - Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra)

[OpenAI - GPT-6.3 Astra system card](https://deploymentsafety.openai.com/gpt-6-3-astra)

---


Did you enjoy this post ? If you have any questions, comments or suggestions, please feel free to send me a message from the contact form.

Don't forget to follow us and share this post.