---
title: "Le consentement explicite PSTN couvre Copilot dans Teams"
meta_title: ""
description: ""
date: 2026-12-22T10:00:00-05:00
image: "/images/blog/teams/teams_copilot_explicit_consent_pstn_participants_thumbnail.png"
categories: ["Teams"]
author: "Maxime Hiez"
tags: ["Téléphonie", "Enregistrement", "Transcription", "Roadmap", "IA"]
draft: false
---
---

##### Introduction
Un participant qui rejoint une réunion *Microsoft Teams* par téléphone entend déjà une invite lorsque l'enregistrement ou la transcription démarre, si le consentement explicite est exigé. L'annonce *MC1593027* étend ce mécanisme à *Copilot* pour les participants joints par le réseau téléphonique commuté (RTC, *PSTN*), en réunion comme en appel en tête-à-tête. Une seule invite couvrira l'enregistrement, la transcription et Copilot. Le déploiement doit commencer à la mi-Janvier 2027 et se terminer à la fin Janvier 2027 dans le cloud *Worldwide* ; l'élément de roadmap *582700* est en développement. Rien n'est encore en cours de déploiement.

Voir l'article sur le consentement à l'enregistrement des appels PSTN [ICI](https://maxime.hiez.ca/blog/2026-10-30-teams-pstn-recording-transcription-consent).

---

##### Ce qui change pour le participant PSTN
Le participant appuie sur 1 pour consentir et parler, ou sur 2 pour refuser et rester en sourdine. Cette décision unique vaut pour l'enregistrement, la transcription et Copilot : il n'est pas sollicité de nouveau lorsqu'une autre fonctionnalité démarre plus tard dans la même réunion ou le même appel.

Les touches restent celles de l'audioconférence d'aujourd'hui :
- <u>1</u> : Donner son consentement et réactiver son micro
- <u>2</u> : Refuser et rester en sourdine
- <u>*6</u> : Réactiver son micro, avec une invite de consentement
- <u>*5</u> : Lever la main

<br/>
Dans une réunion où une politique coupe le micro de chacun à l'arrivée, le participant doit d'abord lever la main avec *5 avant de redonner son consentement.

---

##### Ce que l'administrateur contrôle
Aucune action n'est requise : l'expérience de consentement s'applique automatiquement lorsque la politique de consentement explicite concernée est activée. Aucun nouveau réglage n'apparaît ; le réglage existant reste celui de la politique de réunion, *Require participant agreement for recording and transcription* dans le *Microsoft Teams Admin Center*, soit le paramètre *ExplicitRecordingConsent* de *Set-CsTeamsMeetingPolicy*. Il est désactivé par défaut. Pour les appels en tête-à-tête, le même paramètre existe dans la politique d'appel, avec *New-CsTeamsCallingPolicy*.

La conséquence concerne les tenants où ce réglage est déjà activé : leurs participants PSTN seront invités à consentir aussi pour Copilot, sans autre intervention, et celui qui refuse restera en sourdine.

Le choix de chaque participant est consigné dans le journal d'audit de *Microsoft Purview*, avec le filtre *Added information about meeting participants* pour les réunions et *Added information about call participants* pour les appels.

---

##### Calendrier et périmètre
L'élément de roadmap 582700 est en développement, avec une disponibilité générale prévue en Janvier 2027. Selon *MC1593027*, le déploiement commence aussi à la mi-Janvier 2027 dans les clouds *GCC*, *GCC High* et *DoD*, et doit se terminer à la mi-Février 2027. Il couvre les clouds *Worldwide (Standard Multi-Tenant)*, *GCC*, *GCC High* et *DoD*, et porte les étiquettes de plateforme *Android* et *iOS*. *MC1593027* précise que le changement ne concerne que les participants PSTN et ne modifie pas l'expérience du client Teams ; les étiquettes de plateforme *Android* et *iOS* de la roadmap restent donc sans explication.

---

##### Licences et limites
L'annonce ne mentionne aucune licence pour le consentement lui-même. Copilot dans les appels, lui, exige une licence complémentaire *Microsoft Copilot* ; 

Le consentement explicite n'est pas pris en charge pour les appels des files d'attente (*Call Queues*).

---

##### Conclusion
Le changement ne demande aucune configuration, ce qui le rend facile à manquer : une organisation qui exige déjà le consentement explicite verra ses interlocuteurs PSTN invités à accepter Copilot dès la mi-Janvier 2027. D'ici là, il vaut la peine de recenser les politiques de réunion et d'appel où le réglage est activé, de prévenir les équipes qui reçoivent des appelants externes et de mettre à jour la documentation destinée au support. Reste à vérifier, à l'approche du déploiement, les clouds et la raison des étiquettes *Android* et *iOS* de la roadmap.

---

##### Sources
[Microsoft 365 Roadmap - ID 582700](https://www.microsoft.com/fr-ca/microsoft-365/roadmap?id=582700)

[Microsoft Learn - Gérer le contrat de participant pour l'enregistrement et la transcription](https://learn.microsoft.com/fr-ca/microsoftteams/participant-agreement-recording-transcription)

[Microsoft Learn - Configurer l'enregistrement, la transcription et les sous-titres des appels dans Teams](https://learn.microsoft.com/fr-ca/microsoftteams/call-recording-transcription-captions)

[Microsoft Learn - Consentement explicite pour l'enregistrement et la transcription pour l'audioconférence](https://learn.microsoft.com/fr-ca/microsoftteams/conferencing-recording-consent)

[Microsoft Learn - Gérer les appels de Microsoft Copilot dans Teams](https://learn.microsoft.com/fr-ca/microsoftteams/copilot-teams-calling-transcription)

---


Avez-vous apprécié cet article ? Vous avez des questions, commentaires ou suggestions, n'hésitez pas à m'envoyer un message depuis le formulaire de contact.

N'oubliez pas de nous suivre et de partager cet article.