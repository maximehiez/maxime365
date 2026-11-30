---
title: "Entra PIM pour les rôles d'application en Preview"
meta_title: ""
description: ""
date: 2026-11-29T10:00:00-05:00
image: "/images/blog/entra/entra_pim_for_app_roles_thumbnail.png"
categories: ["Entra ID"]
author: "Maxime Hiez"
tags: ["Gouvernance", "Sécurité", "PIM"]
draft: false
---
---

##### Introduction
Les rôles définis par une application (rôles d'application) sont attribués de façon active : l'utilisateur les détient sans avoir à les activer. *Microsoft Entra Privileged Identity Management* (*PIM*) gère maintenant les attributions éligibles et actives de ces rôles. La fonctionnalité est documentée en *Preview* sur *Microsoft Learn*, seule source officielle trouvée : aucune annonce, aucun identifiant du *Message Center* ni de la feuille de route, aucune date de disponibilité générale. Désactiver ou laisser expirer une activation ne révoque cependant ni les jetons ni les sessions déjà émis.

---

##### Ce que PIM apporte aux rôles d'application
Un administrateur crée une attribution éligible plutôt qu'active. La personne concernée l'active quand elle en a besoin, puis la désactive à la fin. Les politiques sont similaires à celles des autres fournisseurs PIM : approbation, authentification multifacteur, justification et durée maximale d'activation.

PIM ne change pas ce qu'un rôle permet, c'est toujours l'application qui le définit. Toute application d'entreprise qui expose des rôles est concernée, Microsoft ou tierce, même si son inscription n'appartient pas au tenant, et aucune étape d'intégration n'est requise.

L'interface se trouve sous *ID Governance* > *Privileged Identity Management* > *App Roles (Preview)*. Les attributions éligibles prennent en charge les utilisateurs, les groupes, les agents et les identités d'agent ; les attributions actives, les utilisateurs, les groupes et les identités de charge de travail. Pour un groupe éligible, chaque membre active le rôle pour lui-même.

![image](/images/blog/entra/entra_pim_for_app_roles_001.png)

---

##### Ce que la désactivation ne fait pas
Après l'activation, l'application doit obtenir un nouveau jeton avant de pouvoir utiliser le rôle. À l'inverse, la désactivation ou l'expiration n'invalide pas automatiquement les jetons déjà émis ni les sessions d'application existantes. Mettre fin à une activation dans PIM ne garantit donc pas un retrait immédiat de l'accès dans l'application.

C'est là que la promesse du juste-à-temps s'affaiblit : l'accès peut persister aussi longtemps que le jeton ou la session de l'application. De même, l'approbation d'une demande ne prouve pas que l'application a commencé à accorder l'accès. Dernier détail : une désactivation n'est possible qu'après cinq minutes d'activité minimum.

Côté contrôle, les paramètres se règlent par rôle : durée d'activation, authentification multifacteur ou contexte d'authentification de l'accès conditionnel, justification, ticket, approbation et expiration des attributions. Aucun interrupteur au niveau du tenant n'apparaît dans la documentation consultée, et elle ne décrit ni appel *Graph* ni cmdlet *PowerShell* pour ces rôles. Pendant la Preview, les tenants sous licence y accèdent automatiquement, sans étape d'activation, dans tous les clouds.

---

##### Licences : les pages se contredisent
Les pages de Learn ne s'accordent pas. Certaines indiquent qu'il faut un plan de licence *Microsoft 365 E7* pour la Preview, en précisant que les exigences de licence ne sont pas encore annoncées. D'autres exigent des licences *Microsoft Entra ID Governance*. La documentation sur *Entra ID Governance* précise que Microsoft 365 E7 inclut toutes ses fonctionnalités, ce qui pourrait réconcilier les deux versions, mais aucune des pages sur les rôles d'application ne le dit. La page de démarrage de PIM précise que les licences ID Governance sont nécessaires, et non Entra ID P2 seul, pour les utilisateurs avec une attribution éligible ou limitée dans le temps et pour les approbateurs. Mieux vaut ne tenir aucune des deux pour acquise avant d'avoir vérifié dans son propre tenant.

---

##### Conclusion
L'idée est bonne pour les rôles d'application attribués de façon active, mais l'absence de révocation des jetons et des sessions réduit ce que PIM garantit : l'accès peut survivre à la fin de l'activation. Tant que la fonctionnalité reste en Preview, sans annonce ni licence tranchée, un pilote sur une application peu critique est plus raisonnable qu'un déploiement, avec une mesure de la durée réelle des sessions de l'application.

---

##### Sources
[Microsoft Learn - Privileged Identity Management (PIM) pour les rôles d'application (préversion)](https://learn.microsoft.com/fr-ca/entra/id-governance/privileged-identity-management/concept-pim-for-app-roles)

[Microsoft Learn - Attribuer des rôles d'application dans Privileged Identity Management (préversion)](https://learn.microsoft.com/fr-ca/entra/id-governance/privileged-identity-management/app-roles-assign)

[Microsoft Learn - Activer les rôles d'application dans Privileged Identity Management (préversion)](https://learn.microsoft.com/fr-ca/entra/id-governance/privileged-identity-management/app-roles-activate)

[Microsoft Learn - Configurer les paramètres de rôle d'application dans Privileged Identity Management (version préliminaire)](https://learn.microsoft.com/fr-ca/entra/id-governance/privileged-identity-management/app-roles-settings)

[Microsoft Learn - Commencer à utiliser Privileged Identity Management](https://learn.microsoft.com/fr-ca/entra/id-governance/privileged-identity-management/pim-getting-started)

[Microsoft Learn - Notions de base de la licence Gouvernance Microsoft Entra ID](https://learn.microsoft.com/fr-ca/entra/id-governance/licensing-fundamentals)

---


Avez-vous apprécié cet article ? Vous avez des questions, commentaires ou suggestions, n'hésitez pas à m'envoyer un message depuis le formulaire de contact.

N'oubliez pas de nous suivre et de partager cet article.