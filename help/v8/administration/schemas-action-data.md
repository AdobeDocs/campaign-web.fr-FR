---
title: Actions de contrôle sur les données
description: Découvrez comment restreindre les actions de création, de modification et de suppression sur les enregistrements de schéma personnalisé.
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '460'
ht-degree: 91%
---
# Actions de contrôle sur les données {#action-data}

>[!CONTEXTUALHELP]
>id="acw_schema_action_data"
>title="Données d’action"
>abstract="Configurez les actions disponibles dans les écrans des détails et de liste du schéma. Activez l’option **[!UICONTROL Lecture seule]** pour définir l’écran de détails en lecture seule et supprimer les actions de la liste. Activez l’option **[!UICONTROL Ne pas autoriser la suppression]** pour supprimer l’action de suppression des écrans des détails et de liste."

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment restreindre les actions sur les enregistrements de schéma personnalisés en activant [!UICONTROL Lecture seule], en interdisant la suppression ou la duplication et en vérifiant le résultat dans des écrans de liste et de détail, afin que vous puissiez contrôler ce que les utilisateurs peuvent modifier.

>[!ENDSHADEBOX]

La section **[!UICONTROL Données d’action]** vous permet de restreindre les actions disponibles sur les enregistrements d’un schéma personnalisé, quelles que soient les [règles de sécurité](../get-started/work-with-folders.md) configurées sur des dossiers individuels. Cette restriction s’applique au niveau du schéma, dans chaque dossier, pour chaque utilisateur et utilisatrice, y compris les administrateurs et administratrices.

>[!NOTE]
>
>Cette section est uniquement disponible pour les schémas personnalisés.

Pour plus d’informations sur l’écran de définition d’écran et la façon d’y accéder, consultez la section [Accéder à la définition d’écran](schemas-browse-access.md#screen-def).

Pour configurer les données d’action, suivez les étapes ci-dessous :

1. Accédez au menu **[!UICONTROL Schémas]** et recherchez les schémas modifiables à l’aide des filtres.

1. Sélectionnez le nom du schéma dans la liste pour l’ouvrir et cliquez sur le bouton **[!UICONTROL Modification d’écran]** dans la vue des détails du schéma pour accéder à la définition d’écran.

1. Faites défiler jusqu’à la section **[!UICONTROL Données d’action]**, en bas de la définition d’écran.

   ![Section Données d’action dans la définition d’écran](assets/schemas-action-data1.png)

1. Sélectionnez une ou plusieurs des options disponibles :

   * **[!UICONTROL Lecture seule]** : l’écran des détails devient accessible en lecture seule pour l’ensemble des utilisateurs et utilisatrices. Aucune action de création, de duplication, de mise à jour ou de suppression n’est disponible dans la liste, et les actions de suppression et de duplication sont masquées dans l’écran des détails. La sélection de cette option est similaire à la configuration d’une vue : les utilisateurs et utilisatrices peuvent toujours ouvrir des enregistrements et les réutiliser, par exemple lors du ciblage d’une diffusion, mais ne peuvent pas les modifier.

   * **[!UICONTROL Ne pas autoriser la suppression]** : l’action de suppression est supprimée de l’écran des détails et de la liste, dans chaque dossier. D’autres actions, telles que la création, la duplication et la mise à jour, restent disponibles.

   * **[!UICONTROL Ne pas autoriser la duplication]** : l’action de duplication est supprimée de l’écran des détails et de la liste, dans chaque dossier. D’autres actions, telles que la création, la suppression et la mise à jour, restent disponibles.

     >[!NOTE]
     >
     >L’activation de l’option **[!UICONTROL Lecture seule]** couvre automatiquement la suppression et la duplication. De ce fait, les options **[!UICONTROL Ne pas autoriser la suppression]** et **[!UICONTROL Ne pas autoriser la duplication]** sont désactivées lorsque l’option **[!UICONTROL Lecture seule]** est sélectionnée.

1. Cliquez sur **[!UICONTROL Enregistrer]**.

1. Accédez à la liste des enregistrements de ce schéma pour vérifier le résultat.

   Dans cet exemple, la fonctionnalité **[!UICONTROL Lecture seule]** est activée : la liste n’affiche plus les actions de duplication et de suppression.

   ![Rendu en lecture seule sur l’écran de liste](assets/schemas-action-data2.png)

1. Ouvrez un enregistrement pour vérifier l’écran des détails. Ses champs sont affichés, mais il n’est pas possible de les modifier.

   ![Rendu en lecture seule sur l’écran des détails](assets/schemas-action-data3.png)
