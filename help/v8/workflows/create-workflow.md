---
audience: end-user
title: Créer des workflows à l’aide d’Adobe Campaign Web
description: Découvrez comment créer un workflow avec Adobe Campaign Web.
exl-id: 26e7360e-cce7-4240-bb29-1dc8613f55ca
TQID: 'https://experienceleague.adobe.com/fvzcmlyfvj6XhDjAMl23jjP5hYOEfLF9uWr-XUP3LLU'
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
source-wordcount: '842'
ht-degree: 95%
---
# Créer le workflow {#create-first-workflow}

>[!CONTEXTUALHELP]
>id="acw_campaign_creation_workflow"
>title="Liste des workflows de la campagne"
>abstract="L’onglet **Workflows** dresse la liste des workflows liés à la campagne. Cliquez sur le nom d’un workflow pour le modifier. Utilisez le bouton **Créer un workflow** pour ajouter un nouveau workflow à cette campagne."

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer un workflow autonome ou un workflow de campagne en sélectionnant un modèle et en définissant des propriétés générales, puis en utilisant des modèles de workflow pour réutiliser des paramètres et des activités préconfigurés dans de nouveaux workflows.

>[!ENDSHADEBOX]

Vous pouvez créer des workflows autonomes ou des workflows au sein d’une campagne. La première étape consiste à sélectionner un modèle et à définir ses propriétés générales. Vous pouvez ensuite configurer d’autres paramètres si nécessaire.

Pour ce faire, procédez comme suit :

1. Pour créer un **workflow autonome**, accédez au menu **Workflows**. Pour créer un **Workflow de campagne**, accédez au menu **Campagnes**, puis ouvrez la campagne pour laquelle créer un nouveau workflow.

1. Cliquez sur le bouton **[!UICONTROL Créer un workflow]** dans le coin supérieur droit de l’écran.

   ![Capture d’écran montrant le bouton Créer un workflow dans le coin supérieur droit de l’écran.](assets/workflow-create.png){zoomable="yes"}

