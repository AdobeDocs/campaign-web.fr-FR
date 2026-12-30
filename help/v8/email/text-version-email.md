---
audience: end-user
title: Créer la version texte d’un e-mail
description: Découvrez comment créer la version texte d’un e-mail
exl-id: 8d0ce346-64a6-4adf-9f2d-36a900db797f
TQID: 'https://experienceleague.adobe.com/L-EicaQ7CH2Glyh-Ikx6d0skrx5vh-lDoA8D4ziH06E'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '235'
ht-degree: 84%
---
# Créer la version texte d’un e-mail {#text-version-email}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment utiliser la synchronisation par e-mail Designer de [!UICONTROL Texte brut] avec le contenu HTML, puis désactivez [!UICONTROL Synchroniser avec HTML] pour modifier la version texte de manière indépendante, qui est utilisée lorsque le contenu HTML ne peut pas être affiché.

>[!ENDSHADEBOX]

Nous vous recommandons de créer une version texte du corps de votre e-mail, qui est utilisée lorsque le contenu HTML ne peut pas être affiché.

Par défaut, le concepteur d’e-mail crée une version **[!UICONTROL Texte brut]** de votre e-mail, y compris les champs de personnalisation. Cette version est automatiquement générée et synchronisée avec la version HTML de votre contenu.

Si vous préférez utiliser un contenu différent pour la version en texte brut, procédez comme suit :

1. Dans votre e-mail, sélectionnez l’onglet **[!UICONTROL Texte brut]**.

   ![Capture d’écran montrant l’onglet Texte brut dans l’interface du concepteur d’e-mail.](assets/text_version_3.png){zoomable="yes"}

1. Utilisez le bouton (bascule) **[!UICONTROL Synchroniser avec le code HTML]** pour désactiver la synchronisation.

   ![Capture d’écran montrant le bouton bascule Synchroniser avec le code HTML dans l’onglet Texte brut.](assets/text_version_1.png){zoomable="yes"}

1. Cliquez sur la coche pour confirmer votre choix.

   ![Capture d’écran montrant le bouton de coche pour confirmer la désactivation de la synchronisation.](assets/text_version_2.png){zoomable="yes"}

1. Modifiez la version en texte brut selon vos besoins.

>[!CAUTION]
>
>* Les modifications effectuées dans la vue **[!UICONTROL Texte brut]** ne sont pas reflétées dans la vue HTML.
>
>* Si vous réactivez l’option **[!UICONTROL Synchroniser avec le code HTML]** après la mise à jour de votre contenu en texte brut, vos modifications sont perdues et remplacées par du contenu texte généré à partir de la version HTML.