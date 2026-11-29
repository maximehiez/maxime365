---
title: "OpenAI dévoile GPT-6.2 Astra et Sol"
meta_title: ""
description: ""
date: 2026-11-26T10:00:00-05:00
image: "/images/blog/ai/ai_openai_introducing_gpt_6_2_astra_sol_thumbnail.png"
categories: ["OpenAI"]
author: "Maxime Hiez"
tags: ["IA", "GPT", "Astra", "Sol", "Agentique"]
draft: false
---
---

##### Introduction
*OpenAI* présente *GPT-6.2 Astra*, son nouveau modèle de pointe pour les projets les plus difficiles, et *GPT-6.2 Sol*, un modèle efficace et polyvalent pour le travail de tous les jours. Côté Microsoft, les deux modèles sont listés dans *Microsoft Foundry* avec la version *2026-11-17*, et ils sont déjà proposés dans *Copilot Cowork* et *Copilot Studio*.

Voir l'article sur GPT-6 Astra [ICI](https://maxime.hiez.ca/blog/2026-09-08-ai-openai-introducing-gpt-6-astra) et celui sur GPT-6.1 Sol [ICI](https://maxime.hiez.ca/blog/2026-10-02-ai-openai-introducing-gpt-6-1-sol).

---

##### Performances
Tous les résultats sont ceux d'OpenAI, avec ses propres méthodes.

Sur *Agents' Last Exam*, Astra gagne 5.2 points sur *GPT-6 Astra* pour moins du tiers du coût. Sur *Terminal-Bench-Science 0.1*, l'écart est de 9 points, au même rapport de coût. Sur *GDPval v2*, un benchmark interne, Astra gagne 6.2 points avec 22% de tokens de sortie en moins, et Sol progresse de 5.3 points sur *GPT-6.1 Sol*.

Sol se tient à moins de 0.5 point d'Astra sur *FrontierCode 2.0* pour environ un cinquième du coût, et dépasse GPT-6 Astra sur *LifeVal* pour environ un septième du coût. OpenAI compare aussi Astra à *Claude Fable 5.2* : cinq points et demi d'avance sur Agents' Last Exam pour environ 5% du coût. Cette comparaison avec *Anthropic* est celle d'OpenAI, non vérifiée, et ses résultats pour Claude Fable 5.2 sur Agents' Last Exam excluent neuf tâches qui ont fait appel à un modèle de secours.

Sur *AA-3D*, noté en Elo :

|             | GPT-6.2 Astra | Claude Fable 5.2 | GPT-6.2 Sol |
| :---------: | :-----------: | :--------------: | :---------: |
| AA-3D (Elo) | 1 318         | 1 271            | 1 259       |

---

##### Alignement et garde-fous
Les deux modèles marquent, selon OpenAI, une nouvelle avancée majeure en cybersécurité. Comme GPT-6 Astra, ils atteignent le seuil critique du *Preparedness Framework*, et les garde-fous de lancement, plus stricts, limitent aussi certaines recherches de sécurité légitimes. Ils sont au niveau élevé pour la biologie et la chimie, et Astra est le premier modèle diffusé à l'externe classé à ce niveau pour l'auto-amélioration de l'IA. Un *Control Room* permet d'interrompre la sortie du modèle.

OpenAI signale aussi que, dans deux tests, les modèles omettaient plus souvent un obstacle, comme un fichier manquant. Des instructions ajoutées à *Codex* réduisent nettement ce défaut, et l'enquête se poursuit. OpenAI dit travailler à rendre les modèles disponibles dans *Daybreak* ; pour ce programme, voir l'article sur GPT-6 Cyber du 6 Novembre 2026 sur ce blog.

---

##### Tarification et disponibilité
Dans *ChatGPT Work* et *Codex*, les deux modèles sont ouverts aux utilisateurs *Plus*, *Pro*, *Enterprise* et *Edu* ; *Business* n'est pas cité. Le mode *Ultrafast* est offert aux abonnés *Pro 500* avec l'un ou l'autre modèle, aux abonnés *Pro 200* pour la première fois, en commençant par Sol, et aux utilisateurs Enterprise et Edu une fois que l'administrateur de l'espace de travail l'a activé.

Les tarifs de l'API sont ceux d'OpenAI, par million de tokens :

