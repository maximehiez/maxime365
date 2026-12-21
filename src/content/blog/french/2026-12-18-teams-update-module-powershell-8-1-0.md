---
title: "Mise à jour en version 8.1.0 du module PowerShell Teams"
meta_title: ""
description: ""
date: 2026-12-18T10:00:00-05:00
image: "/images/blog/teams/teams_update_module_powershell_8_1_0_thumbnail.png"
categories: ["Teams"]
author: "Maxime Hiez"
tags: ["Module", "Mise à jour", "PowerShell"]
draft: false
---
---

##### Introduction
Microsoft a récemment publié la nouvelle version 8.1.0 du module PowerShell pour Microsoft Teams.

---

##### Installation
Vous pouvez vérifier la version du module installé via la commande PowerShell suivante :
```powershell
Get-InstalledModule -Name "MicrosoftTeams"
```

Vous pouvez installer le module MicrosoftTeams via la commande PowerShell suivante :
```powershell
Install-Module -Name MicrosoftTeams
```

Vous pouvez mettre à jour le module MicrosoftTeams via la commande PowerShell suivante :
```powershell
Update-Module MicrosoftTeams
```

---

##### Quoi de neuf ?
La version 8.1.0 contient les mises à jour suivantes :

- Retrait de l'attribut obsolète *Statistics* de la sortie de l'applet de commande *Get-CsCallQueue*.
- Amélioration du dépannage de la connexion, avec des détails supplémentaires dans la sortie détaillée.
- Ajout des paramètres *FileTypeBlockList* et *FileTypeCustomizationSetting* aux applets de commande *[Get|Set]-CsTeamsMessagingConfiguration*.
- Ajout des paramètres *KnowledgeGenerationMeetingTypes*, *TranscriptionWithMeetingAI* et *MeetingAI* aux applets de commande *[New|Set]-CsTeamsMeetingPolicy*.
- Ajout des paramètres *BrandedDisplayName*, *EnableChatBackground*, *ChatBackgroundImageLightUri*, *ChatBackgroundImageDarkUri*, *ChatBackgroundImageAlignment*, *DisableOriginalReactions* et *EnableMeetingOptionsBrandedReactionsOverride* aux applets de commande *[New|Set]-CsTeamsMeetingBrandingPolicy*.
- Ajout du paramètre *InviteWithReplaces* aux applets de commande *[New|Set]-CsOnlinePSTNGateway*. La valeur configurée est disponible dans la sortie de *Get-CsOnlinePSTNGateway*. Les administrateurs peuvent suivre la prise en charge annoncée par le contrôleur de bordure de session (SBC), toujours activer la prise en charge, ou la désactiver pour les scénarios de transfert d'appel qui utilisent des requêtes SIP INVITE contenant un en-tête Replaces.
- Ajout du paramètre *EnableWorkIQTranscriptAccess* à l'applet de commande *Set-CsTeamsMeetingConfiguration*.
- Publication de l'applet de commande *New-CsPhoneNumberUsageChangeOrder*.

---

##### Conclusion
Allez faire la mise à jour de votre module PowerShell pour Teams pour pouvoir bénéficier des dernières mises à jour et configurations possibles.

---

##### Sources
[Microsoft Learn - Notes de publication](https://learn.microsoft.com/fr-ca/MicrosoftTeams/teams-powershell-release-notes)

[PowerShell Gallery](https://www.powershellgallery.com/packages/MicrosoftTeams/8.1.0)

---


Avez-vous apprécié cet article ? Vous avez des questions, commentaires ou suggestions, n'hésitez pas à m'envoyer un message depuis le formulaire de contact.

N'oubliez pas de nous suivre et de partager cet article.