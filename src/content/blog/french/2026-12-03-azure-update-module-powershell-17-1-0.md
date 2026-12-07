---
title: "Mise à jour en version 17.1.0 du module PowerShell Azure"
meta_title: ""
description: ""
date: 2026-12-03T10:00:00-05:00
image: "/images/blog/azure/azure_update_module_powershell_17_1_0_thumbnail.png"
categories: ["Azure"]
author: "Maxime Hiez"
tags: ["Module", "Mise à jour", "PowerShell"]
draft: false
---
---

##### Introduction
Microsoft a récemment publié la nouvelle version 17.1.0 du module PowerShell pour Microsoft Azure.

---

##### Installation
Vous pouvez vérifier la version du module installé via la commande PowerShell suivante :
```powershell
Get-InstalledModule -Name "Az*"
```

Vous pouvez installer le module Az via la commande PowerShell suivante :
```powershell
Install-Module -Name Az
```

Vous pouvez mettre à jour le module Az via la commande PowerShell suivante :
```powershell
Update-Module Az -Force
```

---

##### Quoi de neuf ?
La version 17.1.0 contient les mises à jour suivantes :

**<u>Az.Aks</u>**
- Correction de *Get-AzAksCluster -Id*, qui ignorait l'abonnement inclus dans l'ID de ressource et utilisait à la place l'abonnement du contexte actuel.
    - L'applet de commande utilise maintenant correctement l'abonnement de l'ID de ressource fourni.
    - Correction du problème [#29928].
<br/><br/>

**<u>Az.Batch</u>**
- Modification de *New-AzBatchApplicationPackage* pour tenter un nettoyage après un échec de téléversement seulement si la version n'existait pas avant la requête de création ou de mise à jour et si la lecture suivante la montre à l'état *Pending* avec le même ETag non vide. Un autre téléversement de la même version peut encore entrer en concurrence avec la suppression.
- Correction de *New-AzBatchComputeNodeUser* et *Set-AzBatchComputeNodeUser*, qui envoyaient l'heure d'expiration 0001-01-01 lorsque *-ExpiryTime* n'était pas spécifié. Elles omettent maintenant *expiryTime* dans ce cas, de sorte que la valeur par défaut du service s'applique.
- Correction de *Get-AzBatchSupportedVirtualMachineSku -MaxResultCount*, qui renvoyait toutes les tailles de machine virtuelle. Elle renvoie maintenant au plus ce nombre.
- Correction de *New-AzBatchPool*, *Set-AzBatchPool*, *New-AzBatchTask* et d'autres applets de commande, qui échouaient avec l'erreur *Object reference not set to an instance of an object* lorsqu'un paramètre d'environnement n'a pas de valeur.
- Correction de *Set-AzBatchPool*, *New-AzBatchTask* et d'autres applets de commande, qui supprimaient la référence d'identité des fichiers de ressources, utilisée par les nœuds pour télécharger les fichiers depuis Azure Storage.
- Correction de *New-AzBatchPool*, *New-AzBatchTask*, *New-AzBatchJob* et d'autres applets de commande, qui envoyaient une liste vide de montages de liaison (*bind mount*), ce qui ne monte aucun dossier dans le conteneur, lorsque *ContainerHostBatchBindMounts* d'un objet *PSTaskContainerSettings* était défini ou modifié après la création de l'objet.
- Début de la migration d'Az.Batch de *Microsoft.Azure.Batch* (Track 1) vers *Azure.Compute.Batch* (Track 2). Aucune applet de commande n'utilise encore le nouveau SDK.
    - Ajout de *Azure.Compute.Batch* 1.0.0 comme dépendance.
    - Ajout d'une conversion qui affiche les erreurs d'*Azure.Compute.Batch* de la même façon que les erreurs actuelles.
    - Ajout d'utilitaires qui conservent le même fonctionnement de *-MaxCount*, *-Select* et *-Expand* avec *Azure.Compute.Batch*.
    - Ajout de contournements pour trois problèmes d'*Azure.Compute.Batch* 1.0.0, en attendant qu'une version plus récente les corrige : les nombres et les tailles envoyés par le service sous forme de nombres, les adresses de serveur de registre et les paramètres d'extension de machine virtuelle qui ne sont pas du texte.
    - Ajout du mappage entre *Azure.Compute.Batch* et les objets PS que plusieurs applets de commande partagent (tâche de démarrage, fichiers de ressources, identité d'utilisateur, paramètres de conteneur, packages d'application, métadonnées).
    - Ajout de la lecture des statistiques en pleine précision : *Azure.Compute.Batch* 1.0.0 ne conserve qu'environ 7 chiffres sur 16 pour certaines valeurs de statistiques.
<br/><br/>

**<u>Az.Network</u>**
- Ajout de la configuration de l'équilibreur de charge pour les NVA gérées dans les hubs et les réseaux virtuels, et pour chaque règle Permanent Internet Ingress.
    - Ajout de *New-AzNetworkVirtualApplianceLoadBalancerConfiguration* et de *-LoadBalancerConfiguration* à la création et à la mise à jour des NVA ainsi qu'aux générateurs de règles d'entrée.
    - Prise en charge des distributions Default, SourceIP et SourceIPProtocol, avec des délais d'inactivité de 4 à 100 minutes.
    - Omettre la configuration lors de la mise à jour d'une NVA réinitialise les paramètres existants à la distribution Default et à un délai de 5 minutes, conformément à la sémantique REST PUT.
- Mise à niveau du SDK Network vers la version d'API *2026-05-01*.
<br/><br/>

**<u>Az.RecoveryServices</u>**
- Mise à jour d'Az.RecoveryServices.SiteRecovery pour utiliser la version d'API *2026-11-01*.
- Ajout de la prise en charge des machines virtuelles confidentielles (Confidential VM, CVM) pour la réplication d'Azure vers Azure, y compris les paramètres de chiffrement par disque et la configuration de l'identité de basculement.
<br/><br/>

**<u>Az.Websites</u>**
- Règles d'analyse CodeQL ignorées.

---

##### Conclusion
Allez faire la mise à jour de votre module PowerShell pour Azure pour pouvoir bénéficier des dernières mises à jour et configurations possibles.

---

##### Sources
[PowerShell Gallery](https://www.powershellgallery.com/packages/Az/17.1.0)

---


Avez-vous apprécié cet article ? Vous avez des questions, commentaires ou suggestions, n'hésitez pas à m'envoyer un message depuis le formulaire de contact.

N'oubliez pas de nous suivre et de partager cet article.