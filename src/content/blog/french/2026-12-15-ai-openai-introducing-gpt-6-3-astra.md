---
title: "OpenAI dévoile GPT-6.3 Astra"
meta_title: ""
description: ""
date: 2026-12-15T10:00:00-05:00
image: "/images/blog/ai/ai_openai_introducing_gpt_6_3_astra_thumbnail.png"
categories: ["OpenAI"]
author: "Maxime Hiez"
tags: ["IA", "GPT", "Astra", "Multimodal", "Agentique"]
draft: false
---
---

##### Introduction
*OpenAI* présente *GPT-6.3 Astra*, qui remplace *GPT-6.2 Astra* comme modèle phare, au même prix. Le modèle comprend maintenant l'audio et la vidéo, travaille plus vite et offre un mode persistant pour les tâches longues.

Voir l'article sur GPT-6.2 Astra et Sol [ICI](https://maxime.hiez.ca/blog/2026-11-26-ai-openai-introducing-gpt-6-2-astra-sol).

---

##### Ce qui change par rapport à GPT-6.2 Astra
Dans l'API, les modes standard et rapide sont servis 25% plus vite. Dans *ChatGPT*, l'usage est triplé par rapport à GPT-6.2 Astra pour les abonnés *Plus*, *Pro* et *Business*, sans limites chiffrées. Sur 855 requêtes de sites web, les évaluateurs préfèrent ceux de GPT-6.3 Astra dans près de quatre comparaisons sur cinq.

---

##### Audio et vidéo
Le modèle lit le son directement sous forme de tokens, et pas seulement par une transcription. Pour la vidéo, il encode les images ensemble pour réduire le nombre de tokens et peut revenir sur de courts segments avec plus d'images par seconde. La fonction arrive dans *ChatGPT* et *Codex*, et les développeurs y accèdent par les API *Responses* et *Agents* d'OpenAI.

---

##### Mode persistant
Dans Codex et l'API Responses d'OpenAI, le *mode persistant* laisse à Astra plus de temps sur une requête, même à l'effort maximal : des heures, parfois plus d'une journée. Avec jusqu'à 24 heures par problème, OpenAI annonce 78.5% sur des problèmes ouverts de recherche en mathématiques (67.3% à l'effort maximal) et 76.5% sur *KernelGen 1P* (60.8%).

---

##### Performances
Chaque cellule du tableau d'OpenAI donne le score et, entre parenthèses, le coût par tâche. Sans colonne GPT-6.2 Astra, aucun écart avec la version précédente ne peut en être tiré. OpenAI affirme qu'à l'effort moyen, GPT-6.3 Astra est en tête sur les principaux benchmarks, au coût par tâche le plus bas. Le tableau ne précise pas l'effort de chaque cellule, et *Claude Fable 5.2* a un meilleur score et *Gemini 4 Neon* un coût plus bas sur certaines lignes (voir plus bas).

Extrait de six des neuf benchmarks d'OpenAI :

|                              | GPT-6.3 Astra  | Claude Opus 5.5 | Claude Fable 5.2       | Gemini 4 Neon          |
| :--------------------------: | :------------: | :-------------: | :--------------------: | :--------------------: |
| Vals Index v2.3              | 71.7% (15.94$) | 68.6% (24.93$)  | 70.4% (17.93$)         | 69.8% (7.36$)          |
| AA Intelligence Index v5.0.2 | 64.0 (6.13$)   | 59.1 (10.04$)   | 64.8 (26.54$)          | 61.5 (6.44$)           |
| Terminal-Bench 4.1           | 67.3% (4.40$)  | 65.8% (14.30$)  | 65.8% (49.98$)         | 61.2% (5.82$)          |
| FrontierCode-AA 2.0          | 48.4% (7.78$)  | 46.9% (13.46$)  | 48.8% (43.37$)         | 44.4% (8.65$)          |
| Terminal-Bench-Science 0.1   | 78.9% (10.28$) | 63.3% (23.21$)  | 74.6% (non communiqué) | 70.5% (non communiqué) |
| Data Science (interne)       | 51.0% (13.83$) | 38.9% (15.74$)  | 43.5% (42.31$)         | 45.7% (5.24$)          |

Dans le détail, *Claude Fable 5.2* garde un score plus haut sur *AA Intelligence Index* et *FrontierCode-AA*, à un coût bien supérieur, et *Gemini 4 Neon* coûte moins cher sur *Vals Index* et *Data Science*.

---

##### Alignement et garde-fous
Les seuils du *Preparedness Framework* sont ceux de GPT-6.2 Astra : critique en cybersécurité, élevé pour la biologie, la chimie et l'auto-amélioration de l'IA. L'alignement est proche, avec des régressions de gravité faible : le modèle poursuit plus souvent malgré des avertissements ou va au-delà de la demande, et, quand une autorisation était requise, il est plus susceptible de continuer sans la demander.

Le modèle transformant mieux des vulnérabilités connues en exploits fonctionnels, les restrictions par défaut sur l'aide en cybersécurité à risque sont plus strictes, et les garde-fous peuvent bloquer du travail légitime. Les refus réduits se limitent, au lancement, au groupe approuvé pour *Daybreak Red*. Pour le programme, voir l'[article sur GPT-6 Cyber](https://maxime.hiez.ca/blog/2026-11-06-ai-openai-introducing-gpt-6-cyber).

---

##### Tarification et disponibilité
Dans ChatGPT et Codex, le déploiement est en cours pour les utilisateurs Plus, Pro, Business, Edu et Enterprise. Dans l'API, le modèle est *gpt-6.3-astra*, aux tarifs inchangés d'OpenAI, par million de tokens :

|                 | GPT-6.3 Astra |
| :-------------: | :-----------: |
| Entrée          | 8$            |
| Sortie          | 40$           |
| Cache (lecture) | 0.40$         |

---

##### Conclusion
Le prix par million de tokens ne bouge pas. Le comportement plus autonome du modèle invite toutefois à garder les approbations dans l'environnement qui l'exécute. Les chiffres étant ceux d'OpenAI, mieux vaut tester sur ses propres charges avant de migrer depuis GPT-6.2 Astra.

---

##### Sources
[OpenAI - Présentation de GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra)

[OpenAI - Fiche système de GPT-6.3 Astra](https://deploymentsafety.openai.com/gpt-6-3-astra)

---


Avez-vous apprécié cet article ? Vous avez des questions, commentaires ou suggestions, n'hésitez pas à m'envoyer un message depuis le formulaire de contact.

N'oubliez pas de nous suivre et de partager cet article.