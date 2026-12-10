---
title: "Versions et dernier accès dans Purview en développement"
meta_title: ""
description: ""
date: 2026-12-09T10:00:00-05:00
image: "/images/blog/purview/purview_version_trimming_retention_last_accessed_thumbnail.png"
categories: ["Purview"]
author: "Maxime Hiez"
tags: ["Gouvernance", "Conformité", "eDiscovery"]
draft: false
---
---

##### Introduction
Sur *SharePoint* et *OneDrive*, la rétention protège les fichiers, mais elle fait aussi grossir le stockage : tout ce qui est retenu, versions comprises, reste en place jusqu'à la fin de la période. Deux annonces du *Message Center* touchent à ce problème dans la gestion du cycle de vie des données (*Data Lifecycle Management*) de *Microsoft Purview*. *MC1574655* permet de réduire les versions que la rétention oblige à conserver, et *MC999442* ajoute une rétention fondée sur le dernier accès au fichier. Les deux sont au statut « en développement » sur la feuille de route : la Preview est attendue en Janvier 2027, la disponibilité générale entre Février et Avril 2027.

---

##### Réduire les versions conservées par la rétention
Aujourd'hui, un fichier soumis à une politique de rétention ou à une conservation *eDiscovery* ignore les limites de versions de sa bibliothèque jusqu'à la fin de la rétention ou la levée de la conservation. Un travail de réduction des versions qui rencontre une version retenue y pose une date d'expiration au lieu de la supprimer. Le contenu retenu vit dans la bibliothèque *Preservation Hold*, comptée dans le quota du site, et toutes les versions d'un fichier retenu y sont gardées dans un seul fichier.
*MC1574655* annonce un paramètre rattaché à la politique, qui, une fois activé, permet de réduire les versions que la rétention fait conserver, au lieu de toutes les garder. D'après l'annonce, des cas protégés restent exclus, sans que leur définition soit publiée. L'objectif affiché est de limiter le stockage consommé par les versions retenues tout en gardant la conformité.

Cette fonction n'est pas la réduction des versions qui existe déjà au niveau du tenant. Celle-ci supprime définitivement les versions, sans passer par la corbeille, et la page *Learn* la décrit en Public Preview, avec une licence *SharePoint Advanced Management* ou *Copilot*. Rien n'indique que cette exigence s'applique au nouveau paramètre.

---

##### Une rétention fondée sur le dernier accès
*MC999442*, publiée en Février 2025 et révisée à de nombreuses reprises, la dernière fois le 1er Décembre 2026, annonce la possibilité d'appliquer une politique ou une étiquette de rétention selon le moment où un fichier a été consulté pour la dernière fois par une personne de l'organisation. Selon l'annonce, la fonction serait active par défaut et limitée aux types de fichiers Office, les autres types n'étant pas pris en charge dans cette version. Ces deux points sont à vérifier dans le *Message Center* de votre tenant. Les bénéfices cités sont la suppression des données obsolètes et de meilleures réponses de *Microsoft 365 Copilot*.

Le point de départ de la période de rétention se choisit aujourd'hui parmi la création, la dernière modification (fichiers *SharePoint*, *OneDrive* et groupes *Microsoft 365*), l'étiquetage ou un événement. Avec la modification, chaque changement du fichier remet le compteur à zéro. Le dernier accès n'apparaît pas encore dans la documentation : ce qui compte comme un accès, et si un accès remet le compteur à zéro, n'est pas publié.

Elle se distingue aussi de la politique des fichiers inactifs de *SharePoint Advanced Management*, qui archive les fichiers selon leur dernier accès, mais seulement sur *SharePoint* (pas *OneDrive*), en *PowerShell*, sans lien avec la rétention *Purview*. Ce n'est pas non plus l'action d'archivage des politiques de rétention, qui déplace les fichiers inactifs vers *Microsoft 365 Archive* et demande une licence *Microsoft 365 E5*.

---

