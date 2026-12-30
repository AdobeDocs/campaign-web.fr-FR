---
audience: end-user
title: Sélectionner une audience existante
description: Découvrez comment sélectionner une audience.
exl-id: 76873315-a2eb-4936-bd10-6759bf603dd0
TQID: 'https://experienceleague.adobe.com/hYjYD7ofgUpXPUk21C-GqC6BFt-RwPNk3fi--s-iG6w'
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
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '416'
ht-degree: 91%
---
# Sélectionner une audience existante {#add-audience}

>[!CONTEXTUALHELP]
>id="acw_deliveries_email_audience_select"
>title="Sélectionner une audience existante"
>abstract="Parcourez la liste pour sélectionner une audience existante. Utilisez l&#39;icône Afficher les filtres pour filtrer la liste ou sélectionnez un dossier spécifique."

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment choisir une audience existante pour une diffusion, affiner la liste avec une sélection de dossiers et des filtres et passer en revue la population cible afin de pouvoir définir qui reçoit votre message.

>[!ENDSHADEBOX]

Cette section explique comment sélectionner une audience existante lors de la définition de la population cible d’une diffusion. Lors de la définition de la cible principale d’une diffusion, vous pouvez également :
* [Créer une audience unique](one-time-audience.md) à l’aide du concepteur de requête.
* [Charger une audience depuis un fichier externe](file-audience.md) (pour les e-mails uniquement).

Les audiences qui peuvent être ciblées dans les diffusions sont accessibles à partir du menu **Audience** sur la gauche. Elles proviennent de plusieurs sources telles que la console cliente, ou encore les workflows d’audience Web Campaign ou Adobe Experience Platform. [En savoir plus sur les audiences](manage-audience.md)

Pour sélectionner une audience existante pour votre message, procédez comme suit :

1. Dans la section **Audience** de l’assistant de création de diffusion, cliquez sur le bouton **[!UICONTROL Sélectionner une audience]**, puis sur **[!UICONTROL Sélectionner une audience]**.

   [Cette capture d’écran présente le bouton **Sélectionner une audience** dans l’assistant de création de diffusion.](assets/create-audience.png){zoomable="yes"}

1. Cet écran affiche toutes les audiences existantes pour le dossier actuel.

   [Cette capture d’écran présente la liste des audiences existantes dans le dossier actif.](assets/create-audience2.png){zoomable="yes"}

   Pour choisir une audience dans Adobe Experience Platform, accédez à `AEP Audiences folder` dans la section de l’écran dédiée aux filtres. [En savoir plus sur les audiences Adobe Experience Platform](manage-audience.md#monitor)

   [Cette capture d’écran présente la section de filtrage avec le dossier Audiences AEP sélectionné.](assets/select-audience-folder.png){zoomable="yes"}

1. La section Filtre permet d’accéder aux options de filtrage afin d’affiner la liste des audiences. Pour ce faire, cliquez sur **Ajouter des règles** pour accéder au concepteur de requête, qui vous permet de créer des filtres avancés pour la liste des audiences. [Découvrir comment utiliser le concepteur de requête](../query/query-modeler-overview.md)

   Par exemple, vous pouvez également définir une règle pour filtrer l’origine des audiences, comme indiqué ci-dessous :

   [Cette capture d’écran présente un filtre appliqué aux audiences en fonction de leur origine.](assets/filter-on-aep-audience.png){zoomable="yes"}

1. Cliquez sur **Confirmer** pour ajouter votre audience comme cible principale de la diffusion. Une fois l’opération terminée, vous pouvez affiner l’audience à l’aide du concepteur de requête en cliquant sur le bouton **Modifier des règles**.

   [Cette capture d’écran présente le bouton **Modifier les règles** qui permet d’affiner l’audience.](assets/refine-audience.png){zoomable="yes"}

1. Vous pouvez également définir une population témoin afin de mesurer l’impact de vos campagnes. La population témoin ne reçoit pas le message. Vous pouvez ainsi comparer le comportement de la population qui a reçu le message avec celui des contacts qui ne l’ont pas reçu. [En savoir plus](control-group.md)