---
title: "DLP Purview pour les agents Foundry en développement"
meta_title: ""
description: ""
date: 2026-12-13T10:00:00-05:00
image: "/images/blog/purview/purview_dlp_foundry_agents_thumbnail.png"
categories: ["Purview"]
author: "Maxime Hiez"
tags: ["DLP", "IA", "Protection de données"]
draft: false
---
---

##### Introduction
Les agents construits dans *Microsoft Foundry* manipulent des prompts, des réponses et des appels d'outils qui peuvent contenir des données sensibles, et la protection actuelle de *Microsoft Purview* ne couvre qu'une partie de ces échanges. L'élément *582698* de la feuille de route, créé le 8 Décembre 2026, annonce une politique DLP dédiée aux agents *Foundry*. Il est au statut *"en développement"*, avec une *Preview* attendue en Mars 2027 et une disponibilité générale en Juin 2027.

---

##### Ce qui est annoncé
Les administrateurs créent une politique DLP pour un nouvel emplacement nommé *Agents*, limitée à des agents *Foundry* précis. Cette politique bloque les informations sensibles dans les prompts des utilisateurs, dans les réponses de l'agent, ainsi que dans les appels d'outils pris en charge et leurs résultats.

Les correspondances et les actions apparaissent dans les alertes DLP et dans *Activity Explorer*, et les alertes remontent aussi dans *Defender*. L'élément ne renvoie à aucun message du *Message Center* pour le moment.

Plusieurs points ne sont pas publiés : les outils pris en charge, les types d'informations sensibles couverts, le comportement par défaut, l'existence d'un mode simulation et les actions autres que le blocage.

---

##### Ce qui existe déjà aujourd'hui
Une DLP en ligne pour les prompts des applications et agents *Foundry* est déjà disponible en Public Preview, via *MC1304291* et l'élément de feuille de route *558565*. Selon *MC1304291*, la Public Preview a été déployée de la mi-Mai au début Juin 2026. La disponibilité générale était visée pour Octobre 2026 (après un report par rapport à la mi-Juin), mais l'élément de feuille de route est toujours en développement : vérifiez l'état dans votre tenant.

Cette protection reste limitée : elle bloque uniquement les prompts, d'après les types d'informations sensibles. Elle se configure avec l'applet de commande *New-DlpComplianceRule*, rattachée à une application d'IA enregistrée dans *Microsoft Entra*, qui applique la règle par les API de *Purview*. Elle ne s'applique qu'aux appels d'API authentifiés par *Entra ID* avec un jeton de contexte utilisateur, ou qui incluent explicitement ce contexte. Les autres scénarios n'apparaissent que dans *Audit* et dans *Activity Explorer* de *DSPM for AI*. Côté *Foundry*, il faut activer *Microsoft Purview Data Security* dans le plan de contrôle (*Control Plane*) du portail, ou dans *Defender for Cloud*.

La nouveauté de l'élément *582698* est donc double : un emplacement *Agents* pour cibler des agents, et une couverture qui s'étend aux réponses et aux outils, pas seulement aux prompts.

---

##### Licence et contrôles
La feuille de route ne nomme aucune licence pour le nouvel élément. Pour la fonction actuelle, la gestion des politiques *Foundry* dans *Purview* exige d'activer la facturation *Pay-As-You-Go* dans l'organisation. Rien ne permet de dire si ce prérequis sera reconduit.

Côté contrôle, la politique est à créer et à cibler : le comportement par défaut n'est pas publié. Pour les agents déjà en place, l'onglet *Compliance* du portail *Foundry* (*Manage*, nouveau portail seulement) peut signaler les "agents sans la couverture DLP prévue" (*Agents without the intended data loss prevention coverage*). La feuille de route ne mentionne que le cloud *Worldwide (Standard Multi-Tenant)*.

Deux éléments voisins sont à ne pas confondre avec celui-ci : la DLP des agents locaux sur les postes (*RM577862*, Preview en Janvier 2027, disponibilité générale en Mars 2027) et la DLP des agents *Copilot Studio* (*RM582697*, Preview en Janvier 2027, disponibilité générale en Juin 2027).

---

##### Conclusion
L'orientation est bonne : cibler des agents précis et inspecter aussi les réponses et les appels d'outils comble le principal trou de la DLP actuelle, limitée aux prompts. Mais sans types d'informations, outils pris en charge, mode simulation ni licence connus, il est trop tôt pour planifier un déploiement. D'ici la Preview de Mars 2027, il est utile de mettre en place *DSPM for AI*, de vérifier que la facturation *Pay-As-You-Go* est possible dans votre organisation, et de tester la DLP en ligne actuelle sur un agent pilote.

---

##### Sources
[Microsoft 365 - Roadmap 582698](https://www.microsoft.com/fr-ca/microsoft-365/roadmap?id=582698)

[Microsoft Learn - Utiliser Microsoft Purview pour gérer la sécurité des données & la conformité pour Microsoft Foundry](https://learn.microsoft.com/fr-ca/purview/ai-azure-foundry)

[Microsoft Learn - Surveiller la gouvernance et la conformité de l’IA dans Microsoft Foundry](https://learn.microsoft.com/fr-ca/azure/ai-foundry/control-plane/how-to-manage-compliance-security)

[Microsoft Learn - Utiliser Microsoft Purview pour gérer la sécurité des données & la conformité pour les agents IA](https://learn.microsoft.com/fr-ca/purview/ai-agents)

---


Avez-vous apprécié cet article ? Vous avez des questions, commentaires ou suggestions, n'hésitez pas à m'envoyer un message depuis le formulaire de contact.

N'oubliez pas de nous suivre et de partager cet article.