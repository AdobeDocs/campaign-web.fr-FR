---
title: Indicateurs clés de performance
description: Découvrez comment comprendre les indicateurs clés de performance
exl-id: 4b182219-100b-4101-919b-b0b770dd8515
TQID: 'https://experienceleague.adobe.com/rbY9lXMZ1uPMW8shn3-PdoPrdG51a-8rCgY6--pqKos'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '1238'
ht-degree: 97%
---
# Indicateurs clés de performance {#kpis}

>[!CONTEXTUALHELP]
>id="acw_homepage_kpi"
>title="Indicateurs clés de performance"
>abstract="La section **Indicateurs clés de performance** vous permet de vérifier l’efficacité de votre plateforme à travers des KPI communs."

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment utiliser les indicateurs de la page d’accueil pour comprendre les messages diffusés, les ouvertures d’e-mail et les taux de clics, et ajuster la période de création de rapports ou le canal pour examiner les performances de votre plateforme.

>[!ENDSHADEBOX]

<!-- à enlever? -->

>[!CONTEXTUALHELP]
>id="acw_keyindicators_spam"
>title="Indésirables"
>abstract="KPI pour le courrier indésirable"

Accédez à la page d’accueil pour vérifier les indicateurs clés de performances de votre plateforme. Ces indicateurs indiquent le nombre et le pourcentage de messages diffusés, ouverts, mais aussi les clics, les désinscriptions et les taux d’erreur.

Par défaut, les mesures sont calculées pour les diffusions au cours des sept derniers jours. Vous pouvez modifier la période dans la liste déroulante située dans la section supérieure droite de la vignette. Les messages envoyés aux profils de test sont exclus.

Vous pouvez sélectionner le canal à afficher. Par défaut, ces indicateurs reflètent les mesures pour le canal e-mail.

![Capture d’écran affichant la vignette KPI avec les mesures pour le canal e-mail.](assets/kpi.png){zoomable="yes"}

## Message délivré {#ui-delivered-kpi}

>[!CONTEXTUALHELP]
>id="acw_keyindicators_delivered"
>title="Délivrés"
>abstract="Cette mesure indique, pour le canal sélectionné, la somme de tous les messages traités et le pourcentage de messages délivrés par rapport au nombre total de messages envoyés."

Le nombre de messages délivrés reflète votre taux de délivrabilité. Ce taux ne peut jamais être de 100 % pour les raisons suivantes : certaines adresses e-mail ou numéros de téléphone peuvent être erronés, les bloqueurs de spam des fournisseurs de messagerie peuvent rejeter vos messages ou des problèmes de délivrabilité peuvent se produire.

L’indicateur **Délivrés** montre les KPI suivants, pour chaque canal :

* Pourcentage du nombre de messages diffusés par rapport au nombre total de messages envoyés.

* Nombre de messages traités.

Dans Adobe Campaign, la règle pour marquer un message comme « Délivré » est la suivante :

Nombre de messages pour lesquels le champ « adresse de contrôle » est égal à « Non » et dont le statut est égal à « Pris en compte par le prestataire » (pour les SMS) ou « Envoyé » (pour les e-mails) ou « Reçu sur le mobile » (pour les notifications push).

## Total des ouvertures {#ui-open-kpi}

>[!CONTEXTUALHELP]
>id="acw_keyindicators_opens"
>title="Ouvertures"
>abstract="Cette mesure indique, pour le canal sélectionné, le nombre de messages ouverts et le pourcentage de messages ouverts par rapport au nombre total de messages diffusés."

Le nombre d’e-mails ouverts est calculé par le tracking du nombre de fois où un message est ouvert, indépendamment du nombre de personnes destinataires individuelles qui ont ouvert ces messages. Cet indicateur n’est disponible que pour les e-mails.

L’indicateur **Ouvertures** montre les KPI suivants, pour chaque canal :

* Pourcentage du nombre de messages ouverts par rapport au nombre total de messages diffusés.

* Nombre total de messages ouverts, par canal.

Adobe Campaign détecte les messages ouverts lorsque la personne destinataire télécharge les images dans l’e-mail. Les e-mails HTML et Multipart/Alternative incluent une image de 0 pixel, qui vous permet de détecter les messages ouverts. Les messages au format texte ne contenant aucune image, il est impossible de détecter s’ils ont été ouverts ou non. Les valeurs calculées à partir du nombre de messages ouverts sont toujours des estimations, en raison de la marge d’erreur liée à l’affichage des images.

## Taux de clics {#ui-click-kpi}

>[!CONTEXTUALHELP]
>id="acw_keyindicators_clicks"
>title="Clics"
>abstract="Cette mesure indique, pour le canal sélectionné, le nombre de toutes les URL ayant fait l’objet d’un clic dans les messages, ainsi que le pourcentage de clics par rapport au nombre total de messages diffusés."

Ajoutez des URL dans le contenu de votre message pour rediriger les personnes destinataires vers une page spécifique. Le taux de clic publicitaire mesure le nombre et le pourcentage de personnes destinataires ayant cliqué sur un lien dans le message.

L’indicateur **Clics** montre les KPI suivants, pour chaque canal :

* Pourcentage du nombre de clics par rapport au nombre total de messages délivrés.

* Nombre de personnes distinctes ayant cliqué au moins une fois pour une même diffusion. Les liens de désinscription et les liens vers la page miroir de l’email sont exclus.

