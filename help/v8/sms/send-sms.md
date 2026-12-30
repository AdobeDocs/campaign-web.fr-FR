---
audience: end-user
title: Envoyer une diffusion par SMS
description: Découvrez comment envoyer des SMS à l’aide d’Adobe Campaign Web.
exl-id: 901faf3b-fcdd-4a4e-8de7-7d088686250f
TQID: 'https://experienceleague.adobe.com/eIYGGNGkUw-wo4gXH98yQDlrFctGgW7jQSODv0BtkVI'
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
source-wordcount: '439'
ht-degree: 92%
---
# Prévisualiser et envoyer une diffusion par SMS {#send-sms-delivery}

>[!CONTEXTUALHELP]
>id="acw_deliveries_metrics_newquarantines"
>title="Nouvelle mesure de quarantaines"
>abstract="Nombre total d’adresses mises en quarantaine à la suite d’un échec de diffusion (utilisateur ou utilisatrice inconnu(e), domaine non valide) par rapport au nombre de messages à diffuser."

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment prévisualiser votre SMS avec des profils de test, tester le message et envoyer la diffusion, afin de confirmer que le contenu personnalisé s’affiche correctement avant d’atteindre votre audience principale.

>[!ENDSHADEBOX]

## Prévisualiser votre diffusion par SMS {#preview-sms}

Une fois que vous avez défini le contenu de votre message, vous pouvez utiliser des profils de test pour le prévisualiser et le tester. Si du contenu personnalisé est inclus, examinez comment ce contenu apparaît dans le message à l’aide des données de profil de test. Cela permet de s’assurer que le message s’affiche comme prévu et que les informations personnalisées sont correctement présentées.

La diffusion par SMS comprend les étapes suivantes. Pour plus d’informations sur la prévisualisation des diffusions, consultez [cette section](../preview-test/preview-content.md).

1. Sur la page de contenu de la diffusion, cliquez sur le bouton **[!UICONTROL Simuler le contenu]** pour prévisualiser le contenu que vous avez personnalisé.

   ![Prévisualisation de contenu SMS personnalisé](assets/sms_send_1.png){zoomable="yes"}

1. Cliquez sur **[!UICONTROL Ajouter un ou plusieurs profils de test]** pour sélectionner un ou plusieurs profils de test.

   <!--
    Once your test profiles are selected, click **[!UICONTROL Select]**.
    ![Selecting test profiles for SMS preview](assets/sms_send_2.png){zoomable="yes"}
    -->

1. Dans le volet de droite, vous pouvez voir un aperçu de la diffusion par SMS, où les éléments personnalisés sont remplacés dynamiquement par les données du profil sélectionné.

   ![Volet d’aperçu affichant la diffusion SMS personnalisée](assets/sms_send_3.png){zoomable="yes"}

Vérifiez votre SMS et envoyez-le à votre audience.

## Tester votre diffusion par SMS {#test-sms}

**Adobe Campaign** vous permet de tester un message avant de l’envoyer à l’audience principale. Cette étape valide votre campagne par e-mail et identifie les problèmes potentiels.

L’envoi de BAT est une étape importante pour garantir la qualité et l’efficacité de votre diffusion. Les personnes destinataires du BAT révisent divers éléments tels que les liens, les liens d’opt-out et les images, et identifient les erreurs de rendu, de contenu, de paramètres de personnalisation et de configuration des SMS. Ce processus permet d’évaluer et d’optimiser minutieusement votre SMS avant d’atteindre votre audience principale.

![Icône de livre pour l’envoi de BAT](../assets/do-not-localize/book.png) Découvrez comment envoyer des BAT dans [cette section](../preview-test/test-deliveries.md).

![Tester une diffusion SMS](assets/sms_send_6.png){zoomable="yes"}

## Envoyer votre diffusion par SMS {#send-sms}

1. Après avoir personnalisé le contenu de votre SMS, cliquez sur **[!UICONTROL Vérifier et envoyer]** sur votre page **[!UICONTROL Diffusion]**.

   ![Vérifier et envoyer une diffusion SMS](assets/sms_send_4.png){zoomable="yes"}

1. Cliquez sur **[!UICONTROL Préparer]** et suez la progression et les statistiques fournies.

   En cas d’erreur, reportez-vous au menu Logs pour obtenir des informations détaillées sur l’échec.

1. Envoyez les messages en cliquant sur **[!UICONTROL Envoyer]** pour poursuivre le processus d’envoi final.

   ![Envoyer une diffusion SMS](assets/sms_send_5.png){zoomable="yes"}

   Si la diffusion SMS a été planifiée, cliquez sur le bouton **[!UICONTROL Envoyer selon le planning prévu]**. Pour en savoir plus sur la planification des diffusions, consultez [cette section](../msg/create-deliveries.md#gs-schedule).

1. Confirmez l’action d’envoi en cliquant sur le bouton **[!UICONTROL Envoyer]**.

Une fois votre diffusion envoyée, vous pouvez suivre les données de KPI à partir de la page de la diffusion et les données à partir du menu **[!UICONTROL Logs]**.

Commencez à mesurer l’impact de votre message à l’aide de rapports intégrés. [En savoir plus](../reporting/sms-report.md)
