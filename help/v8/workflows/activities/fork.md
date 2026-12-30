---
audience: end-user
title: Utiliser l’activité de workflow Branchement
description: Découvrez comment utiliser l’activité de workflow Branchement.
exl-id: 5c7ff58b-5504-4b8e-879f-44754b7dcf8a
TQID: 'https://experienceleague.adobe.com/a6KZ9gWNyGRY2D5vYKVJ-MP6WB4H-weR5RZTMbD71vA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '219'
ht-degree: 84%
---
# Branchement {#fork}

>[!CONTEXTUALHELP]
>id="acw_orchestration_fork"
>title="Activité Branchement"
>abstract="L&#39;activité **Branchement** permet de créer des transitions sortantes afin de lancer plusieurs activités en parallèle."

>[!CONTEXTUALHELP]
>id="acw_orchestration_fork_transitions"
>title="Transitions de l’activité Branchement"
>abstract="Par défaut, deux transitions sont créées avec une activité **Branchement**. Cliquez sur le bouton **Ajouter une transition** pour définir une transition sortante supplémentaire, puis renseignez son libellé."

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer des branches de workflow simultanées avec une activité Branchement , ajouter et étiqueter les transitions sortantes, et suivre des exemples d’exécution de requêtes ou d’envoi simultané d’e-mails et de SMS pour exécuter des tâches en parallèle.

>[!ENDSHADEBOX]

L’activité **Branchement** est une activité de **contrôle de flux**. Elle permet de créer des transitions sortantes afin de lancer plusieurs activités simultanément.

Vous pouvez également créer une branche distincte à l’aide du bouton de la barre d’outils **Ajouter une branche** (**+**). Voir [Orchestrer les activités](../orchestrate-activities.md#toolbar).

## Configurer l’activité Branchement {#fork-configuration}

Pour configurer l’activité **Branchement**, procédez comme suit :

![Capture d’écran de la configuration de l’activité Branchement de workflow](../assets/workflow-fork.png)

1. Ajoutez une activité **Branchement** à votre workflow.
1. Cliquez sur **Ajouter une transition** pour ajouter une nouvelle transition sortante. Par défaut, deux transitions sont définies.
1. Ajoutez un Libellé à chaque diffusion.

## Exemple {#fork-example}

Dans l’exemple suivant, deux activités **Branchement** sont utilisées :

* Une avant les deux requêtes, pour les exécuter simultanément.
* Une après l’intersection, pour envoyer simultanément un e-mail et un SMS à la population ciblée.

![Capture d’écran d’exemple de branchement de workflow](../assets/workflow-fork-example.png)
