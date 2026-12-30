---
audience: end-user
title: Créer des workflows à l’aide d’Adobe Campaign Web
description: Découvrez comment créer des workflows à l’aide d’Adobe Campaign Web.
exl-id: c9c41189-0150-49a4-bdb3-317fe543eb2c
TQID: 'https://experienceleague.adobe.com/82in9AqdvERH39JBxOfB5B6yFjo9dFyVpvTRY3QxUCg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '618'
ht-degree: 92%
---
# Démarrer et surveiller vos workflows {#start-monitor}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment lancer un workflow à partir de sa zone de travail, inspecter les données véhiculées par les transitions et surveiller les indicateurs d’exécution des activités, puis examiner les journaux, les tâches et les commandes d’exécution pour suivre l’exécution de votre workflow.

>[!ENDSHADEBOX]

Une fois que vous avez créé votre workflow et conçu les tâches à effectuer dans la zone de travail, vous pouvez lancer et  son exécution.

## Démarrez le workflow {#start}

Pour démarrer le workflow, accédez au menu **[!UICONTROL Workflows]** ou à la campagne associée, puis cliquez sur le bouton **[!UICONTROL Démarrer]** dans le coin supérieur droit de la zone de travail.

Le workflow ne peut pas démarrer si une activité activée nécessite des données provenant d’une activité désactivée. [En savoir plus](orchestrate-activities.md#manage)

Une fois le workflow en cours d’exécution, chaque activité de la zone de travail est exécutée dans un ordre séquentiel, jusqu’à ce que le workflow soit terminé.

Vous pouvez suivre la progression des profils ciblés en temps réel à l’aide du flux visuel. Vous pouvez ainsi identifier rapidement le statut de chaque activité et le nombre de profils qu’elle contient.

![Représentation visuelle de l’exécution du workflow en cours.](assets/workflow-execution.png){zoomable="yes"}

## Transitions de workflow {#transitions}

Dans les workflows, les données véhiculées d’une activité à l’autre via les transitions sont stockées dans une table de travail temporaire. Ces données peuvent être affichées pour chaque transition. Pour afficher les données, sélectionnez une transition pour ouvrir ses propriétés dans la partie droite de l’écran.

* Cliquez sur **[!UICONTROL Aperçu du schéma]** pour afficher le schéma de la table de travail.
* Cliquez sur **[!UICONTROL Aperçu des résultats]** pour visualiser les données véhiculées dans la transition sélectionnée.

![Exemple de propriétés de transition et de prévisualisation des données.](assets/transition.png){zoomable="yes"}

## Surveiller l’exécution des activités {#activities}

Les indicateurs visuels situés dans le coin supérieur droit de chaque activité vous permettent de vérifier leur statut d’exécution :

| Indicateur visuel | Description |
|------------------|-------------|
| ![](assets/activity-status-pending.png){zoomable="yes"}{width="70%"} | L’activité est en cours d’exécution. |
| ![](assets/activity-status-orange.png){zoomable="yes"}{width="70%"} | L’activité nécessite votre attention. Vous devez, par exemple, confirmer l’envoi d’une diffusion ou prendre une mesure nécessaire. |
| ![](assets/activity-status-red.png){zoomable="yes"}{width="70%"} | L’activité a rencontré une erreur. Pour résoudre ce problème, ouvrez les logs de workflow pour obtenir plus d’informations. |
| ![](assets/activity-status-green.png){zoomable="yes"}{width="70%"} | L’activité a été exécutée correctement. |

## Surveiller les logs et les tâches {#logs-tasks}

La surveillance des logs et des tâches de workflow est une étape essentielle pour analyser vos workflows et vérifier qu’ils s’exécutent correctement. Les logs et les tâches sont accessibles à partir de l’icône **[!UICONTROL Logs]**, située dans la barre d’outils d’actions et dans le volet des propriétés de chaque activité.

Le menu **[!UICONTROL Logs et tâches]** fournit un historique de l’exécution du workflow : il consigne toutes les actions de l’utilisateur ou de l’utilisatrice, ainsi que les erreurs rencontrées. L’historique est conservé pendant la durée indiquée dans les [options d’exécution](workflow-settings.md) du workflow. Pendant cette durée, tous les messages sont conservés, même après un redémarrage du workflow. Si vous ne souhaitez pas conserver les messages d’une exécution précédente, cliquez sur le bouton **[!UICONTROL Purger l’historique]**.

![Exemple d’interface de logs et de tâches de workflow.](assets/workflow-logs.png){zoomable="yes"}

Deux types d’informations sont disponibles :

* L’onglet **[!UICONTROL Log]** affiche l’historique de l’exécution de toutes les activités du workflow. Il répertorie par ordre chronologique les opérations réalisées et les erreurs d’exécution.
* L’onglet **[!UICONTROL Tâches]** permet de voir le séquencement de l’exécution des activités.

Sous les deux onglets, vous pouvez choisir les colonnes à afficher et leur ordre, appliquer des filtres et trouver rapidement des informations à l’aide du champ de recherche.

## Commandes d’exécution du workflow {#execution-commands}

La barre d’actions située dans le coin supérieur droit propose des commandes dédiées à la gestion de l’exécution du workflow. Vous pouvez ainsi :

* **[!UICONTROL Démarrer]** / **[!UICONTROL Reprendre]** l’exécution du workflow. Si le workflow était en pause, il reprend. Sinon, il démarre et les activités initiales sont activées.
* **[!UICONTROL Mettre en pause]** l’exécution du workflow. Le workflow adopte alors le statut En pause. Aucune nouvelle activité n’est activée jusqu’à la prochaine reprise, mais les opérations en cours ne sont pas suspendues.
* **[!UICONTROL Arrêter]** un workflow en cours d’exécution. Le workflow adopte alors le statut Terminé. Les opérations en cours sont interrompues, si possible. Il n’est pas possible de reprendre à l’endroit où le workflow s’est arrêté.