---
title: "Claude Enterprise prend en charge les étiquettes Purview"
meta_title: ""
description: ""
date: 2026-12-11T10:00:00-05:00
image: "/images/blog/ai/ai_anthropic_purview_sensitivity_labels_thumbnail.png"
categories: ["Anthropic"]
author: "Maxime Hiez"
tags: ["IA", "Claude", "Sécurité", "Sensitivity Labels", "Gouvernance"]
draft: false
---
---

##### Introduction
Quand une organisation branche un assistant IA sur *Microsoft 365*, l'administrateur veut savoir si les fichiers étiquetés resteront hors de portée. Le 9 Décembre 2026, *Anthropic* a annoncé que *Claude Enterprise* prend en charge les étiquettes de confidentialité *Microsoft Purview*, en trois volets : le blocage dans le connecteur Microsoft 365 et les modules complémentaires est en disponibilité générale ; le contrôle des fichiers par *inference hooks* et les identifiants d'étiquettes dans la *Compliance API* sont en bêta.

---

##### Bloquer les fichiers et courriels étiquetés
Le blocage s'applique au connecteur Microsoft 365 et aux modules complémentaires *Claude for Excel*, *PowerPoint*, *Word* et *Outlook*. Il est réservé aux forfaits Enterprise et exclut les organisations avec HIPAA ou FERPA, les déploiements hybrides, les clouds gouvernementaux ou nationaux et la rétention zéro des données.

Rien n'est bloqué tant qu'un propriétaire n'a pas connecté le tenant *Entra* et choisi les étiquettes. Le chemin est *Organization settings*, *Data and privacy*, *Blocked sensitivity labels*, puis *Connect tenant*. Seuls les rôles *Owner* et *Primary Owner* peuvent gérer les étiquettes ; le rôle *Admin* ne le peut pas. La connexion sert uniquement à vérifier les rôles et à lire la liste des étiquettes. Elle exige l'un des rôles Entra suivants : *Global Administrator*, *Privileged Role Administrator*, *Compliance Administrator*, *Compliance Data Administrator*, *Security Administrator* ou *Azure Information Protection Administrator*. La liste compte au plus 48 étiquettes par tenant, toutes les organisations Claude connectées confondues ; un changement atteint le connecteur en général en 30 minutes.

Côté Microsoft, quelques prérequis :
- <u>Co-création</u> : Activée pour les fichiers étiquetés, avec la prise en charge des PDF et des vidéos (MP4)
- <u>Courriels</u> : Placés dans la portée de chaque étiquette à bloquer
- <u>Multi-Geo</u> : *Set-SPOTenant -EnableAIPIntegration $true* dans chaque région géographique

<br/>

Sur un fichier bloqué, Claude reçoit un avis à la place du contenu ; un courriel bloqué est refusé en lecture comme en action. Le blocage ne repose que sur les étiquettes que Microsoft rapporte : un contenu sans étiquette, mal étiqueté ou dont l'étiquette n'est pas encore enregistrée peut passer.

---

##### Ce que le blocage ne couvre pas
L'accès Microsoft 365 des utilisateurs ne change pas : ils ouvrent toujours le contenu directement. Restent aussi hors du périmètre :
- Les téléversements directs dans le clavardage, les *Projects* ou *Cowork*
- Les messages *Teams*, le calendrier, les transcriptions de réunion et les pages *SharePoint*
- Le texte collé, les utilisateurs externes et les comptes Microsoft personnels
- Les politiques *Purview DLP* et *Copilot*, qui ne sont pas évaluées

<br/>

Le connecteur local de *Claude Desktop*, les modules complémentaires sur des plateformes tierces et les serveurs MCP ajoutés localement ne sont pas couverts non plus.

---

##### Contrôler les fichiers avec les inference hooks
Les *inference hooks* appellent un serveur que l'organisation héberge avant que Claude traite une requête ; ils sont en disponibilité générale sur Enterprise. Leur volet de contrôle des fichiers (*File checks*) est en bêta et désactivé par défaut. Les organisations avec un forfait Enterprise compatible HIPAA ne peuvent pas l'utiliser. Le serveur reçoit les métadonnées du fichier, ses étiquettes et l'identifiant du membre ; sur un refus, Anthropic ne stocke pas le fichier et ne le transmet pas à Claude.

