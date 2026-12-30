---
audience: end-user
title: Ajouter des métadonnées au contenu de votre e-mail
description: Découvrir comment améliorer la lisibilité et l’accessibilité du contenu de votre e-mail avec les métadonnées
exl-id: 8513b069-7155-45ac-8c98-38576c9ddeda
TQID: https://experienceleague.adobe.com/sFEZ5L0FKiKvjqt6YX6op20hDr8cHGFJR0B4UtxL02c
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '358'
ht-degree: 91%
---
# Ajouter des métadonnées au contenu de votre e-mail {#email-metadata}

>[!CONTEXTUALHELP]
>id="ac_edition_preheader"
>title="Définir un pré-en-tête"
>abstract="Un pré-en-tête est un bref résumé qui suit l’objet d’un e-mail lorsque vous le visualisez depuis votre client de messagerie. Dans de nombreux cas, il fournit un bref résumé de l’e-mail et contient généralement une seule phrase."

>[!BEGINSHADEBOX]

**Sur cette page :** découvrez comment configurer [!UICONTROL le pré-titre], [!UICONTROL le titre du document] et [!UICONTROL la langue du document] dans les paramètres du corps du Designer d’e-mail, en améliorant la lisibilité et l’accessibilité des e-mails et en spécifiant la langue utilisée par les lecteurs d’écran.

>[!ENDSHADEBOX]

Lors de la conception de vos e-mails, vous pouvez définir des méta-attributs supplémentaires pour votre contenu afin d’en améliorer la lisibilité et l’accessibilité. Le [concepteur d’e-mail](get-started-email-designer.md) [!DNL Journey Optimizer] vous permet de définir les éléments suivants :

![](assets/email_body_settings_ex.png)

* **[!UICONTROL Pré-en-tête]** : il s’agit d’un bref résumé qui suit l’objet d’un e-mail lorsque vous le visualisez depuis votre client de messagerie. Dans de nombreux cas, il fournit un bref résumé de l’e-mail et contient généralement une seule phrase.

  >[!NOTE]
  >
  >Les pré-en-têtes ne sont pas pris en charge par tous les clients de messagerie. Le pré-en-tête ne s’affiche pas s’il n’est pas pris en charge.

* **[!UICONTROL Titre du document]** : ce champ, qui correspond à l’élément `<title>`, fournit des informations descriptives sur le contenu de votre e-mail, généralement affichées sous la forme d’une infobulle lorsque vous pointez dessus. Il peut aider les utilisateurs et utilisatrices en situation de handicap en fournissant un contexte supplémentaire et peut contribuer à une meilleure compréhension de votre contenu par les moteurs de recherche.

* **[!UICONTROL Langue du document]** : pour garantir l’accessibilité, vous pouvez spécifier la langue que les lecteurs d’écran utiliseront pour convertir le texte et les images en parole ou en braille (pour les personnes ayant des déficiences visuelles ou des troubles de l’apprentissage). Ce paramètre correspond à l’attribut `lang` dans l’élément `<html>`.

Pour configurer ces paramètres, procédez comme suit.

1. À partir du [concepteur d’e-mail](create-email-content.md), ajoutez au moins un **[!UICONTROL composant Structure]** pour commencer à concevoir votre e-mail.

1. Cliquez sur **[!UICONTROL Corps]** dans l’**[!UICONTROL arborescence de navigation]** à gauche, ou en haut du volet de droite.

   ![](assets/email_body.png){width="90%"}

1. Dans l’onglet **[!UICONTROL Paramètres]**, saisissez du texte dans les champs **[!UICONTROL Pré-en-tête]**, **[!UICONTROL Titre du document]** et/ou **[!UICONTROL Langue du document]**.

1. Vous pouvez également cliquer sur l’icône de personnalisation en regard de chaque champ pour personnaliser votre contenu à partir des attributs de profil, des audiences, des attributs contextuels, etc. [En savoir plus sur la personnalisation](../personalization/gs-personalization.md)

   ![](assets/email_body_settings.png){width="70%"}

1. Cliquez sur **[!UICONTROL Enregistrer]** pour confirmer vos modifications.