1. Dans la boîte de dialogue **Propriétés** du workflow, sélectionnez le modèle à utiliser pour créer le workflow (vous pouvez également utiliser le modèle intégré par défaut). [En savoir plus sur les modèles de workflow](#workflow-templates).

1. Saisissez le libellé du workflow. En outre, ajoutez une description à votre workflow, dans le champ dédié de la section **[!UICONTROL Options supplémentaires]** de l’écran.

1. Développez la section **[!UICONTROL Options supplémentaires]** pour configurer des paramètres supplémentaires pour le workflow. Découvrez comment configurer les propriétés du workflow sur [cette page](workflow-settings.md#properties).

   ![Capture d’écran montrant la section Options supplémentaires pour la configuration des paramètres de workflow.](assets/workflow-additional-options.png){zoomable="yes"}

1. Cliquez sur le bouton **[!UICONTROL Créer un workflow]** pour confirmer la création de votre workflow.

Votre workflow est maintenant créé et disponible dans la liste des workflows. Vous pouvez accéder à sa zone de travail visuelle et commencer à ajouter, configurer et orchestrer les tâches qu’il exécutera. [Découvrez comment orchestrer des activités de workflow](orchestrate-activities.md).

## Utiliser des modèles de workflows {#workflow-templates}

>[!CONTEXTUALHELP]
>id="acw_workflow_template_for_campaign"
>title="Les modèles de workflows"
>abstract="Les modèles de workflows contiennent des activités et des paramètres préconfigurés qui peuvent être réutilisés pour créer de nouveaux workflows."

>[!CONTEXTUALHELP]
>id="acw_workflow_template_creation_properties"
>title="Propriétés d&#39;exécution"
>abstract="Les modèles de workflows contiennent des activités et des paramètres préconfigurés qui peuvent être réutilisés pour créer de nouveaux workflows. Dans cet écran, saisissez le libellé du modèle de workflow et paramétrez-le, notamment son nom interne, son dossier et ses dossiers d’exécution, son fuseau horaire et son groupe de supervision."

Les modèles de workflows contiennent des activités et des paramètres préconfigurés qui peuvent être réutilisés pour créer de nouveaux workflows. Sélectionnez le modèle de workflow dans les propriétés du workflow lors de sa création. Un modèle vide est fourni par défaut.

Vous pouvez créer un modèle à partir d’un workflow existant ou à partir de zéro. Les deux méthodes sont présentées ci-dessous.

>[!BEGINTABS]

>[!TAB Créer un modèle à partir d’un workflow existant]

Pour créer un modèle de workflow à partir d’un workflow existant, procédez comme suit :

1. Ouvrez le menu **Workflows** et accédez au workflow à enregistrer en tant que modèle.
1. Cliquez sur les trois points à droite du nom du workflow, puis choisissez **Copier en tant que modèle**.

   ![Capture d’écran montrant l’option Copier en tant que modèle dans le menu du workflow.](assets/wf-copy-as-template.png){zoomable="yes"}

1. Dans la fenêtre contextuelle, confirmez la création du modèle.
1. Dans la zone de travail du modèle de workflow, vérifiez, ajoutez et configurez les activités selon vos besoins.
1. Accédez aux paramètres en cliquant sur le bouton **Paramètres** pour modifier le nom du modèle de workflow, puis saisissez une description.
1. Sélectionnez le **dossier** et le **dossier d’exécution** du modèle. Le dossier correspond à l’emplacement où le modèle de workflow est enregistré. Le dossier d’exécution est le dossier dans lequel les workflows créés à partir de ce modèle sont enregistrés.

   ![Capture d’écran montrant les paramètres de dossier et de dossier d’exécution dans le modèle de workflow.](assets/wf-settings-template.png){zoomable="yes"}

   Les autres propriétés sont communes aux workflows. En savoir plus à ce propos sur [cette page](workflow-settings.md#properties).

1. Enregistrez vos modifications.

Le modèle de workflow est désormais disponible dans la liste des modèles. Vous pouvez créer un workflow à partir de ce modèle. Ce workflow sera préconfiguré avec les activités et paramètres définis dans le modèle.

>[!TAB Créer un modèle à partir de zéro]

Pour créer un modèle de workflow à partir de zéro, procédez comme suit :

1. Ouvrez le menu **Workflows** et accédez à l’onglet **Modèles**. Vous pouvez voir la liste des modèles de workflow disponibles.
1. Cliquez sur le bouton **[!UICONTROL Créer un modèle]** dans le coin supérieur droit de l’écran.
1. Saisissez le libellé et ouvrez les options supplémentaires afin de saisir une description de votre modèle de workflow.
1. Sélectionnez le dossier et le dossier d’exécution du modèle. Le dossier correspond à l’emplacement où le modèle de workflow est enregistré. Le dossier d’exécution est le dossier dans lequel les workflows créés à partir de ce modèle sont enregistrés.

   ![Capture d’écran affichant la création d’un modèle de workflow avec les paramètres du dossier et du dossier d’exécution.](assets/new-wf-template.png){zoomable="yes"}

   Les autres propriétés sont communes aux workflows. En savoir plus à ce propos sur [cette page](workflow-settings.md#properties).

1. Cliquez sur le bouton **Créer** pour confirmer vos paramètres.
1. Dans la zone de travail du modèle de workflow, ajoutez et configurez les activités selon vos besoins.

   ![Capture d’écran affichant la zone de travail du modèle de workflow pour l’ajout et la configuration d’activités.](assets/wf-template-activities.png){zoomable="yes"}

1. Enregistrez vos modifications.

Le modèle de workflow est désormais disponible dans la liste des modèles. Vous pouvez créer un workflow à partir de ce modèle. Ce workflow sera préconfiguré avec les activités et paramètres définis dans le modèle.

>[!ENDTABS]