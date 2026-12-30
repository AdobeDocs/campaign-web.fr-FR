---
title: Parcourir les schémas et y accéder
description: Découvrez comment parcourir les schémas et y accéder dans l’interface.
exl-id: deafd171-0a3f-4ba2-8fa4-09661d8cdb3e
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '564'
ht-degree: 79%
---
# Accéder aux schémas et les configurer {#access}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment parcourir les schémas dans Adobe Campaign, inspecter leurs enregistrements de présentation et de base de données, et ouvrir la définition d’écran, afin de personnaliser l’affichage des données de schéma dans l’interface.

>[!ENDSHADEBOX]

Les schémas sont accessibles à partir du menu **[!UICONTROL Administration]** > **[!UICONTROL Schémas]**.

![Écran de liste des schémas affichant les schémas et les filtres disponibles](assets/schemas-list.png)

Depuis cet écran, vous pouvez afficher tous les schémas existants. Des filtres sont disponibles pour aider à affiner la liste, par exemple pour afficher uniquement les schémas modifiables.

Pour ouvrir un schéma, sélectionnez son nom. Une vue de schéma détaillée s’affiche.

![Écran de détails du schéma affichant les propriétés et le contenu du schéma](assets/schema-details.png)

## Vue d’ensemble du schéma {#overview}

L’onglet **[!UICONTROL Vue d’ensemble]** offre une vue générale du schéma :

* La section **[!UICONTROL Propriétés]** affiche des informations clés, telles que le nom du schéma, l’espace de noms et le nom de la table associée.

* La section **[!UICONTROL Définition du schéma]** affiche des détails sur la définition du schéma, comme la clé primaire utilisée pour la réconciliation des données et ses liens avec d’autres tables.

  Cliquez sur le bouton **[!UICONTROL Aperçu du schéma]** pour visualiser les différents champs et liens composant le schéma. Vous pouvez ainsi vérifier la structure complète d’un schéma. Si le schéma a été étendu avec des champs personnalisés, vous pouvez visualiser toutes ses extensions.

* La section **[!UICONTROL Contenu]** affiche le contenu XML du schéma, ce qui vous permet de basculer entre la source et la syntaxe générée.

## Données de schéma {#data}

L’onglet **[!UICONTROL Données]** fournit des informations sur les données du schéma.

![Onglet Données de schéma présentant la structure et les attributs des données](assets/schemas-data.png)

## Personnaliser l’affichage de l’écran {#screen-def}

La définition d’écran vous permet de configurer l’affichage et la modification des champs de schéma dans l’interface. Vous pouvez configurer les colonnes par défaut pour les vues de liste, personnaliser les champs personnalisés qui s’affichent dans les écrans de détail, ajouter des listes de collections pour afficher les données associées et organiser les champs en sections avec des séparateurs et des critères de visibilité.

Pour accéder à la définition d’écran :

1. Accédez au menu **[!UICONTROL Schémas]** et recherchez les schémas modifiables à l’aide des filtres.

   ![Écran de liste des schémas affichant les schémas et les filtres disponibles](assets/schemas-list2.png)

1. Sélectionnez le nom du schéma dans la liste pour l’ouvrir et cliquez sur le bouton **[!UICONTROL Modification d’écran]** dans la vue des détails du schéma pour accéder à la définition d’écran.

   ![Écran de liste des schémas affichant les schémas et les filtres disponibles](assets/schemas-list3.png)

   Les différentes listes vous permettent de réorganiser les éléments à l’aide des icônes de flèche vers le haut et vers le bas ou de les faire glisser et de les déposer. Pour supprimer des éléments, cliquez sur l’icône de la corbeille sur une ligne spécifique ou sélectionnez **[!UICONTROL Tout supprimer]** à partir de l’icône représentant des points de suspension.

   ![Section générale de la définition de l’écran](assets/schemas-general.png)

Dans l’onglet Définition d’écran, vous pouvez :

* [Configurer les colonnes de la liste par défaut](schemas-list-columns.md) : configurez les colonnes affichées par défaut dans les vues Liste.
* [Ajouter des filtres personnalisés](schemas-custom-filters.md) - Ajoutez des champs de filtre d’accès rapide dans le volet Filtres d’une vue Liste.
* [Modifier les champs personnalisés](schemas-custom-fields.md) : configurez les champs personnalisés qui s’affichent dans les écrans de détails et organisez-les en sections.
* [Ajouter des listes de collections](schemas-collection-lists.md) : ajoutez des listes de collections pour afficher les données associées dans les écrans de profil.
* [Actions de contrôle sur les données](schemas-action-data.md) - Restreignez les actions de création, de modification et de suppression des schémas personnalisés.

Pour les schémas qui alimentent une ou plusieurs entrées dans le volet de navigation de gauche, telles que **nms:delivery** ou **xtk:workflow**, la définition d’écran affiche également une section **[!UICONTROL Accès à la navigation latérale]**. Select la case à cocher **[!UICONTROL Supprimer l&#39;accès au menu pour]** correspondant à une entrée de menu pour la masquer du volet de navigation de gauche, pour tous les utilisateurs de l&#39;instance, quels que soient leurs droits d&#39;accès individuels. Certains schémas alimentent plusieurs entrées de menu : par exemple, **nms:delivery** est partagé par les entrées **[!UICONTROL Diffusions]** et **[!UICONTROL Messages transactionnels]**, de sorte qu’une case à cocher s’affiche pour chacune d’elles.