|                 | GPT-6.2 Astra | GPT-6.2 Sol |
| :-------------: | :-----------: | :---------: |
| Entrée          | 8$            | 2$          |
| Sortie          | 40$           | 10$         |
| Cache (lecture) | 0.40$         | 0.10$       |

Sol reprend les tarifs de GPT-6.1 Sol ; Astra est, selon OpenAI, 20% moins cher que GPT-6 Astra en entrée et en sortie, et 60% moins cher en cache. L'annonce ne donne pas de tarif d'écriture du cache.

Dans *Azure OpenAI* dans Foundry, les modèles *gpt-6.2-astra* et *gpt-6.2-sol* sont marqués nouveaux, version *2026-11-17*, sans demande d'accès. Le déploiement se fait en *Global Standard* et *Data Zone Standard*. Chaque modèle offre 1 050 000 tokens de contexte (922 000 en entrée, 128 000 en sortie), accepte texte et images en entrée et produit du texte. Les outils de fonction exigent l'API *Responses*, sur *Chat Completions* la requête échoue. Les quotas sont identiques pour les deux modèles, par palier :

|          | Global Standard (RPM / TPM) | Data Zone Standard (RPM / TPM) |
| :------: | :-------------------------: | :----------------------------: |
| Palier 1 | 250 / 250 000               | 100 / 100 000                  |
| Palier 3 | 2 500 / 2 500 000           | 1 100 / 1 100 000              |
| Palier 6 | 15 000 / 15 000 000         | 5 000 / 5 000 000              |

La page de tarifs d'Azure liste les deux modèles, mais les montants y sont encore vides : les prix d'OpenAI ci-dessus ne sont pas ceux d'Azure.

Dans Copilot Cowork, GPT 6.2 Sol et GPT 6.2 Astra figurent dans le sélecteur de modèles. Sol est hébergé par Microsoft et reste utilisable si le tenant désactive *OpenAI* comme sous-traitant ; Astra est fourni par OpenAI en tant que sous-traitant. Un tenant dans l'*EU Data Boundary* n'a accès qu'aux modèles GPT, et les modèles se désactivent dans le Centre d'administration Microsoft 365, sous Copilot > Paramètres. Dans Copilot Studio, les deux sont en disponibilité générale, sous réserve du paramètre de sous-traitant OpenAI (activé par défaut) et de l'autorisation des modèles par environnement *Power Platform*. Pour l'UE et l'AELE, les modèles GPT sont inclus dans l'*EU Data Boundary*, sauf exception de la documentation. Les modèles opérés par OpenAI sont exclus des engagements de traitement des données dans le pays.

---

##### Conclusion
Les deux modèles sont déjà dans les outils Microsoft, mais Azure n'affiche pas encore de prix : inutile de budgéter Foundry avec les tarifs d'OpenAI. Pour un administrateur, le point à régler tient dans le paramètre de sous-traitant OpenAI, la liste des modèles de Cowork, où seul Sol reste utilisable sans ce sous-traitant, et les environnements Power Platform pour Copilot Studio. Les chiffres de performance restent ceux d'OpenAI : mieux vaut tester Sol sur ses propres charges avant de payer Astra.

---

##### Sources
[OpenAI - Présentation de GPT-6.2 Astra et Sol](https://openai.com/fr-FR/index/introducing-gpt-6-2-astra-sol)

[Microsoft Learn - Modèles Foundry vendus par Azure](https://learn.microsoft.com/fr-ca/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure#gpt-62)

[Microsoft Learn - Azure OpenAI dans Microsoft Foundry : quotas et limites des modèles](https://learn.microsoft.com/fr-ca/azure/foundry/openai/quotas-limits)

[Microsoft Learn - Choisir un modèle pour Copilot Cowork](https://learn.microsoft.com/fr-ca/copilot/cowork/cowork-models)

[Microsoft Learn - Disponibilité des modèles dans Copilot Studio (Microsoft Copilot)](https://learn.microsoft.com/fr-ca/microsoft-copilot-studio/agents-experience/authoring-agent-model-availability)

---


Avez-vous apprécié cet article ? Vous avez des questions, commentaires ou suggestions, n'hésitez pas à m'envoyer un message depuis le formulaire de contact.

N'oubliez pas de nous suivre et de partager cet article.