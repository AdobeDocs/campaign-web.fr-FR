---
audience: end-user
title: Ajouter des fragments d’expression dans l’éditeur d’expression
description: Découvrez comment utiliser les fragments de contenu.
exl-id: 413a28c0-0cbc-4aed-ab0d-642f6245de01
TQID: 'https://experienceleague.adobe.com/v9omGFhD8VdbGfSZ38zkJFbgkeqBXdvpYdUI-dppwBU'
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
source-wordcount: '199'
ht-degree: 80%
---
# Ajouter des fragments d’expression dans l’éditeur d’expression {#expression}

>[!CONTEXTUALHELP]
>id="acw_fragments_list"
>title="Fragments"
>abstract="Tous les fragments d’expression créés sur le sandbox actuel s’affichent dans cette liste. Pour utiliser un fragment, cliquez sur le bouton + pour ajouter l’ID du fragment dans l’éditeur."

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment sélectionner un fragment d’expression dans le menu [!UICONTROL Fragments], insérer son identifiant dans votre contenu et voir comment les modifications se synchronisent sur [!UICONTROL Brouillons] de diffusions, de sorte que chaque diffusion utilisant le fragment reste à jour.

>[!ENDSHADEBOX]

<!-- pas vu dans l'UI-->

Les fragments d’expression peuvent être utilisés dans n’importe quel champ pouvant être édité à l’aide de l’éditeur d’expression. Pour ajouter des fragments d’expression à votre contenu, procédez comme suit.

1. Ouvrez l’[éditeur d’expression](../personalization/gs-personalization.md) et sélectionnez le menu **[!UICONTROL Fragments]** dans le volet de gauche.

   La liste affiche tous les fragments d’expression créés sur le sandbox actuel.

1. Cliquez sur l’icône `+` en regard d’un fragment d’expression pour l’ajouter à votre contenu.

   ![Capture d’écran affichant l’ajout d’un fragment d’expression à l’aide de l’icône +](assets/fragment-add-expression.png)

1. L’ID de fragment est ajouté à l’éditeur. Si vous ouvrez le fragment d’expression correspondant et que vous l’éditez à partir de l’interface, les modifications sont synchronisées automatiquement. Elles sont propagées à toutes les diffusions **[!UICONTROL Brouillons]** contenant cet ID de fragment.