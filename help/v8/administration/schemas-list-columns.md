---
title: Configuration des colonnes de listes par défaut
description: Découvrez comment configurer les colonnes affichées par défaut dans les vues Liste.
exl-id: 55513ecd-fc3f-4371-93b0-f2c9d01d4db4
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '283'
ht-degree: 87%
---
# Configurer des colonnes de listes {#list-columns}

>[!CONTEXTUALHELP]
>id="acw_schema_inventory_list_configuration"
>title="Configuration de la liste d’inventaire"
>abstract="Configurez les colonnes affichées par défaut dans les vues de liste. Chaque colonne affiche son libellé et l’attribut correspondant. Ajoutez des filtres personnalisés pour afficher les champs de filtre d’accès rapide dans le volet Filtres de la vue Liste."
>additional-url="https://experienceleague.adobe.com/docs/campaign-web/v8/conf/schemas/schemas-custom-filters.html?lang=fr" text="Ajouter des filtres personnalisés"

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment ouvrir une définition d’écran de schéma modifiable, sélectionner les attributs affichés comme colonnes de liste par défaut et vérifier le résultat dans la liste des profils afin que les utilisateurs voient les données qui comptent le plus.

>[!ENDSHADEBOX]

La section **[!UICONTROL Configuration de la liste d’inventaire]** vous permet de configurer les colonnes affichées par défaut dans les vues Liste. Chaque colonne affiche son libellé et l’attribut correspondant.

Pour plus d’informations sur la définition d’écran et la façon d’y accéder, consultez la section [Accéder à la définition d’écran](schemas-browse-access.md#screen-def).

Pour ajouter de nouvelles colonnes à la liste par défaut, procédez comme suit :

1. Accédez au menu **[!UICONTROL Schémas]** et recherchez les schémas modifiables à l’aide des filtres.

1. Sélectionnez le nom du schéma dans la liste pour l’ouvrir et cliquez sur le bouton **[!UICONTROL Modification d’écran]** dans la vue des détails du schéma pour accéder à la définition d’écran.

1. Cliquez sur l’icône représentant des points de suspension (trois points).
1. Choisissez **[!UICONTROL Sélectionner des colonnes]**.
   ![Configuration de colonnes de liste](assets/schemas-list-columns2.png)

1. Sélectionnez les attributs à afficher dans les vues de liste et confirmez.

   ![Configuration de colonnes de liste](assets/schemas-list-columns.png)

1. Accédez au menu **Profils** pour accéder à la vue Liste des profils. Vous remarquerez que les nouveaux onglets s’affichent. Vous pouvez ajouter d’autres colonnes si nécessaire.

   ![Configuration de colonnes de liste](assets/schemas-list-columns3.png)

>[!NOTE]
>
>Vous pouvez également ajouter des champs de filtre d’accès rapide dans le volet Filtres de la vue Liste. Pour plus d’informations, consultez [Ajouter des filtres personnalisés](schemas-custom-filters.md).