Ces mesures sont basées sur la table de tracking consolidé (`nms:trackingStats`). Cette table agrégée est utilisée pour des raisons de performances lors de l’affichage des rapports, à la place de la table des logs de tracking des personnes destinataires (`nms:trackingLogRcp`). Elle n’est pas calculée en temps réel. La table est générée quelques minutes après la récupération des logs de tracking.

## Taux d’abonnements {#ui-sub-kpi}

>[!CONTEXTUALHELP]
>id="acw_keyindicators_subscriptions"
>title="Abonnements"
>abstract="Cette mesure indique, pour le canal sélectionné, le nombre total d’abonnements à un service, ainsi que le pourcentage d’abonnements par rapport au nombre total de messages diffusés."

Les personnes destinataires peuvent souscrire aux communications par e-mail et par SMS.

L’indicateur **Abonnements** montre les KPI suivants, pour chaque canal :

* Pourcentage du nombre d’abonnements par rapport au nombre total de messages diffusés.

>[!NOTE]
>
> Les indicateurs clés de performance (KPI) d’abonnement et de désinscription varient en fonction du type de service. Par exemple, les abonnements et désinscriptions aux e-mails englobent tous les services liés aux e-mails, qu’ils proviennent d’actions manuelles ou de formulaires web. Il est important de distinguer cette approche de la mesure de désinscription au niveau de la diffusion, qui effectue le suivi des clics sur les liens de désinscription plutôt que des personnes désabonnées réelles.

## Taux de désinscription {#ui-unsub-kpi}

>[!CONTEXTUALHELP]
>id="acw_keyindicators_unsubscriptions"
>title="Désabonnements"
>abstract="Cette mesure indique, pour le canal sélectionné, le total des désinscriptions à un service, ainsi que le pourcentage de désinscriptions par rapport au nombre total de messages délivrés."

Les personnes destinataires doivent pouvoir se désinscrire des e-mails et des SMS par le biais d’un lien de désinscription dédié dans le contenu de l’email, ou en répondant STOP à un SMS.

L’indicateur **Désinscriptions** montre les KPI suivants, pour chaque canal :

* Pourcentage du nombre de désinscriptions par rapport au nombre total de messages délivrés.

* Nombre total de tous les clics sur un lien de désinscription, soit une catégorie d’URL égale à « opt-out ».

>[!NOTE]
>
> Les indicateurs clés de performance (KPI) d’abonnement et de désinscription varient en fonction du type de service. Par exemple, les abonnements et désinscriptions aux e-mails englobent tous les services liés aux e-mails, qu’ils proviennent d’actions manuelles ou de formulaires web. Il est important de distinguer cette approche de la mesure de désinscription au niveau de la diffusion, qui effectue le suivi des clics sur les liens de désinscription plutôt que des personnes désabonnées réelles.

## Taux d’erreurs {#ui-error-kpi}

>[!CONTEXTUALHELP]
>id="acw_keyindicators_errors"
>title="Erreurs"
>abstract="Nombre total d’erreurs cumulées lors des diffusions et du traitement automatique des rebonds. Le taux associé est le ratio par rapport au nombre de messages à délivrer."

Certains messages envoyés par votre plateforme Adobe Campaign peuvent ne pas arriver à destination. Cela peut se produire lorsque l’adresse de l’utilisateur ou de l’utilisatrice ou le numéro de téléphone contient des fautes de frappe, si la personne destinataire a modifié son adresse e-mail, ou si sa boîte de réception est pleine. Si un message ne peut pas être envoyé à un profil, le serveur distant envoie automatiquement un message d&#39;erreur à Adobe Campaign. Cette erreur est qualifiée pour déterminer si l&#39;adresse e-mail, le numéro de téléphone ou l&#39;appareil doit être mis en quarantaine.

Vérifiez et mettez à jour régulièrement votre base de données et assurez-vous que tous les profils sont actifs et réels. Les erreurs de diffusion peuvent être temporaires ou permanentes (rebonds temporaires ou définitifs), selon la raison pour laquelle le message n’a pas été diffusé.

L’indicateur **Erreurs** montre les KPI suivants, pour chaque canal :

* Pourcentage du nombre d’erreurs, par rapport au nombre total de messages à délivrer.

* Nombre total d’erreurs cumulées lors des diffusions et du traitement automatique des rebonds.

## Message envoyé {#ui-sent-kpi}

<!--DRAFT - This section requires a validation-->

>[!CONTEXTUALHELP]
>id="acw_keyindicators_sent"
>title="Envoyés"
>abstract="Cette mesure indique, pour le canal publipostage direct, la somme de tous les messages envoyés et le pourcentage de messages envoyés au fournisseur, par rapport au nombre total de messages préparés lors de la phase de préparation de la diffusion."

Lors de la phase de préparation, le fichier d’extraction de publipostage direct est généré, mais les informations relatives aux personnes destinataires (les logs de diffusion) ne sont pas mises à jour. L’état d’une diffusion est passé de En attente de diffusion à Envoyé lorsque l’utilisateur ou l’utilisatrice de Campaign confirme l’envoi de la diffusion. La diffusion est alors paramétrée sur Terminé.

Il n’y a jamais 100 % des messages envoyés par rapport au total des messages préparés, car certaines adresses peuvent être manquantes ou incomplètes.

L’indicateur **Envoyé** montre les KPI suivants, pour le canal publipostage direct :

* Pourcentage du nombre de messages envoyés par rapport au nombre total de messages préparés.

* Somme de tous les messages envoyés.