---
audience: end-user
title: Prévisualiser et envoyer une diffusion par courrier
description: Découvrir comment prévisualiser et envoyer une diffusion par courrier avec Adobe Campaign Web
exl-id: 06ce7535-e84d-4aed-bea9-b85b4ee0d008
TQID: 'https://experienceleague.adobe.com/iJ6Y5vUUQbBE-X5B8WVVkjBCiaO2v4PLWoRjp5-uEhU'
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
source-wordcount: '606'
ht-degree: 94%
---
# Prévisualiser et envoyer une diffusion par courrier {#send-direct-mail}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment prévisualiser le fichier d’extraction avec des profils de test, envoyer des BAT et envoyer la diffusion courrier, afin de vérifier la personnalisation avant de générer le fichier pour votre fournisseur.

>[!ENDSHADEBOX]

Une fois que vous avez configuré le fichier d’extraction pour votre diffusion par courrier, utilisez des profils de test pour le prévisualiser. Si du contenu personnalisé est inclus, examinez comment ce contenu apparaît dans les colonnes à l’aide des données de profil de test. Cela permet de s’assurer que le contenu du fichier est correctement rendu et que les éléments personnalisés sont correctement intégrés.

Lorsque le fichier d’extraction est prêt, envoyez la diffusion par courrier afin de générer le fichier et de le partager avec votre fournisseur de services postaux. [Découvrir comment envoyer votre diffusion par courrier](#dm-send)

## Prévisualiser le fichier d’extraction {#preview-dm}

La prévisualisation de votre fichier d’extraction comprend les étapes suivantes. Pour plus d’informations sur la prévisualisation des diffusions, consultez [cette section](../preview-test/preview-content.md).

1. Sur la page de contenu de la diffusion, cliquez sur le bouton **[!UICONTROL Simuler le contenu]** pour prévisualiser le contenu que vous avez personnalisé.

   ![Capture d’écran montrant l’option Simuler du contenu dans la page du contenu de la diffusion](assets/dm-simulate.png){zoomable="yes"}

1. Cliquez sur **[!UICONTROL Ajouter un ou plusieurs profils de test]** pour sélectionner un ou plusieurs profils et prévisualiser leurs données dans le contenu du fichier d’extraction.

1. Dans le volet de droite, consultez une prévisualisation du fichier d’extraction, où les éléments personnalisés sont remplacés dynamiquement par les données du profil sélectionné.

   ![Capture d’écran montrant la prévisualisation du fichier d’extraction dans le volet de droite](assets/dm-preview-right.png){zoomable="yes"}

## Envoi de BAT {#test-dm}

À l’aide d’**Adobe Campaign**, envoyez des BAT avant de les diffuser à votre audience principale. Cette étape valide votre diffusion et identifie les problèmes éventuels. Les personnes destinataires du test vérifient alors divers éléments, tels que les paramètres de personnalisation, détectent les erreurs éventuelles et garantissent des performances optimales. Ce processus affine et optimise votre fichier d’extraction avant d’atteindre votre audience principale.

Pour les diffusions par courrier, l’envoi de BAT génère un exemple du fichier d’extraction à partir des données des profils de test sélectionnés. Pour y accéder, procédez comme suit :

1. Dans l’écran de simulation du contenu, cliquez sur le bouton **[!UICONTROL Envoyer un BAT]** et procédez comme pour n’importe quel type de diffusion. [Découvrir comment envoyer des BAT](../preview-test/test-deliveries.md)

1. Une fois le BAT envoyé, accédez-y à partir du bouton **[!UICONTROL Afficher les BAT]** ou dans la liste des diffusions. [Découvrir comment accéder aux BAT envoyés](../preview-test/test-deliveries.md#access-test-deliveries)

1. Dans le tableau de bord de la diffusion du BAT, cliquez sur l’icône **[!UICONTROL Aperçu du fichier]** pour accéder à une prévisualisation du fichier d’extraction.

   ![Capture d’écran montrant l’option Aperçu du fichier dans le tableau de bord de la diffusion du BAT](assets/dm-proof.png){zoomable="yes"}

   >[!NOTE]
   >
   >Seules les 100 premières lignes s’affichent dans le fichier de prévisualisation.

## Envoyer votre diffusion par courrier {#send-dm}

Une fois que le courrier est prêt à être envoyé à votre clientèle, envoyez la diffusion pour démarrer l’extraction des données dans le fichier d’extraction spécifié. Pour ce faire, procédez comme suit :

1. Après avoir conçu le contenu de votre fichier d’extraction, cliquez sur **[!UICONTROL Réviser et envoyer]** depuis votre page **[!UICONTROL Diffusion]**.

   ![Capture d’écran montrant l’option Vérifier et envoyer dans la page de diffusion](assets/dm-review-send.png){zoomable="yes"}

1. Cliquez sur **[!UICONTROL Préparer]** et suez la progression et les statistiques fournies.

   En cas d’erreur, reportez-vous au menu **[!UICONTROL Logs]** pour obtenir des informations détaillées sur l’échec.

   ![Capture d’écran montrant l’option de préparation et le menu Logs](assets/dm-prepare.png){zoomable="yes"}

1. Envoyez les messages en cliquant sur **[!UICONTROL Envoyer]** pour poursuivre le processus d’envoi final.

1. Confirmez l’action d’envoi en cliquant sur le bouton **[!UICONTROL Envoyer]**.

   Si la diffusion par courrier a été planifiée, cliquez sur le bouton **[!UICONTROL Envoyer comme prévu]**. Pour en savoir plus sur la planification des diffusions, consultez [cette section](../msg/gs-messages.md#schedule-the-delivery-sending).

Une fois votre diffusion envoyée, le fichier d’extraction est automatiquement généré et exporté vers l’emplacement spécifié dans le compte externe **[!UICONTROL Routage]** sélectionné dans les [paramètres avancés](../advanced-settings/delivery-settings.md) du modèle de diffusion.

Suivez les données de vos KPI (indicateurs clés de performance) à partir de la page de diffusion, ainsi que les données à partir du menu **[!UICONTROL Logs]**.

Commencez à mesurer l’impact de votre message à l’aide de rapports intégrés. [En savoir plus](../reporting/direct-mail.md)