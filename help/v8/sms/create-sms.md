---
audience: end-user
title: Créer une diffusion SMS
description: Découvrez comment créer et envoyer des SMS à l’aide d’Adobe Campaign Web.
exl-id: 54181498-8164-4600-8b3f-20892b77d5d7
TQID: 'https://experienceleague.adobe.com/OoPPDmXtKfikWjcycfkDDBng38EvW6geird8w3BgrL0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '610'
ht-degree: 91%
---
# Créer une diffusion SMS {#create-sms}

>[!CONTEXTUALHELP]
>id="acw_deliveries_sms_properties"
>title="Propriétés de la diffusion SMS"
>abstract="Les propriétés sont les paramètres de diffusion courants qui vous permettent de nommer et de classer votre diffusion. Si votre diffusion utilise un schéma étendu, des champs d’options personnalisées spécifiques sont disponibles."

>[!CONTEXTUALHELP]
>id="acw_deliveries_sms_audience"
>title="Définir l’audience du SMS"
>abstract="Créez une audience ou sélectionnez-en une existante en cliquant sur le bouton **Sélectionner une audience**. Si nécessaire, ajoutez une population témoin pour mesurer l’impact de votre diffusion."
>additional-url="https://experienceleague.adobe.com/docs/campaign-web/v8/audiences/target-audiences/control-group.html?lang=fr" text="Définir une population témoin"

>[!CONTEXTUALHELP]
>id="acw_deliveries_sms_template_selection"
>title="Sélection du modèle de SMS"
>abstract="Sélectionnez un modèle prédéfini pour démarrer votre diffusion par SMS. Les modèles de diffusion vous permettent de réutiliser du contenu et des paramètres personnalisés dans vos campagnes et diffusions."
>additional-url="https://experienceleague.adobe.com/docs/campaign-web/v8/msg/delivery-template.html?lang=fr" text="Utiliser des modèles de diffusion"

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer une diffusion SMS autonome en choisissant un modèle, en saisissant ses propriétés et en sélectionnant une audience avec une population témoin facultative, afin de pouvoir mesurer l’impact de votre diffusion.

>[!ENDSHADEBOX]

Vous pouvez créer une diffusion SMS autonome ou créer un SMS dans le cadre d’un workflow de campagne. Les étapes ci-dessous expliquent la procédure d’une diffusion SMS autonome (ponctuelle). Si vous travaillez dans le contexte d’un workflow de campagne, les étapes de création sont expliquées dans [cette section](../workflows/activities/channels.md#create-a-delivery-in-a-workflow).

Pour créer une diffusion SMS autonome, procédez comme suit :

1. Accédez au menu **[!UICONTROL Diffusions]** dans le rail de gauche, puis cliquez sur le bouton **[!UICONTROL Créer une diffusion]**.

1. Sous la section **[!UICONTROL Canal]**, choisissez SMS comme canal et sélectionnez un modèle. [En savoir plus sur les modèles](../msg/delivery-template.md)

1. Cliquez sur le bouton **[!UICONTROL Créer une diffusion]** pour confirmer.

   ![Capture d’écran affichant le bouton Créer une diffusion et la sélection du canal SMS](assets/sms_create_1.png){zoomable="yes"}

1. Saisissez un **[!UICONTROL libellé]** pour la diffusion et accédez au menu déroulant **[!UICONTROL Options supplémentaires]**. Si votre diffusion utilise un schéma étendu, des champs d’**options personnalisées** spécifiques sont disponibles.

   +++Configurez les paramètres suivants en fonction de vos besoins.
   * **[!UICONTROL Nom interne]** : attribuez un identifiant unique à la diffusion.
   * **[!UICONTROL Dossier]** : stockez la diffusion dans un dossier spécifique.
   * **[!UICONTROL Code de diffusion]** : organisez vos diffusions à l’aide de votre propre convention de nommage.
   * **[!UICONTROL Description]** : spécifiez une description pour la diffusion.
   * **[!UICONTROL Nature]** : indiquez la nature de la diffusion à des fins de classification.
   +++

1. Cliquez sur le bouton **[!UICONTROL Sélectionner une audience]** pour cibler une audience existante ou créer la vôtre. [En savoir plus sur les audiences](../audience/about-recipients.md).

   Outre le mapping de ciblage par défaut **[!UICONTROL Destinataires]**, les diffusions SMS peuvent également cibler **[!UICONTROL Visiteurs]** ou **[!UICONTROL Abonnements des visiteurs]**. [Découvrez les dimensions de ciblage](../audience/targeting-dimensions.md#targeting).

   ![Capture d’écran affichant le bouton Sélectionner une audience](assets/sms_create_2.png){zoomable="yes"}

   Découvrez comment sélectionner une audience existante sur [cette page](../audience/add-audience.md).

   Découvrez comment créer une audience sur [cette page](../audience/one-time-audience.md).

1. Activez l’option **[!UICONTROL Activer la population témoin]** pour définir une population témoin et mesurer l’impact de votre diffusion. Les messages ne sont pas envoyés à cette population témoin. Vous pouvez ainsi comparer le comportement de la population qui a reçu le message avec celui des contacts qui ne l’ont pas reçu. [En savoir plus](../audience/control-group.md)

1. Vous pouvez configurer votre diffusion par SMS en tant que diffusion multilingue afin d’envoyer des messages en fonction des préférences linguistiques du profil. [En savoir plus](../msg/multilingual.md).

1. Cliquez sur **[!UICONTROL Modifier le contenu]** pour commencer à concevoir le contenu de votre SMS. [En savoir plus](content-sms.md)

   ![Capture d’écran affichant le bouton Modifier le contenu](assets/sms_create_4.png){zoomable="yes"}

   Dans cet écran, vous pouvez également [simuler votre contenu](../preview-test/preview-test.md) et [configurer des offres](../msg/offers.md).

1. Pour planifier votre diffusion à une date et une heure spécifiques, activez l’option **[!UICONTROL Activer la planification]**. Une fois la diffusion lancée, le message est automatiquement envoyé à la date et à l’heure exactes que vous avez définies pour la personne destinataire. Pour en savoir plus sur la planification des diffusions, consultez [cette section](../msg/create-deliveries.md#gs-schedule).

   >[!NOTE]
   >
   >Lorsqu’une diffusion est envoyée dans le cadre d’un workflow, utilisez l’activité **Planificateur**. En savoir plus à ce propos sur [cette page](../workflows/activities/scheduler.md).

1. Cliquez sur **[!UICONTROL Paramètres]** pour accéder aux options avancées liées à votre modèle de diffusion. [En savoir plus](../advanced-settings/delivery-settings.md)

   ![Capture d’écran affichant le bouton Paramètres](assets/sms_create_3.png){zoomable="yes"}