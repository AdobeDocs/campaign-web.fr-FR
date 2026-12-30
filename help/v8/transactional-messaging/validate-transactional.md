---
audience: end-user
title: Valider des messages transactionnels
description: Découvrir comment valider un message transactionnel dans l’interface d’utilisation de Campaign Web
exl-id: 4a24792f-b9f4-4224-b3a8-75f6969b64da
TQID: 'https://experienceleague.adobe.com/YWPUl-Uc62k2YII-60Thm6B2ZuXDMPNjVogjTWKyeTY'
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
source-wordcount: '328'
ht-degree: 89%
---
# Valider des messages transactionnels

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment simuler le contenu d&#39;un message transactionnel avec un exemple de contexte et envoyer un BAT afin de vérifier la personnalisation et de tester le message via le canal sélectionné avant sa mise en ligne.

>[!ENDSHADEBOX]

Pendant ou après la création de votre message transactionnel, vous pouvez valider le contenu à l’aide d’un exemple de données.

## Simuler le contenu {#simulate-content}

Pour simuler le contenu de votre message, procédez comme suit :

* Assurez-vous que le chemin de personnalisation dans le contenu de votre message correspond à votre exemple de contexte. Dans l’exemple ci-dessous, pour afficher le prénom du profil de test, utilisez le chemin *rtEvent.ctx.basicDetails.firstName*.

  Vous pouvez modifier le contenu du message ou l’exemple de contexte pour les faire correspondre.

  ![Capture d’écran montrant la vérification des chemins de personnalisation dans le contenu du message](assets/validate-verification.png){zoomable="yes"}

* Cliquez sur le bouton **[!UICONTROL Simuler le contenu]** pour prévisualiser votre message transactionnel avec les données saisies dans l’exemple de contexte.

  ![Capture d’écran montrant le bouton Simuler le contenu et la fonctionnalité de prévisualisation](assets/validate-simulate.png){zoomable="yes"}

  Après avoir vérifié votre contenu, cliquez sur le bouton **[!UICONTROL Fermer]**.

* N’oubliez pas de cliquer sur le bouton **[!UICONTROL Republier]** si vous avez apporté des modifications à votre contenu.

## Envoyer un BAT

Pour tester et expérimenter le message transactionnel tel qu’il serait diffusé via le canal de votre choix (e-mail, SMS ou notification push, par exemple), utilisez la fonctionnalité de BAT.

Dans la [fenêtre de contenu de la simulation](#simulate-content), cliquez sur le bouton **[!UICONTROL Envoyer un BAT]**.

![Capture d’écran montrant le bouton Envoyer le BAT dans la fenêtre de contenu de la simulation](assets/transactional-proof.png){zoomable="yes"}

Dans la nouvelle fenêtre qui s’affiche, saisissez l’adresse e-mail ou le numéro de téléphone, selon le canal, où vous souhaitez recevoir le BAT. Après avoir saisi l’adresse souhaitée, cliquez sur les boutons **[!UICONTROL Envoyer le BAT]** et **[!UICONTROL Confirmer]**. Cette action envoie un exemple de votre message transactionnel, en s’assurant que l’ensemble des personnalisations, du contenu dynamique et de la mise en forme s’affichent comme ils le devraient pour vos utilisateurs et utilisatrices finaux.

![Capture d’écran montrant la fonctionnalité Envoyer le BAT et le processus de confirmation](assets/transactional-sendproof.png){zoomable="yes"}

Cette étape est essentielle pour identifier les problèmes potentiels avant de publier votre message transactionnel.