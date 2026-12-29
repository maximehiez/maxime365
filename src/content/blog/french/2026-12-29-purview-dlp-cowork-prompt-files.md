---
title: "DLP Purview pour les fichiers des invites Cowork en développement"
meta_title: ""
description: ""
date: 2026-12-29T10:00:00-05:00
image: "/images/blog/purview/purview_dlp_cowork_prompt_files_thumbnail.png"
categories: ["Purview"]
author: "Maxime Hiez"
tags: ["DLP", "IA", "Sensitivity Labels", "SIT", "Protection de données"]
draft: false
---
---

##### Introduction
Aujourd'hui, les politiques DLP de *Microsoft Purview* qui protègent *Copilot Cowork* ne regardent pas le contenu d'un fichier téléversé directement dans une invite : un utilisateur peut donc joindre un document sensible sans que la politique l'évalue. L'élément *580459* de la feuille de route, associé au message *MC1606436* publié le 25 Décembre 2026, comble ce trou. Il est en statut *"en développement"*, avec une préversion prévue de la mi-Janvier au début Février 2027 et une disponibilité générale au début Mars 2027. Rien n'est disponible pour le moment.

---

##### Quels fichiers et quelles conditions ?
Les politiques DLP pour *Cowork* évaluent désormais les fichiers que l'utilisateur téléverse, référence ou joint dans une invite, y compris pour la recherche web. La feuille de route cite les fichiers locaux, ceux de *OneDrive* ou de *SharePoint*, les fichiers liés et ceux stockés dans le nuage. Aucune limite de taille, de type ou de nombre de fichiers n'est publiée.

Trois conditions sont possibles :
- <u>Types d'informations sensibles</u> : Intégrés ou personnalisés
- <u>Étiquettes de sensibilité</u> : Des étiquettes précises
- <u>Fichiers sans étiquette</u> : Les fichiers qui n'en portent aucune, avec la condition *"Content is not labeled"*

---

##### Que fait la politique d'un fichier correspondant ?
Deux actions sont décrites : bloquer le fichier, auquel cas *Cowork* n'utilise pas son contenu du tout, ou bloquer uniquement la recherche web, auquel cas *Cowork* peut encore répondre à partir des sources internes mais n'envoie pas le fichier vers le web. Dans la règle, on choisit l'activité *Processing prompts*, puis *Files in prompt*, et l'action *Block* ou *Block web search only*.

Bloquer un fichier ne change pas l'accès de l'utilisateur à ce fichier. Les correspondances apparaissent dans *Activity Explorer* et dans les journaux d'audit.

---

##### Ce qu'il faut préparer avant la préversion
Le message précise que cette mise à jour modifie la façon dont les politiques d'étiquettes de sensibilité existantes s'appliquent aux fichiers des invites. Il faut passer en revue les politiques DLP *Copilot* et *Cowork* existantes qui utilisent des étiquettes de sensibilité, puis ajouter, avant que la mise à jour n'atteigne le client, une condition d'étiquette avec les mêmes étiquettes à une règle pour l'activité *Processing prompts* et activer cette règle tout de suite, sans quoi il y a un trou de protection.

Le reste est classique :
- <u>Règles séparées</u> : Les conditions sur les types d'informations sensibles et sur les étiquettes ne peuvent pas être combinées dans la même règle
- <u>Mode simulation</u> : Les politiques peuvent y être testées avant activation
- <u>Groupe pilote</u> : Les conditions sur les types d'informations sensibles et sur les fichiers sans étiquette peuvent correspondre à beaucoup de fichiers, d'où l'intérêt de les valider d'abord sur un petit groupe
- <u>Support technique</u> : Prévenir le support que *Copilot* peut refuser d'utiliser certains fichiers dans une invite

La fonction arrive sans action de l'administrateur, et rien ne change tant qu'aucune politique ne la cible.

---

##### Licences, rôles et limites
Les conditions sur les étiquettes, les fichiers sans étiquette et les fichiers exigent *Microsoft 365 E5*. Le message ne dit pas clairement si la détection de types d'informations sensibles dans un fichier téléversé relève aussi de cette licence. Pour modifier ou consulter une politique DLP pour *Microsoft 365 Copilot*, le compte doit appartenir à un groupe de rôles requis, et le rôle *Data Security AI Admin* peut aussi la modifier.

Seul le cloud *Worldwide (Standard Multi-Tenant)* est listé : *GCC*, *GCC High* et *DoD* ne le sont pas. Côté documentation, *Microsoft Learn* indique encore, au moment d'écrire, que la DLP ne peut pas analyser le contenu des fichiers téléversés directement dans les invites.

Ne pas confondre avec l'élément *582559*, qui porte sur le contenu déjà stocké et classé avec des types d'informations sensibles, exclu de l'ancrage (*grounding*) de *Cowork*. Ici, les fichiers sont analysés au moment de l'invite.

---

##### Conclusion
Pour une organisation qui laisse ses utilisateurs joindre des fichiers à *Cowork*, c'est la pièce manquante de la DLP actuelle, limitée au texte saisi et au contenu stocké. D'ici la préversion, il vaut mieux recenser les règles qui reposent sur les étiquettes et préparer la condition d'étiquette à y ajouter, puis tester les types d'informations sensibles en simulation sur un groupe pilote. Les conditions sur les étiquettes et sur les fichiers sans étiquette exigeant *Microsoft 365 E5*, la licence sera le premier point à vérifier.

---

##### Sources
[Microsoft 365 - Roadmap 580459](https://www.microsoft.com/fr-ca/microsoft-365/roadmap?id=580459)

[Microsoft Learn - Microsoft DLP Purview pour Microsoft 365 Copilot et Cowork](https://learn.microsoft.com/fr-ca/purview/dlp-microsoft365-copilot-location-learn-about)

---


Avez-vous apprécié cet article ? Vous avez des questions, commentaires ou suggestions, n'hésitez pas à m'envoyer un message depuis le formulaire de contact.

N'oubliez pas de nous suivre et de partager cet article.