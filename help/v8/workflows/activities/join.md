---
audience: end-user
title: Utiliser l’activité de workflow Jointure
description: Découvrez comment utiliser l’activité de workflow Jointure.
exl-id: 2470e5fa-5596-4441-b9b9-7e8b5d1d53aa
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '463'
ht-degree: 88%
---
# Jointure {#join}

>[!CONTEXTUALHELP]
>id="acw_orchestration_and-join"
>title="Activité AND-join"
>abstract="L’activité **Rendez-vous** vous permet de synchroniser plusieurs branches d’exécution d’un workflow. Elle est déclenchée une fois toutes les activités précédentes terminées. Cela permet de s’assurer que certaines activités sont terminées avant de continuer à exécuter le workflow."

>[!CONTEXTUALHELP]
>id="acw_orchestration_join"
>title="Activité de jointure"
>abstract="L’activité **Jointure** permet de fusionner plusieurs transitions entrantes. Choisissez de continuer lorsque toutes les transitions entrantes sont terminées (ET) ou lorsqu’une transition entrante est terminée (OU)."

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment synchroniser les branches de workflow avec Joindre, choisir si AND ou OR évalue les transitions entrantes et suivez un exemple de diffusion qui contrôle à quel moment les notifications push sont envoyées, de sorte que les branches convergent comme prévu.

>[!ENDSHADEBOX]

L’activité **Joindre** est une activité **Contrôle de flux**. Elle synchronise plusieurs branches d’exécution d’un workflow.
Vous pouvez choisir le mode d’évaluation des transitions entrantes :

* **ET** : se poursuit uniquement après l’activation de toutes les transitions entrantes sélectionnées.
* **OU** : se poursuit dès qu’une transition entrante sélectionnée est activée.

Lorsque **ET** est sélectionné, cette activité ne déclenche sa transition sortante qu’une fois toutes les transitions entrantes activées. En d’autres termes, elle s’active une fois toutes les activités précédentes terminées. Cela permet de s’assurer que certaines activités sont terminées avant de continuer à exécuter le workflow.

Lorsque **OU** est sélectionné, l’exécution se poursuit dès que l’une des transitions entrantes sélectionnées est activée. Elle n’attend pas chaque branche.

## Configurer l’activité Jointure {#join-configuration}

>[!CONTEXTUALHELP]
>id="acw_orchestration_and-join_merging"
>title="Options de fusion"
>abstract="Sélectionnez les activités auxquelles vous souhaitez adhérer. Dans l’**Ensemble principal**, choisissez la population de transition entrante à conserver."

Pour configurer l’activité **Jointure**, procédez comme suit :

1. Ajoutez plusieurs activités telles que des activités de canal afin de former au moins deux branches d’exécution différentes. Vous pouvez utiliser un **Branchement** ou ajouter une branche distincte à l’aide du bouton de la barre d’outils **Ajouter une branche** (+). Voir [Orchestrer les activités](../orchestrate-activities.md#toolbar).

   ![Copie d’écran montrant deux branches.](../assets/workflow-join.png)

1. Ajoutez une activité **Jointure** à l’une des branches.

   ![Copie d’écran affichant l’activité Jointure ajoutée.](../assets/workflow-join2.png)

1. Dans les options de jointure, choisissez **ET** ou **OU** et cliquez sur **Continuer**.
1. Dans les **Options de fusion**, cochez les activités précédentes à joindre.
1. Dans l’**Ensemble principal**, choisissez la population de transition entrante à conserver. La transition sortante ne peut contenir que l’une des populations de la transition entrante.

   >[!NOTE]
   >
   >Le champ **Ensemble principal** n’est disponible que pour l’option de jointure **ET**.

   ![Copie d’écran affichant la jointure configurée.](../assets/workflow-join3.png)

## Exemple {#join-example}

L’exemple ci-après montre deux branches d’un workflow avec une diffusion e-mail et SMS. L’activité **Jointure**, définie sur **ET**, se déclenche lorsque les deux transitions entrantes sont activées. Les notifications push sont envoyées uniquement une fois les deux diffusions terminées. Si vous définissez l’option de jointure sur **OU**, les messages push sont envoyés dès que la première activité de diffusion entrante est terminée.

![Exemple de workflow avec deux branches, affichant la diffusion par e-mail et par SMS suivie de notifications push.](../assets/workflow-join4.png){zoomable="yes"}