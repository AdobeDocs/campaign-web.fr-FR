---
audience: end-user
title: Plans et programmes
description: Découvrir comment créer et envoyer des plans et des programmes dans Adobe Campaign
exl-id: 0307bcb7-7ab5-4226-bad1-cb7cf10e97fc
TQID: 'https://experienceleague.adobe.com/FSiHCjupRlS0zoI9HPdcU--Y2PZot5fQOzWICwmV-oQ'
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
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '666'
ht-degree: 94%
---
# Plans et programmes {#plan-and-programs}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer et configurer des plans, ajouter des programmes avec leurs propres paramètres et associer des campagnes nouvelles ou existantes à un programme, afin d’organiser votre travail marketing selon une hiérarchie claire.

>[!ENDSHADEBOX]

Adobe Campaign permet de configurer la hiérarchie des dossiers des plans marketing et des programmes.

Pour mieux organiser ces composants, Adobe recommande la hiérarchie suivante : Plan `>` Programmes `>` Campagnes.

* Un **plan** peut contenir plusieurs programmes. Il définit des objectifs stratégiques pour une période spécifique.
* Un **programme** peut contenir d’autres programmes, des campagnes, des workflows et des landing pages.
* Une **campagne** peut contenir des diffusions, des workflows et des landing pages.

## Créer et configurer un plan {#create-plan}

Pour créer un plan, créez un dossier avec le type de dossier **[!UICONTROL Plan]**. [En savoir plus sur la création d’un dossier](../get-started/work-with-folders.md)

![Capture d’écran montrant la création d’un dossier de plan](assets/plan_create.png){zoomable="yes"}

Accédez aux **[!UICONTROL Paramètres de dossier]** de votre plan pour le gérer.

![Capture d’écran montrant les paramètres de dossier d’un plan](assets/plan_settings.png){zoomable="yes"}

Définissez des **[!UICONTROL Options personnalisées]** et la date de planification de votre plan.

![Capture d’écran montrant les options personnalisées d’un plan](assets/plan_options.png){zoomable="yes"}

Pour gérer les **[!UICONTROL Options personnalisées]**, procédez comme suit :

1. Accédez aux **[!UICONTROL Schémas]**.
1. Choisissez les schémas **[!UICONTROL Modifiables]** dans les filtres.
1. Cliquez sur le schéma.

![Capture d’écran montrant la modification des détails personnalisés d’un plan](assets/plan_edit.png){zoomable="yes"}

1. Cliquez sur le bouton **[!UICONTROL Édition d’écran]**.

   ![](assets/plan_edit2.png){zoomable="yes"}

Configurez les options personnalisées :

![Capture d’écran affichant la configuration des champs personnalisés d’un plan](assets/plan_customfields.png){zoomable="yes"}

## Créer et configurer un programme {#create-program}

Les programmes sont disponibles à partir du menu de navigation de gauche, comme les vues de listes pour les campagnes, les diffusions et les workflows. L’entrée **[!UICONTROL Programmes]** vous permet de créer un programme au sein d’un programme existant, et non d’un plan.

Pour créer votre premier programme de niveau supérieur dans un plan, accédez à votre plan dans l’Explorateur (voir cette [section](#create-plan)), et créez un dossier avec le type de dossier **[!UICONTROL Programme]**. [En savoir plus sur la création d’un dossier](../get-started/work-with-folders.md).

Pour créer un programme au sein d’un programme existant, procédez comme suit :

1. Accédez à l’entrée **[!UICONTROL Programmes]** dans le menu de navigation de gauche. Cette vue répertorie tous vos programmes et vous permet de rechercher et de filtrer. Cliquer sur un programme l’ouvre dans la vue de l’explorateur.

   ![Capture d’écran affichant la vue de liste des programmes](assets/program_view.png){zoomable="yes"}

1. Cliquez sur **[!UICONTROL Créer un programme]** et configurez les options suivantes :

   ![Capture d’écran affichant l’écran Créer un programme](assets/program_create.png){zoomable="yes"}

   * Saisissez un **[!UICONTROL Libellé]**.
   * Sélectionnez le programme existant à utiliser comme **[!UICONTROL dossier parent]**.
   * Vous pouvez éventuellement définir une **[!UICONTROL Période]** dans la section **[!UICONTROL Planning]**.

   >[!TIP]
   >
   >Si vous créez un programme à partir de la vue de l’explorateur, le dossier parent est automatiquement défini sur le programme actuel.

1. Cliquez à nouveau sur **[!UICONTROL Créer un programme]** pour enregistrer les modifications et créer le programme. Le programme s’affiche alors dans la vue de l’explorateur. Vous pouvez le renommer, le supprimer et accéder à ses paramètres, comme pour tout autre dossier. Vous pouvez également créer des sous-programmes dans ce programme.

   ![Capture d’écran affichant le programme dans la vue de l’explorateur](assets/program_explorer.png){zoomable="yes"}

Les options personnalisées d’un programme sont configurées de la même manière que pour un plan. Voir [Créer et configurer un plan](#create-plan).

## Comment lier une campagne à un programme

Vous pouvez lier une campagne à un programme de deux manières différentes :

### Méthode 1 : vous disposez déjà d’un programme et souhaitez créer une campagne qui lui est liée.

Pour lier une nouvelle campagne à votre programme, créez directement la campagne dans le programme.

Les paramètres **[!UICONTROL Dossier]** seront automatiquement renseignés avec le chemin d’accès à votre programme.

![Capture d’écran affichant les paramètres du dossier pour une campagne liée à un programme](assets/program_campaign_folder.png){zoomable="yes"}

### Méthode 2 : vous avez déjà une campagne existante et souhaitez la lier à un programme existant.

Cliquez sur le bouton **[!UICONTROL Paramètres]** de la campagne que vous souhaitez lier à votre programme.

![Capture d’écran montrant le bouton des paramètres d’une campagne](assets/campaign_settings.png){zoomable="yes"}

Dans ses **[!UICONTROL Propriétés]**, cliquez sur l’icône **[!UICONTROL Dossier]** dans les paramètres **[!UICONTROL Dossier]** pour choisir votre dossier **[!UICONTROL Programme]**.

![Capture d’écran montrant la sélection du dossier pour lier une campagne à un programme](assets/campaign_folder.png){zoomable="yes"}

Sélectionnez votre dossier **[!UICONTROL Programme]** et cliquez sur le bouton **[!UICONTROL Confirmer]**, puis sur le bouton **[!UICONTROL Enregistrer et fermer]**.

![Capture d’écran montrant une campagne liée à un programme](assets/campaign_linked.png){zoomable="yes"}

Votre campagne est maintenant répertoriée dans votre programme :

![Capture d’écran montrant une campagne répertoriée dans un programme](assets/campaign_in_program.png){zoomable="yes"}