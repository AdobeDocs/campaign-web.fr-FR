---
audience: end-user
title: Utiliser les activités de workflows
description: Découvrez les activités de workflows.
exl-id: 6ba3bcfd-84eb-476c-837d-5aa473b820cd
TQID: 'https://experienceleague.adobe.com/Yt-mvqKULJIMshitpuuU03U7Dl2m0DnhWoP8kdBoaUI'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: d1110311-2ca4-442b-be37-088a6db845ee
    internal-label: Data Management activities
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '655'
ht-degree: 94%
---
# À propos des activités de workflows {#workflow-activities}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment effectuer un choix parmi les activités de ciblage pour les opérations d&#39;audience, les activités de gestion des données pour la manipulation des données de population et les activités de contrôle de canal et de flux pour la messagerie, afin de pouvoir choisir le bloc de création approprié pour chaque workflow.

>[!ENDSHADEBOX]

Les activités de workflows sont regroupées en trois catégories. Selon le contexte, les activités disponibles peuvent différer.

Toutes les activités sont présentées dans les sections ci-dessous :

* [Activités de ciblage et de gestion des données](#targeting)
* [Activités de canal](#channel)
* [Activités de contrôle de flux](#flow-control)

![Vue d’ensemble des activités de workflows](../assets/workflow-activities.png)

## Activités de ciblage {#targeting}

Ces activités sont spécifiques au ciblage. Elles permettent de créer une ou plusieurs audiences cibles en définissant une audience, puis en divisant ou en combinant ces audiences à l’aide des opérations d’intersection, d’union ou d’exclusion.

* [Créer une audience](build-audience.md) : définissez votre population cible. Sélectionnez une audience existante ou utilisez le concepteur de requête pour définir votre propre requête. Vous pouvez également configurer les **Données d’enrichissement** (disponible pour les requêtes).
* [Modifier la source de données](change-data-source.md) : modifiez la source de données de la table de travail de votre workflow.
* [Changement de dimension](change-dimension.md) : modifiez la dimension de ciblage lors de la création de votre workflow.
* [Combiner](combine.md) : effectuez une segmentation sur votre population entrante. Utilisez une union, une intersection ou une exclusion.
* [Déduplication](deduplication.md) : supprimez les doublons dans les résultats des activités entrantes.
* [Enrichissement](enrichment.md) : définissez des données supplémentaires à traiter dans votre workflow. Configurez l’activité pour terminer la transition sortante avec des données supplémentaires.
* [Requête incrémentale](incremental-query.md) : interrogez la base de données à des moments planifiés. Chaque fois que cette activité s’exécute, elle exclut les résultats des exécutions précédentes, et ne cible que les nouveaux éléments.
* [Réconciliation](reconciliation.md) : définissez le lien entre les données de la base de données d’Adobe Campaign et les données d’une table de travail, par exemple les données chargées à partir d’un fichier externe.
* [Enregistrer l’audience](save-audience.md) : mettez à jour une audience existante ou créez une nouvelle audience à partir de la population calculée en amont dans un workflow.
* [Partage](split.md) : segmentez la population entrante en plusieurs sous-ensembles.

## Activités de Data Management {#data}

Ces activités sont spécifiques à la manipulation et à l’enrichissement des données de population.

* [Chargement des données (SGBD)](data-loading-rdbms.md) : chargez des données directement depuis une base de données relationnelle externe dans votre workflow.
* [Extraction de fichier](extract-file.md) : exportez des données à partir d’Adobe Campaign vers un autre système sous la forme d’un fichier externe.
* [Chargement de fichier](load-file.md) : utilisez des profils et des données stockés dans un fichier externe.
* [Transfert de fichier](transfer-file.md) : recevez ou envoyez des fichiers, testez la présence de fichiers ou répertoriez les fichiers sur un serveur. Le protocole utilisé peut être soit un protocole serveur à serveur, soit un protocole HTTP.
* [Code JavaScript](javascript-code.md) : exécutez un fragment de code JavaScript dans le contexte d’un workflow.
* [Services d’abonnement](subscription-services.md) : abonnez plusieurs profils à un service ou désabonnez-les de ce service en une seule action.
* [Mise à jour des données](update-data.md) : effectuez des mises à jour en masse des champs de la base de données. Plusieurs options vous permettent de personnaliser la mise à jour des données.

## Activités de canal {#channel}

Adobe Campaign Web vous permet d’automatiser et d’exécuter des campagnes marketing sur plusieurs canaux. Combinez des activités de canal dans la zone de travail afin de créer des workflows cross-canal qui déclenchent des actions en fonction du comportement du client ou de la cliente. Les activités **Canal** suivantes sont disponibles : e-mail, SMS, notifications push Android et iOS. [Découvrez comment configurer une diffusion dans le contexte d’un workflow](channels.md).

## Activités de contrôle de flux {#flow-control}

>[!CONTEXTUALHELP]
>id="acw_orchestration_start"
>title="Activité Fin"
>abstract="L’activité **Début** vous permet de marquer graphiquement le début d’un workflow. Cette activité n’a aucun impact fonctionnel et est donc facultative."

Les activités ci-après sont spécifiques à l’organisation et à l’exécution des workflows. Leur principale tâche est de coordonner les autres activités :

* [Validation](approval.md) : affectez une tâche à un groupe, à un opérateur individuel ou à une opératrice individuelle, et acheminez le workflow en fonction de sa réponse.
* [Signal externe](external-signal.md) : déclenchez l’exécution d’un workflow à partir d’un autre workflow ou d’un appel API.
* [Branchement](fork.md) : créez des transitions sortantes afin de lancer plusieurs activités simultanément.
* [Jointure](join.md) : synchronisez plusieurs branches d’exécution d’un workflow.
* [Planificateur](scheduler.md) : planifiez le moment de démarrage du workflow.
* **Début** et [Fin](end.md) : marquent visuellement le début et la fin d’un workflow. Ces éléments sont facultatifs et n’ont aucun impact fonctionnel.

  >[!NOTE]
  >
  >Notez que l’activité **Début** est automatiquement ajoutée à tous les workflows créés avant la version 26.3. Cette activité n’est pas insérée par défaut dans les nouveaux workflows.

* [Test](test.md) : activez des transitions en fonction de conditions spécifiées.
* [Attente](wait.md) : suspendez temporairement l’exécution d’une partie d’un workflow.