##### Calendrier, licences et contrôles
- <u>Réduction des versions</u> : Preview début Janvier 2027, fin prévue mi-Février 2027, puis disponibilité générale de mi-Février à mi-Mars 2027
- <u>Rétention au dernier accès</u> : Preview fin Janvier 2027, fin prévue début Mars 2027, puis disponibilité générale de début Mars à début Avril 2027

Pour la réduction des versions, la date de Preview est celle de la feuille de route (*575284*). Pour la rétention au dernier accès (feuille de route *472030*), le calendrier a encore reculé de deux semaines environ (annonce révisée le 1er Décembre 2026). Les dates de disponibilité générale viennent de la divulgation publique de la feuille de route.

Aucune des deux annonces ne nomme de licence. Pour la rétention en général, le droit d'usage vient de *Microsoft 365 E3* ou *E5* (et équivalents *A* et *G*), de *Business Premium* ou de *Microsoft Purview Suite*, et les périmètres adaptatifs exigent un niveau *E5*. Savoir si le nouveau paramètre de versions demande en plus *SharePoint Advanced Management* ou *Copilot* n'est pas dit.

Côté contrôle, pour la rétention au dernier accès, aucune action n'est requise avant le déploiement et aucun interrupteur ni option de retrait n'est documenté ; Microsoft recommande de revoir la configuration de rétention actuelle et d'avertir les utilisateurs. Pour les versions, l'annonce renvoie à la page *Learn* sur la réduction des versions. La feuille de route ne mentionne que les tenants *Worldwide (Standard Multi-Tenant)*, sans *GCC*, *GCC High* ni *DoD*.

---

##### Conclusion
La réduction des versions répond à un vrai problème de quota, mais elle retire des versions que la rétention protégeait jusque-là. Il faut attendre la page *Learn* pour savoir ce que recouvrent les cas protégés avant d'activer quoi que ce soit. La rétention au dernier accès pose la même question, avec plus d'enjeu : sans définition d'un accès, difficile de prédire quels fichiers seront supprimés. D'ici la Preview, il est utile de mesurer la taille de la bibliothèque *Preservation Hold* des sites les plus volumineux et de recenser les politiques existantes, puis de tester dans un tenant pilote avant tout déploiement large.

---

##### Sources
[Microsoft 365 - Roadmap 575284](https://www.microsoft.com/fr-ca/microsoft-365/roadmap?id=575284)

[Microsoft 365 - Roadmap 472030](https://www.microsoft.com/fr-ca/microsoft-365/roadmap?id=472030)

[Microsoft Learn - Découvrir la rétention pour SharePoint et OneDrive](https://learn.microsoft.com/fr-ca/purview/retention-policies-sharepoint)

[Microsoft Learn - En savoir plus sur les stratégies de rétention et les étiquettes à conserver ou supprimer](https://learn.microsoft.com/fr-ca/purview/retention)

[Microsoft Learn - Configurer les paramètres de rétention Microsoft 365 pour conserver ou supprimer automatiquement du contenu](https://learn.microsoft.com/fr-ca/purview/retention-settings)

[Microsoft Learn - Description du service Microsoft Purview Audit](https://learn.microsoft.com/fr-ca/office365/servicedescriptions/microsoft-365-service-descriptions/microsoft-365-tenantlevel-services-licensing-guidance/microsoft-purview-service-description)

[Microsoft Learn - Limites de l'historique des versions pour la bibliothèque de documents et vue d'ensemble de OneDrive](https://learn.microsoft.com/fr-ca/sharepoint/document-library-version-history-limits)

[Microsoft Learn - Découper les versions existantes](https://learn.microsoft.com/fr-ca/sharepoint/trim-versions)

[Microsoft Learn - Gérer la stratégie des fichiers inactifs avec la gestion avancée de SharePoint](https://learn.microsoft.com/fr-ca/microsoft-365/archive/manage-inactive-files)

---


Avez-vous apprécié cet article ? Vous avez des questions, commentaires ou suggestions, n'hésitez pas à m'envoyer un message depuis le formulaire de contact.

N'oubliez pas de nous suivre et de partager cet article.