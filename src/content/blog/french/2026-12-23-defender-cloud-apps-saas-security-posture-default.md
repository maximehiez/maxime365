---
title: "Defender for Cloud Apps active SSPM par défaut"
meta_title: ""
description: ""
date: 2026-12-23T10:00:00-05:00
image: "/images/blog/defender/defender_cloud_apps_saas_security_posture_default_thumbnail.png"
categories: ["Defender"]
author: "Maxime Hiez"
tags: ["Sécurité"]
draft: false
---
---

##### Introduction
Les applications SaaS connectées à un tenant portent leurs propres réglages de sécurité, que peu d'équipes passent en revue. *Microsoft Defender for Cloud Apps* active par défaut la gestion de la posture de sécurité SaaS (*SaaS Security Posture Management*, SSPM) pour les connecteurs d'applications qui la prennent en charge, nouveaux comme déjà connectés (*MC1578588*). Le déploiement commence à la mi-Décembre 2026 et doit se terminer fin Janvier 2027. Aucune action n'est requise.

---

##### Ce qui change dans le tenant
Jusqu'ici, les recommandations de sécurité d'un connecteur s'activaient à la main, instance par instance. Le réglage passe désormais à *On* tout seul pour les applications que vous avez déjà connectées et pour celles que vous connecterez ensuite. Une fois activé pour un connecteur, SSPM le reste.

Le message précise qu'une fois SSPM activé pour un connecteur, il le reste, et ne décrit aucune option de désactivation. Learn ne documente que la commande *Turn on Security recommendations*. Désactiver le connecteur lui-même arrête la collecte de ses données (Learn), donc probablement aussi ces recommandations : c'est mon interprétation, la documentation ne le présente pas comme un moyen de sortir de SSPM.

---

##### Où voir les recommandations
Les recommandations apparaissent progressivement dans *Microsoft Secure Score* et dans *Microsoft Security Exposure Management*. Dans Secure Score, l'onglet *Recommended actions* se filtre par produit, et l'onglet *Implementation* d'une recommandation donne les étapes de correction. Ces recommandations suivent les référentiels de Microsoft et peuvent mettre du temps à se mettre à jour.

Pour les clouds gouvernementaux américains (GCC, GCC High et DoD), Exposure Management n'est pas disponible : Secure Score est le point d'entrée.

Le point de départ conseillé est l'initiative *SaaS Security*, dans le portail Defender : *Exposure Management*, *Initiatives*, *SaaS Security*. Elle regroupe 12 métriques qui classent des centaines de recommandations. Ces recommandations alimentent aussi d'autres initiatives, dont *CIS Microsoft 365 Foundations Benchmark*, *Ransomware Protection*, *Identity Security*, *Business Email Compromise* et *Zero Trust*.

---

##### Quelles applications sont concernées
Le message parle de connecteurs pris en charge sans les nommer. D'après le tableau des connecteurs de Learn, SSPM est pris en charge, sans mention Preview, pour *Atlassian*, *Citrix ShareFile*, *DocuSign*, *Dropbox*, *GitHub*, *Google Workspace*, *Microsoft 365*, *Okta*, *ServiceNow*, *Salesforce* et *Zendesk*, et en Preview pour *NetDocuments*, *Workplace by Meta* et *Zoom*. Rien n'indique si les connecteurs en Preview sont inclus dans le changement.

Pour le connecteur *Microsoft 365*, il faut une licence pour chaque service dont vous voulez voir les recommandations : voir celles de *Microsoft Forms* demande une licence qui prend en charge Forms.

---

##### Licences et contrôles
Les licences *Defender for Cloud Apps* de l'organisation restent nécessaires, et l'application doit être connectée. Aucun prix ni aucune nouvelle licence n'est annoncé.

Learn décrit toujours le réglage manuel : dans *Settings*, *Cloud Apps*, *Connected apps*, *App Connectors*, le tiroir d'une instance indique si *Security recommendations* est à *On* ou *Off*. Avec plusieurs instances de la même application, chacune se règle séparément. Si une instance est à *Off*, le menu *...* propose *Turn on Security recommendations*. La page Learn décrit encore ce réglage comme une action manuelle, sans mention du nouveau défaut. Le message n'indique pas si une instance remise à *Off* le reste après le déploiement.

---

##### Conclusion
Le changement ne demande rien, mais il ajoute des recommandations à Secure Score et à Exposure Management sans que vous l'ayez décidé, et sans option de désactivation décrite dans le message. Le vrai travail est de prévoir qui les lit et qui les traite : repérez les connecteurs concernés, ouvrez l'initiative *SaaS Security* et attribuez le suivi avant que les recommandations n'arrivent, entre maintenant et fin Janvier 2027.

---

##### Sources
[Microsoft Learn - What's new for SaaS security in Microsoft Defender](https://learn.microsoft.com/fr-ca/defender-cloud-apps/release-notes)

[Microsoft Learn - SaaS security posture management (SSPM) overview](https://learn.microsoft.com/fr-ca/defender-cloud-apps/posture-overview)

[Microsoft Learn - Connect apps ... SaaS security in Microsoft Defender](https://learn.microsoft.com/fr-ca/defender-cloud-apps/protect-connected-apps)

[Microsoft Learn - Use the SaaS Security Initiative](https://learn.microsoft.com/fr-ca/defender-cloud-apps/saas-security-initiative)

---


Avez-vous apprécié cet article ? Vous avez des questions, commentaires ou suggestions, n'hésitez pas à m'envoyer un message depuis le formulaire de contact.

N'oubliez pas de nous suivre et de partager cet article.