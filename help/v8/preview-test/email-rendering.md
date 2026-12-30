---
audience: end-user
title: Tester le rendu des e-mails
description: Découvrez comment tester le rendu de vos e-mails dans l’interface d’utilisation web de Campaign.
exl-id: 5cdbce8b-3969-470d-8019-1edc58433146
TQID: 'https://experienceleague.adobe.com/EY2zw8-EfxmTKS3kCcigZY5f-piIO7S2s-gT8knFbeY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '282'
ht-degree: 86%
---
# Tester le rendu des e-mails {#email-rendering}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment remplir les conditions préalables pour le rendu des e-mails dans [!DNL Adobe Campaign], connectez votre compte Litmus et exécutez des tests qui affichent des aperçus sur les clients de bureau, mobiles et web, afin que votre message s’affiche de manière optimale pour les destinataires.

>[!ENDSHADEBOX]

Avant d’envoyer votre e-mail, vérifiez que l’affichage de votre message est optimal pour les destinataires sur divers clients web et appareils.

Pour ce faire, utilisez votre compte **Litmus** dans [!DNL Adobe Campaign] pour prévisualiser instantanément le rendu de vos e-mails dans différents contextes. Vous pouvez ainsi vérifier la compatibilité avec les principaux services de messagerie web, applications de bureau, appareils mobiles, etc.

>[!CAUTION]
>
>Lors de l’utilisation du rendu des e-mails dans Campaign, un BAT est envoyé à un système tiers. En connectant votre compte Litmus à [!DNL Campaign], vous reconnaissez qu’Adobe n’est responsable d’aucune donnée que vous pouvez envoyer à ce tiers. La politique de conservation des données des e-mails de Litmus s’applique à ces e-mails, y compris pour les données de personnalisation qui peuvent être incluses dans ces BAT. Pour accéder à ces données ou les supprimer, contactez directement Litmus.

Pour accéder aux fonctionnalités de rendu des e-mails, remplissez les conditions préalables suivantes :

* Possédez un compte Litmus.
* Sélectionnez des profils et/ou des profils de test. Découvrez comment dans [cette section](preview-content.md).

Suivez ensuite les étapes ci-dessous.

1. Dans l’écran [Modifier le contenu](../email/edit-content.md) ou dans le [concepteur d’e-mail](../email/get-started-email-designer.md), cliquez sur le bouton **[!UICONTROL Simuler le contenu]**.

1. Cliquez sur le bouton **[!UICONTROL Rendu d’e-mail]**.

   ![Bouton Simuler du contenu dans l’éditeur d’e-mail](assets/simulate-rendering-button.png){zoomable="yes"}

1. Cliquez sur **Connecter votre compte Litmus** dans la section supérieure droite.

   ![Option de connexion au compte Litmus dans l’interface de rendu des e-mails](assets/simulate-rendering-litmus.png){zoomable="yes"}

1. Saisissez vos informations d’identification et connectez-vous.

   ![Écran de connexion au compte Litmus](assets/simulate-rendering-credentials.png){zoomable="yes"}

1. Cliquez sur le bouton **Exécuter le test** pour générer les aperçus d’e-mail.

1. Examinez le contenu des e-mails tel qu’il s’affiche sur les principaux clients de bureau, mobiles et web.

   ![Prévisualisations du rendu des e-mails sur différents clients](assets/simulate-rendering-previews.png){zoomable="yes"}

<!--
TO CHECK IF user is directed to Litmus or if the email rendering is shown directly in the Campaign UI.

CONTENT ABOVE COPIED FROM AJO

If not redirecting to Litmus:

To test the email rendering, follow these steps:

1. Access the email content creation screen, then click **[!UICONTROL Simulate content]**.

1. Click the **[!UICONTROL Render email]** button.

    The left pane provides various desktop, mobile, and web-based email clients. Select the desired email client to display a preview of your email in the right pane. 

    ![Preview pane showing email rendering across selected clients](assets/render-context.png){zoomable="yes"}

    >[!NOTE]
    >
    >The email clients list provides a sample of the major mail clients. Additional email clients are available from the filter button next to the top search bar.

 
-->