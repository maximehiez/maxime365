---
title: "Un onglet par ligne dans l'historique d'appels Teams"
meta_title: ""
description: ""
date: 2026-12-07T10:00:00-05:00
image: "/images/blog/teams/teams_calls_new_call_history_multi_line_thumbnail.png"
categories: ["Teams"]
author: "Maxime Hiez"
tags: ["Téléphonie", "Roadmap"]
draft: false
---
---

##### Introduction
Un utilisateur qui porte plusieurs numéros dans *Microsoft Teams* retrouvait jusqu'ici tous ses appels dans un historique unique de l'application *Calls*. Deux annonces du centre de messages changent cela : *MC1484013* ajoute un onglet par ligne pour les utilisateurs multilignes, et *MC1485056* allonge l'historique et regroupe les appels manqués avec leur message vocal. Le déploiement est en cours, mais Microsoft a repoussé la fin de la disponibilité générale à fin Janvier 2027 dans ses mises à jour du 1er Décembre 2026.

---

##### Un onglet par ligne pour les utilisateurs multilignes
Les utilisateurs *Teams Phone* avec appel multiligne (*multi-line calling*) obtiennent un onglet dédié dans l'application Calls pour chaque ligne téléphonique qui leur est attribuée. L'historique des appels, les messages vocaux et les enregistrements apparaissent sous la ligne à laquelle ils se rapportent.

Seuls les utilisateurs pour qui l'appel multiligne est activé et qui ont plusieurs numéros attribués sont touchés. Pour les autres, rien ne change avec cette annonce. Le changement est annoncé pour *Teams* sur Windows et Mac, ainsi que pour Teams sur le web.

Le contexte vient de la page Learn sur le multiligne : un utilisateur peut recevoir jusqu'à 11 numéros (1 principal, 1 privé et jusqu'à 9 alternatifs), et chaque numéro alternatif apparaît déjà comme un onglet distinct dans l'application Calls sur le bureau et le web. Les onglets d'historique prolongent donc cette organisation par ligne.

---

##### Un historique plus long et des appels manqués regroupés
*MC1485056* concerne l'application Calls sur le bureau Windows, Mac et le web, sans restriction aux utilisateurs multilignes mentionnée. L'historique passe de 100 enregistrements à 3 000 enregistrements ou 6 mois, selon la première limite atteinte. Un appel manqué et son message vocal associé sont par ailleurs regroupés dans une seule entrée de l'historique.

Les plateformes citées sont le bureau Windows, Mac et le web. L'annonce ne précise pas si la nouvelle limite s'applique aux appareils Teams Phone ni aux clouds autres que le cloud mondial.

---

##### Calendrier de déploiement
Les deux annonces suivent le même parcours, avec des dates légèrement différentes :
- <u>MC1484013</u> : Targeted Release début Novembre 2026 (initialement début Octobre 2026) ; disponibilité générale (*Worldwide*, *GCC*, *GCC High*, *DoD*) de début Novembre 2026 à fin Janvier 2027 (initialement fin Novembre 2026)
- <u>MC1485056</u> : Targeted Release à la mi-Novembre 2026 ; disponibilité générale (*Worldwide*) de début Novembre 2026 à fin Janvier 2027 (initialement fin Novembre 2026)

<br/>
Les notes de publication de Microsoft Learn listent les onglets multilignes à la date du 18 Novembre 2026. Au 7 Décembre 2026, le déploiement est donc en cours sans être terminé : la disponibilité générale court jusqu'à la fin Janvier 2027. Pour *MC1485056*, seul le cloud mondial est listé en disponibilité générale ; rien ne permet de présumer GCC, GCC High ou DoD.

---

##### Ce que les administrateurs doivent savoir
Aucune action n'est requise, et aucune politique, aucun paramètre du *Microsoft Teams Admin Center* ni aucun paramètre PowerShell n'est décrit pour l'une ou l'autre annonce. Les changements s'activent automatiquement pour les utilisateurs concernés. Aucune des deux annonces ne mentionne de licence ; l'appel multiligne lui-même repose sur Teams Phone.

Ce qui reste utile, c'est la communication : prévenir le support, informer les utilisateurs et mettre à jour la documentation interne. Les messages vocaux et les enregistrements se retrouvent désormais sous chaque onglet de ligne, et un appel manqué n'apparaît plus séparément de son message vocal.

Une réserve sur la documentation : la page Learn sur le multiligne décrit, dans une version consultée, un historique unique pour toutes les lignes et une seule boîte vocale partagée. Cela ne contredit pas forcément l'annonce, qui parle de messages vocaux affichés sous la ligne concernée, mais rien ne confirme des boîtes vocales séparées par ligne. À vérifier dans un tenant avant de former les utilisateurs.

---

##### Conclusion
Pour un utilisateur à plusieurs numéros, un historique rangé par ligne évite de deviner à quel numéro se rapporte un appel manqué, et l'historique de 3 000 enregistrements ou 6 mois s'applique aussi, d'après l'annonce, en dehors du multiligne. Il n'y a rien à configurer, donc rien à préparer sinon le support. Reste à repérer, dans un tenant pilote, ce que la documentation dit de la boîte vocale par rapport à ce que l'interface affiche, puis à surveiller le calendrier : la fin du déploiement a déjà glissé de deux mois.

---

##### Sources
[Microsoft Learn - Notes de publication pour Microsoft Teams](https://learn.microsoft.com/fr-ca/officeupdates/teams-admin)

[Microsoft Learn - Configurer multiligne dans Microsoft Teams](https://learn.microsoft.com/fr-ca/microsoftteams/multi-line)

---


Avez-vous apprécié cet article ? Vous avez des questions, commentaires ou suggestions, n'hésitez pas à m'envoyer un message depuis le formulaire de contact.

N'oubliez pas de nous suivre et de partager cet article.