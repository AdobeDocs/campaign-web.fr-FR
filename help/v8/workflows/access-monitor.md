---
audience: end-user
title: Créer des workflows à l’aide d’Adobe Campaign Web
description: Découvrez comment créer des workflows à l’aide d’Adobe Campaign Web.
exl-id: 2a9b7e52-2b8b-4293-9b4d-a228ba95bed3
TQID: 'https://experienceleague.adobe.com/Xb9IpNhdTmJ3Ho8r8-cWUhVioaSjvMTnFkfk5zexYOA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '398'
ht-degree: 91%
---
# Accéder et gérer des workflows {#access-monitor}

>[!CONTEXTUALHELP]
>id="acw_targeting_workflow_list"
>title="Workflows"
>abstract="Sur cet écran, vous pouvez accéder à la liste complète des workflows autonomes et de campagne, vérifier leur statut actuel, les dates de dernière/prochaine exécution et créer un nouveau workflow. Rendez-vous sur l’onglet « Modèles » pour accéder aux modèles de workflow disponibles."

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment parcourir les workflows de campagnes et autonomes à partir du menu Workflows , passer en revue leurs statuts d’exécution et ouvrir les modèles de workflows à partir de l’onglet Modèles afin de trouver rapidement ce dont vous avez besoin.

>[!ENDSHADEBOX]

Le menu **[!UICONTROL Workflows]** vous permet d’accéder à la liste complète des workflows. Les **workflows autonomes**, créés à partir de cet écran et les **workflows de campagne**, créés dans une campagne, sont répertoriés dans cette liste.

![Écran Liste des workflows affichant les workflows de campagne et autonomes](assets/workflow-list.png){zoomable="yes"}

Chaque workflow de la liste affiche des informations sur son [statut](#status) en cours, la dernière fois qu’il a été exécuté ou modifié, ainsi que la date et l’heure de la prochaine exécution planifiée.

Personnalisez les colonnes affichées en cliquant sur l’icône **[!UICONTROL Configurer la colonne pour une disposition personnalisée]**, située dans le coin supérieur droit de la liste. Vous pouvez ainsi ajouter des informations supplémentaires à la liste, telles que la dernière activité à avoir rencontré une erreur pour chaque workflow ou la dimension de ciblage appliquée.

Une barre de recherche et des filtres sont également disponibles pour faciliter la recherche dans la liste. Vous pouvez par exemple filtrer les workflows afin de n’afficher que ceux appartenant à une campagne ou ceux traités au cours d’une période spécifique.

Pour dupliquer ou supprimer un workflow, cliquez sur le bouton représentant des points de suspension et sélectionnez **[!UICONTROL Dupliquer]** ou **[!UICONTROL Supprimer]**.

>[!NOTE]
>
>Vous pouvez dupliquer un workflow en cours, mais vous ne pouvez pas le supprimer.

## Statuts des workflows {#status}

Les workflows peuvent adopter plusieurs statuts :

* **[!UICONTROL Brouillon]** : le workflow a été créé et enregistré.
* **[!UICONTROL En cours]** : le workflow est en cours d’exécution.
* **[!UICONTROL Terminé]** : l’exécution du workflow est terminée.
* **[!UICONTROL En pause]** : le workflow a été mis en pause, manuellement ou automatiquement après avoir rencontré une erreur. Si le workflow a été mis en pause en raison d’une erreur, ouvrez-le et consultez les journaux ainsi que les tâches afin d’identifier le problème et de le résoudre. [Découvrez comment surveiller les logs et les tâches.](start-monitor-workflows.md#logs-tasks)

Pour obtenir des informations détaillées sur le démarrage et la surveillance de l’exécution des workflows, consultez [cette page](start-monitor-workflows.md).

## Les modèles de workflows {#templates}

L’onglet **[!UICONTROL Modèles]** répertorie tous les modèles de workflows disponibles.

Les modèles de workflow contiennent des activités préconfigurées et des configurations globales des propriétés qui peuvent être réutilisées pour créer de nouveaux workflows.

Créez des modèles de workflow à partir d’un workflow existant ou à partir de zéro. [Découvrez comment créer des modèles de workflow](create-workflow.md#workflow-templates).