---
title: Branding
description: Découvrir comment attribuer votre marque
audience: administration
context-tags: branding,overview;branding,main
role: Admin
level: Experienced
exl-id: 8f6a5255-0245-497b-880f-d91ea82ee19e
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '701'
ht-degree: 95%
---
# Attribuer votre marque {#branding-assign}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment lier une marque à un modèle de diffusion, affecter une marque à une diffusion individuelle et vérifier l’identité graphique des messages transactionnels afin que vos messages utilisent les données de marque configurées.

>[!ENDSHADEBOX]

## Associer une marque à un modèle {#linking-a-brand-to-a-template}

Pour utiliser les paramètres définis pour une marque, elle doit être liée à un modèle de diffusion. Pour ce faire, vous devez créer ou modifier un modèle.

Votre modèle sera lié à la marque. Dans l’éditeur d’e-mail, les éléments comme l’**adresse e-mail de l’expéditeur ou de l’expéditrice par défaut**, le **nom de l’expéditeur ou de l’expéditrice par défaut** ou le **logo** utiliseront les données paramétrées de la marque.

>[!BEGINTABS]

>[!TAB Adobe Campaign Web]

Pour créer un modèle de diffusion, vous pouvez dupliquer un modèle intégré, convertir une diffusion existante en modèle ou créer un modèle de diffusion à partir de zéro. [En savoir plus](../../msg/delivery-template.md)

Une fois votre modèle créé, vous pouvez le lier à une marque. Pour cela :

1. Accédez à l’onglet **[!UICONTROL Modèles]** dans le menu de gauche **[!UICONTROL Diffusions]**, puis sélectionnez un modèle de diffusion.

   ![](assets/branding_assign_web_1.png)

1. Cliquez sur **[!UICONTROL Paramètres]**.

   ![](assets/branding_assign_web_2.png)

1. Dans l’onglet **[!UICONTROL Diffusion]**, accédez au champ **[!UICONTROL Branding]** et sélectionnez la marque que vous souhaitez lier au modèle.

   ![](assets/branding_assign_web_3.png)

1. Validez votre sélection et enregistrez votre modèle.

Vous pouvez maintenant utiliser ce modèle pour envoyer vos diffusions.

>[!TAB Adobe Campaign V8]

Pour créer un modèle de diffusion, vous pouvez dupliquer un modèle intégré, convertir une diffusion existante en modèle ou créer un modèle de diffusion à partir de zéro. [En savoir plus](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/send/create-templates.html?lang=fr)

Une fois votre modèle créé, vous pouvez le lier à une marque. Pour cela :

1. Accédez à **[!UICONTROL Ressources]** `>` **[!UICONTROL Modèles]** `>` **[!UICONTROL Modèles de diffusion]** dans l’explorateur Adobe Campaign.

1. Sélectionnez un modèle de diffusion ou dupliquez un modèle existant.

   ![](assets/branding_assign_V8_1.png)

1. Accédez aux **[!UICONTROL Propriétés]** du modèle de diffusion sélectionné.

   ![](assets/branding_assign_V8_2.png)

1. Dans l’onglet **[!UICONTROL Général]**, sélectionnez votre marque dans le menu déroulant **[!UICONTROL Branding]**.

   ![](assets/branding_assign_V8_3.png)

1. Une fois la configuration effectuée, sélectionnez **OK**.

Vous pouvez maintenant utiliser ce modèle pour envoyer vos diffusions.

>[!ENDTABS]

## Attribuer une marque à votre diffusion {#assigning-a-brand-to-an-email}

>[!BEGINTABS]

>[!TAB Adobe Campaign Web]

Pour créer une diffusion autonome, procédez comme suit.

1. Accédez au menu **[!UICONTROL Diffusions]** dans le rail de gauche, puis cliquez sur le bouton **[!UICONTROL Créer une diffusion]**.

   ![](assets/branding_assign_web_4.png)

1. Sélectionnez le canal E-mail ou Notification push et choisissez un modèle de diffusion dans la liste.

1. Cliquez sur le bouton **[!UICONTROL Créer une diffusion]** pour confirmer.

1. Sur la page **[!UICONTROL Propriétés]**, cliquez sur **[!UICONTROL Paramètres]**.

   ![](assets/branding_assign_web_5.png)

1. Dans l’onglet **[!UICONTROL Diffusion]**, accédez au champ **[!UICONTROL Branding]**.

   ![](assets/branding_assign_web_6.png)

1. Sélectionnez la marque que vous souhaitez associer au modèle.

   ![](assets/branding_assign_web_7.png)

1. Personnalisez davantage vos diffusions. Pour plus d’informations sur la création d’un e-mail, consultez la section [Créer votre premier e-mail](../../email/create-email.md).

>[!TAB Adobe Campaign V8]

Pour créer une diffusion autonome, procédez comme suit.

1. Pour créer une diffusion, accédez à l’onglet **[!UICONTROL Campagnes]**.

1. Cliquez sur **[!UICONTROL Diffusions]** puis sur le bouton **[!UICONTROL Créer]** au-dessus de la liste des diffusions existantes.

   ![](assets/branding_assign_V8_4.png)

1. Sélectionnez un modèle de diffusion.

1. Accédez aux **[!UICONTROL Propriétés]** du modèle de diffusion sélectionné.

   ![](assets/branding_assign_V8_5.png)

1. Dans l’onglet **[!UICONTROL Général]**, sélectionnez votre marque dans le menu déroulant **[!UICONTROL Branding]**.

   ![](assets/branding_assign_V8_6.png)

1. Une fois la configuration effectuée, sélectionnez **OK**.

1. Personnalisez davantage vos diffusions. Pour plus d’informations sur la création d’un e-mail, consultez la section [Concevoir et envoyer des e-mails](../../email/create-email.md).

1. Vous pouvez également ajouter des informations sur la marque à l’aide des champs de personnalisation. Accédez à **[!UICONTROL Branding]** et sélectionnez les blocs de personnalisation de marque que vous souhaitez insérer (tels que le nom de la marque, l’URL du logo, l’URL du site web, les informations sur l’expéditeur ou l’expéditrice, etc.).

>[!ENDTABS]


## Vérifier le branding associé aux messages transactionnels {#check-branding-transactional}

>[!IMPORTANT]
>
>Cette section s’applique uniquement aux messages transactionnels (Message Center).
>
>Bien que les fonctionnalités transactionnelles soient disponibles dans l’interface d’utilisation d’Adobe Campaign Web, les étapes de vérification ci-dessous doivent être effectuées dans la console cliente Campaign v8 (instance de pilotage).

Les diffusions transactionnelles synchronisées entre les instances d’exécution en temps réel (RT) et l’instance de pilotage ne répliquent pas les propriétés telles que le routage ou le branding. Ces diffusions synchronisées sont générées toutes les semaines à partir du même modèle pour rétablir les indicateurs de diffusion dans l’instance de pilotage.

Pour cette raison, l’instance de pilotage affiche la marque par défaut. Les paramètres de marque et de routage réellement utilisés pendant l’exécution du message sont définis dans le modèle de message transactionnel sur l’instance de pilotage.

Pour vérifier quelle marque a été utilisée pour un message transactionnel :

1. Identifiez le nom interne du modèle transactionnel publié sur l’instance d’exécution en temps réel (par exemple, `TransactionalMessaging4768`).

   ![](assets/branding-transactional.png)

1. Dans l’instance de pilotage, recherchez ce nom interne sous **Modèles de messages transactionnels**.

   ![](assets/branding-transactional2.png)

1. Ouvrez le modèle pour afficher la marque et d’autres propriétés associées.
