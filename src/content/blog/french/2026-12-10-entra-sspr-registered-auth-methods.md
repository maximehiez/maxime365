---
title: "SSPR Entra limité aux méthodes d'authentification enregistrées"
meta_title: ""
description: ""
date: 2026-12-10T10:00:00-05:00
image: "/images/blog/entra/entra_sspr_registered_auth_methods_thumbnail.png"
categories: ["Entra ID"]
author: "Maxime Hiez"
tags: ["Sécurité", "Mot de passe", "SSPR"]
draft: false
---
---

##### Introduction
La réinitialisation de mot de passe en libre-service (*SSPR*) de *Microsoft Entra ID* accepte aujourd'hui des numéros de téléphone et des adresses courriel lus dans l'annuaire, même si l'utilisateur ne les a jamais enregistrés comme méthodes d'authentification. Cela va cesser : seules les méthodes explicitement enregistrées seront acceptées. L'annonce du *Message Center* *MC1325414*, publiée le 28 Mai 2026, porte encore dans son titre la date du 9 Novembre 2026, mais cette date est périmée. Le message, mis à jour le 8 Décembre 2026, place l'application et la disponibilité générale en Mars 2027, alors qu'une page de *Microsoft Learn* parle de Février 2027.

---

##### Ce qui change pour les utilisateurs
Jusqu'ici, un utilisateur dont l'annuaire contient un téléphone mobile, un téléphone professionnel ou une autre adresse courriel peut s'en servir pour réinitialiser son mot de passe sans s'être inscrit au service. Les propriétés *mobilePhone*, *businessPhone* et *otherMails* qui n'ont jamais été enregistrées ne fonctionneront plus pour la vérification SSPR. La page de Learn consultée n'est d'ailleurs pas encore alignée : elle affirme toujours, plus bas, que ces valeurs servent immédiatement, même sans inscription.

Un utilisateur sans méthode enregistrée au moment de l'application ne pourra pas terminer une réinitialisation. Il devra enregistrer une méthode ou passer par un administrateur. C'est déjà le comportement lorsqu'un utilisateur n'a pas le nombre minimal de méthodes exigé, un ou deux selon la politique : SSPR affiche alors une page d'erreur.

Environ 86% des vérifications SSPR se font déjà avec des méthodes enregistrées. La grande majorité des utilisateurs ne verra donc rien, mais les autres le découvriront le jour où ils auront oublié leur mot de passe.

---

##### Ce que les administrateurs doivent préparer
Le périmètre couvre tous les utilisateurs, administrateurs compris, dans les tenants où SSPR est activé. Le message cite le cloud public et les clouds américains (*GCC*, *GCC High*, *DoD*), alors que sa ligne de disponibilité générale ne liste que le monde entier, *GCC* et *GCC High*. Il rattache le changement à la *Secure Future Initiative*.

Dans un tenant hybride, les valeurs synchronisées par *Entra Connect* sont concernées au premier chef. Avec le mappage par défaut, *telephoneNumber* alimente le téléphone du bureau et *mobile* le téléphone mobile : ces données ne comptent plus tant que l'utilisateur ne les a pas enregistrées lui-même.

Les actions recommandées :
- Mesurer la couverture dans le *Microsoft Entra Admin Center*, sous *Authentication methods* > *User registration details*
- Vérifier que chaque utilisateur, administrateurs compris, a au moins une méthode enregistrée qui respecte la politique SSPR
- Activer la campagne d'inscription SSPR
- Prévoir un accompagnement du support pour les inscriptions
- Communiquer auprès des utilisateurs et les orienter vers *My Security Info*

<br/>

Les utilisateurs peuvent s'inscrire par *https://aka.ms/ssprsetup* ou depuis *My Security Info*. L'option d'inscription à la connexion (*Require users to register when signing in*) les y invite, avec un intervalle de reconfirmation de 0 à 730 jours. Ni le message ni Learn ne mentionnent d'interrupteur pour conserver l'ancien comportement. C'est une déduction à partir de ce qui est absent des sources, pas une confirmation. Aucune licence n'est indiquée non plus.

---

##### Dates et sources qui divergent
Le contenu mis à jour le 8 Décembre 2026 indique Mars 2027, sans jour précis. La page de Learn annonce Février 2027, sans que sa date de mise à jour soit visible. Il faut donc retenir Février ou Mars 2027 selon la source, et vérifier dans le *Message Center* de son propre tenant. Le texte du *Message Center* ne cite aucun identifiant de feuille de route.

Autre échéance de la même période : les questions de sécurité sont retirées de SSPR en Mars 2027. Ce n'est pas le même changement, mais il touche les mêmes utilisateurs. Le retrait des SMS et appels vocaux fournis par Microsoft est un troisième sujet, avec son propre délai de grâce de 50 jours pour SSPR.

---

##### Conclusion
Le changement est cohérent avec la direction prise par Entra : une réinitialisation de mot de passe ne devrait reposer que sur des méthodes que l'utilisateur a confirmées lui-même. Le report laisse un répit, mais pas une raison d'attendre. D'ici Février ou Mars 2027, il vaut mieux sortir le rapport *User registration details*, repérer les comptes sans méthode (les comptes d'administration en premier) et lancer la campagne d'inscription. Les utilisateurs qui ne s'inscriront pas se retrouveront au support, le jour où le changement s'appliquera.

---

##### Sources
[Microsoft Learn - Préremplir les informations de contact pour la réinitialisation du mot de passe en libre-service](https://learn.microsoft.com/fr-ca/entra/identity/authentication/howto-sspr-authenticationdata)

[Microsoft Learn - Découverte approfondie de la réinitialisation du mot de passe libre-service](https://learn.microsoft.com/fr-ca/entra/identity/authentication/concept-sspr-howitworks)

[Microsoft Learn - Méthode d'authentification par questions de sécurité](https://learn.microsoft.com/fr-ca/entra/identity/authentication/concept-authentication-security-questions)

[Microsoft Learn - Que se passera-t-il lorsque les services SMS et voix fournis par Microsoft cesseront d'être disponibles ?](https://learn.microsoft.com/fr-ca/entra/identity/authentication/concept-sms-voice-retirement-experience)

---


Avez-vous apprécié cet article ? Vous avez des questions, commentaires ou suggestions, n'hésitez pas à m'envoyer un message depuis le formulaire de contact.

N'oubliez pas de nous suivre et de partager cet article.