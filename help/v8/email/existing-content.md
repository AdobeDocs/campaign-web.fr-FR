---
audience: end-user
title: Importer le contenu des e-mails
description: Découvrez comment importer le contenu des e-mails.
exl-id: ef9c8e6f-f422-404e-9ebb-a89d1bd45e7f
TQID: 'https://experienceleague.adobe.com/tBeOFkGoxZ-QYEt6dse2-1KSiE318onNSEtGTYzTCO8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '370'
ht-degree: 78%
---
# Importer le contenu des e-mails {#existing-content}

>[!CONTEXTUALHELP]
>id="acw_deliveries_email_import_content"
>title="Utiliser un contenu d’e-mail existant"
>abstract="Le concepteur d’e-mail permet d’importer du contenu HTML existant. Ce contenu peut être un fichier HTML avec une feuille de style incorporée ou un dossier ZIP contenant le fichier HTML, la feuille de style (CSS) et les images."

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment importer un fichier HTML ou un package ZIP dans le Designer de messagerie, convertir le contenu à modifier et enregistrer l’e-mail obtenu en tant que modèle afin de réutiliser le contenu HTML dont vous disposez déjà.

>[!ENDSHADEBOX]

Vous pouvez importer du contenu HTML existant dans le concepteur d’e-mail. Ce contenu peut être :

* Un **fichier HTML** avec une feuille de style incorporée,
* Un **dossier ZIP** contenant le fichier HTML, la feuille de style (fichier .css) et les images.

>[!NOTE]
>
>La structure du fichier ZIP est libre. Toutefois, les références doivent être relatives et adaptées à l’arborescence du dossier ZIP.

>[!IMPORTANT]
>
>N’utilisez pas la balise HTML `<base>` dans le contenu de votre e-mail. Pour des raisons de sécurité, cette balise n’est pas prise en charge et peut empêcher le chargement de votre contenu dans l’éditeur de contenu. Utilisez plutôt des URL absolues pour vos liens et ressources externes.

➡️ [Découvrez cette fonctionnalité en vidéo](#video)

Pour importer un fichier contenant du contenu HTML, procédez comme suit :

1. Sur la page d’accueil du [concepteur d’e-mail](get-started-email-designer.md), sélectionnez **[!UICONTROL Importer un fichier HTML]**.

   ![Capture d’écran montrant l’option Importer un fichier HTML sur la page d’accueil du concepteur d’e-mail.](assets/html-import.png){zoomable="yes"}

1. Faites glisser et déposez le fichier HTML ou ZIP contenant le contenu HTML, puis cliquez sur **[!UICONTROL Importer]**.

1. Le contenu HTML chargé passe en **[!UICONTROL Mode de compatibilité]**.

   Ce mode permet de personnaliser votre texte, d’ajouter des liens ou d’inclure des ressources à votre contenu.

   ![Capture d’écran montrant le contenu HTML chargé en mode de compatibilité.](assets/html-imported.png){zoomable="yes"}

1. Pour pouvoir exploiter les composants de contenu du concepteur d’e-mail, accédez à l’onglet **[!UICONTROL Convertisseur HTML]** et cliquez sur **[!UICONTROL Convertir]**.

   ![Capture d’écran montrant l’onglet Convertisseur HTML et le bouton Convertir.](assets/html-imported-2.png){zoomable="yes"}

   >[!NOTE]
   >
   >L’utilisation d’une balise `<table>` comme premier calque d’un fichier HTML peut entraîner une perte de style, y compris des paramètres d’arrière-plan et de largeur de la balise de calque supérieure.

1. Personnalisez votre fichier importé selon vos besoins à l’aide des fonctionnalités du concepteur d’e-mail. [En savoir plus](content-components.md)

## Vidéo pratique {#video}

Découvrez comment créer un e-mail en chargeant un fichier HTML, le rendre compatible avec le concepteur d’e-mail et le convertir en modèle.

>[!VIDEO](https://video.tv.adobe.com/v/3447034/?captions=fre_fr&quality=12)