Avec *Send file content* désactivé (par défaut), aucun contenu n'est envoyé : seules les étiquettes Purview des fichiers Word, Excel, PowerPoint et PDF sont lues. Une règle lit *file.sensitivity_labels.type*, qui vaut *"found"*, *"unreadable"*, *"not_applicable"* ou *"not_checked"*. L'organisation décide quoi faire de chaque réponse, en particulier de *"unreadable"* et de *"not_checked"*, qu'un utilisateur peut provoquer.

Les réglages demandent le droit *organization:manage* (propriétaires). Le délai de verdict va de 1 à 10 000 ms, et la taille maximale de 1 à 30Mo ; au-delà, le fichier est bloqué, sauf avec l'option *Allow with no check*.

Deux limites. La règle est consultative : quiconque peut modifier un fichier peut changer ou retirer ses étiquettes, elle rattrape des erreurs, pas un membre décidé à la contourner. Et un serveur non mis à jour pour les fichiers répond normalement *allow* aux trames inconnues, donc laisse tout passer. La couverture est aussi partielle : *Claude Code*, Cowork et l'*Files API* sont exclus.

---

##### Les identifiants d'étiquettes dans la Compliance API
Pour la conformité, Anthropic lit les étiquettes des fichiers Word, Excel, PowerPoint et PDF téléversés dans un clavardage ou un projet. Rien n'est à activer. Le champ *purview_sensitivity_labels* apparaît dans les métadonnées de fichier, les messages de clavardage et le fil d'activité. Il contient jusqu'à 16 étiquettes, chacune avec un *label_id* (GUID). Certaines organisations, comme celles en conservation zéro des données ou avec un forfait compatible HIPAA, ne les reçoivent pas.

L'API ne renvoie aucun nom d'étiquette : il faut relier les GUID dans Purview. L'accès demande la portée *read:compliance_user_data* sur une clé d'accès Compliance, pas une clé de l'API d'administration.

L'annonce mentionne aussi le centre de sécurité de Claude (GA) et la visibilité des connecteurs dans l'*Admin API* et la *Compliance API* (bêta).

---

##### Conclusion
Pour un administrateur Microsoft 365, c'est un garde-fou utile, pas une frontière de protection : les utilisateurs gardent leur accès, les téléversements directs échappent au blocage et les règles d'étiquettes peuvent être contournées en modifiant ou en chiffrant le fichier. À faire : connecter le tenant, relever les GUID des étiquettes et de leurs sous-étiquettes, valider les prérequis SharePoint, puis tester avec un fichier étiqueté. Les volets en bêta demandent un test avant toute décision, la disponibilité variant selon l'organisation.

---

##### Sources
[Anthropic - Claude Enterprise prend en charge les étiquettes de confidentialité Microsoft Purview](https://claude.com/fr/resources/articles/microsoft-purview-sensitivity-labels)

[Anthropic - Bloquer les fichiers et les courriels de Claude par étiquette de sensibilité](https://support.claude.com/fr/articles/18549037-block-files-and-email-from-claude-by-sensitivity-label)

[Anthropic - Vérifications de fichiers (bêta)](https://platform.claude.com/docs/fr/manage-claude/inference-hooks-file-checks)

[Anthropic - Configurer les hooks d'inférence](https://platform.claude.com/docs/fr/manage-claude/inference-hooks-configuration)

[Anthropic - Récupérer et supprimer des chats, des fichiers et des projets](https://platform.claude.com/docs/fr/manage-claude/compliance-content-data)

[Parler avec Claude](https://claude.ai)

---


Avez-vous apprécié cet article ? Vous avez des questions, commentaires ou suggestions, n'hésitez pas à m'envoyer un message depuis le formulaire de contact.

N'oubliez pas de nous suivre et de partager cet article.