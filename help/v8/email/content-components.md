---
audience: end-user
title: Utiliser les composants de contenu du concepteur d’e-mail
description: Découvrez comment utiliser des composants de contenu dans vos emails.
exl-id: a77e7438-4bd3-4f99-a166-b98094a1292b
TQID: 'https://experienceleague.adobe.com/iT-8fzpVcEzhMpuUynQB3uvnA8FcJoJfnzb9-hsN5Vo'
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
source-wordcount: '1556'
ht-degree: 97%
---
# Utiliser les composants de contenu {#content-components}

>[!CONTEXTUALHELP]
>id="ac_content_components_email"
>title="À propos des contenus"
>abstract="Les composants de contenu sont des espaces réservés de contenu vides que vous pouvez utiliser pour créer la disposition d’un email."

>[!CONTEXTUALHELP]
>id="ac_content_components_landing_page"
>title="À propos des contenus"
>abstract="Les composants de contenu sont des espaces réservés de contenu vides que vous pouvez utiliser pour créer la disposition d’une page de destination."

>[!CONTEXTUALHELP]
>id="ac_content_components_fragment"
>title="À propos des contenus"
>abstract="Les composants de contenu sont des espaces réservés de contenu vides que vous pouvez utiliser pour créer la disposition d’un fragment de contenu."

>[!CONTEXTUALHELP]
>id="ac_content_components_template"
>title="À propos des contenus"
>abstract="Les composants de contenu sont des espaces réservés de contenu vides que vous pouvez utiliser pour créer la disposition d’un modèle."

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment ajouter des composants de contenu aux structures d’e-mail dans le Designer d’e-mail, appliquer un style distinct avec des conteneurs et configurer des boutons pour diriger les destinataires vers une autre page, afin de personnaliser chaque élément de votre e-mail.

>[!ENDSHADEBOX]

Lorsque vous créez le contenu de votre e-mail, les composants de **[!UICONTROL contenu]** vous permettent de personnaliser votre e-mail à l’aide des composants bruts et vides que vous pouvez utiliser une fois placés dans un e-mail.

Vous pouvez ajouter autant de **[!UICONTROL contenus]** que nécessaire dans une **[!UICONTROL structure]**, ce qui permet de définir la disposition de votre e-mail.

## Ajouter des composants de contenu {#add-content-components}

Pour ajouter des composants de contenu à votre e-mail et les ajuster selon vos besoins, suivez les étapes ci-dessous.

1. Dans le concepteur d’e-mail, utilisez un [contenu existant](existing-content.md) ou faites glisser et déposez une **[!UICONTROL structure]** dans votre contenu vide pour définir la disposition de votre e-mail. [Voici comment procéder](create-email-content.md)

1. Faites glisser et déposez le **[!UICONTROL contenu]** de votre choix dans les structures appropriées.

   ![Capture d’écran montrant comment faire glisser et déposer des composants de contenu dans des structures dans le concepteur d’e-mail.](assets/email_designer_add_content_components.png){zoomable="yes"}

   >[!NOTE]
   >
   >Vous pouvez ajouter plusieurs composants dans une seule structure et dans chaque colonne d’une structure.

1. Ajustez les options de chaque composant en utilisant l’onglet **[!UICONTROL Paramètres]** contextuels. Par exemple, choisissez de ne l’afficher que sur les ordinateurs de bureau ou les appareils mobiles, ou les deux. Vous pouvez également gérer les options de lien à partir de cet onglet. [En savoir plus sur la gestion des liens](message-tracking.md)

1. Ajustez les attributs de style de chaque composant à l’aide de l’onglet **[!UICONTROL Style]**. Par exemple, vous pouvez changer le style de texte, la marge intérieure ou la marge de chaque composant. [En savoir plus sur l’alignement et la marge intérieure](alignment-and-padding.md).

   ![Capture d’écran montrant l’onglet Paramètres pour les composants de contenu dans le concepteur d’e-mail.](assets/email_designer_content_components_settings.png){zoomable="yes"}

1. Dans le menu avancé de votre **[!UICONTROL Contenu]** dans le volet de droite, supprimez ou dupliquez facilement n’importe quel composant de contenu, si nécessaire.

## Conteneur {#container}

Vous pouvez ajouter un conteneur simple à l’intérieur duquel vous ajouterez un autre composant de contenu. Vous pouvez ainsi appliquer un style spécifique au conteneur, qui est différent du composant utilisé à l’intérieur.

Par exemple, ajoutez un composant **[!UICONTROL Conteneur]**, puis ajoutez un composant [Bouton](#button) à l’intérieur de ce conteneur. Utilisez un arrière-plan spécifique pour le conteneur et un autre pour le bouton.

![Capture d’écran montrant comment ajouter un composant de conteneur dans le concepteur d’e-mail.](assets/email_designer_container_component.png){zoomable="yes"}

## Bouton {#buttons}

Utilisez le composant **[!UICONTROL Bouton]** pour insérer un ou plusieurs boutons dans votre e-mail et rediriger votre audience d’e-mail vers une autre page.

1. À partir de la liste **[!UICONTROL Contenu]**, faites glisser et déposez le composant de **[!UICONTROL bouton]** dans un composant de **[!UICONTROL structure]**.

   ![Capture d’écran montrant comment faire glisser et déposer un composant Bouton dans le concepteur d’e-mail.](assets/email_designer_13.png){zoomable="yes"}

1. Cliquez sur le bouton que vous venez d’ajouter pour personnaliser le texte et accéder aux onglets **[!UICONTROL Paramètres]** et **[!UICONTROL Styles]**.

   ![Capture d’écran montrant l’onglet Paramètres pour les composants Bouton dans le concepteur d’e-mail.](assets/email_designer_14.png){zoomable="yes"}

1. Depuis l’onglet **[!UICONTROL Paramètres]**, dans le champ **[!UICONTROL URL]**, ajoutez l’URL vers laquelle vous souhaitez rediriger lors d’un clic sur le bouton.

1. Choisissez l’affichage du contenu à l’aide de la liste déroulante **[!UICONTROL Cible]** :

   * **[!UICONTROL Aucune]** : ouvre le lien dans le même cadre que celui sur lequel l’utilisateur ou l’utilisatricea cliqué (par défaut).
   * **[!UICONTROL Vierge]** : ouvre le lien dans une nouvelle fenêtre ou un nouvel onglet.
   * **[!UICONTROL Auto]** : ouvre le lien dans le même cadre que celui sur lequel l’utilisateur ou l’utilisatrice a cliqué.
   * **[!UICONTROL Parent]** : ouvre le lien dans le cadre parent.
   * **[!UICONTROL Haut]** : ouvre le lien dans le corps complet de la fenêtre.

   ![Capture d’écran montrant les options cibles des composants Bouton dans le concepteur d’e-mail.](assets/email_designer_15.png){zoomable="yes"}

1. Personnalisez davantage votre bouton en modifiant les attributs de style, tels que **[!UICONTROL Bordure]**, **[!UICONTROL Taille]**, **[!UICONTROL Marge]**, etc., à partir de l’onglet **[!UICONTROL Styles]**.

## Texte {#text}

Utilisez le composant **[!UICONTROL Texte]** pour insérer du texte dans votre e-mail et ajuster le style (bordure, taille, marge intérieure, etc.) à l’aide des onglets **[!UICONTROL Paramètres]** et **[!UICONTROL Styles]**.

1. Dans le menu **[!UICONTROL Contenu]**, faites glisser et déposez du **[!UICONTROL texte]** dans un composant de **[!UICONTROL structure]**.

   ![Capture d’écran montrant comment faire glisser et déposer un composant de texte dans le concepteur d’e-mail.](assets/email_designer_11.png){zoomable="yes"}

1. Cliquez sur le composant que vous venez d’ajouter pour personnaliser le texte et accéder aux onglets **[!UICONTROL Paramètres]** et **[!UICONTROL Styles]**.

1. Modifiez votre texte avec les options suivantes disponibles dans la barre d’outils contextuelle :

   ![Capture d’écran affichant la barre d’outils d’édition de texte dans le Concepteur d’e-mail.](assets/email_designer_27.png){zoomable="yes"}

   * **[!UICONTROL Modifier le style de texte]** : appliquez le style gras, italique, souligné ou barré à votre texte.
   * **Modifier l’alignement** : sélectionnez l’alignement gauche, droite, centré ou justifié pour votre texte.
   * **[!UICONTROL Créer une liste]** : ajoutez une liste à puces ou à nombres à votre texte.
   * **[!UICONTROL Définir un titre]** : ajoutez jusqu’à six niveaux de titre à votre texte.
   * **Taille de police** : sélectionnez la taille de police de votre texte en pixels.
   * **[!UICONTROL Modifier l’image]** : ajoutez une image à votre composant de texte à partir de votre bibliothèque Adobe Experience Manager Assets ou de votre ordinateur, ou réutilisez une image disponible sur votre instance Adobe Campaign. [En savoir plus](#image)
   * **[!UICONTROL Afficher le code source]** : affichez le code source de votre texte. Impossible d’effectuer une modification.
   * **[!UICONTROL Dupliquer]** : ajoutez une copie de votre composant de texte.
   * **[!UICONTROL Supprimer]** : supprimez le composant de texte sélectionné de votre e-mail.
   * **[!UICONTROL Ajouter une personnalisation]** : ajoutez des champs de personnalisation pour personnaliser le contenu des données de vos profils.
   * **[!UICONTROL Activer le contenu conditionnel]** : ajoutez du contenu conditionnel pour adapter le contenu du composant aux profils ciblés.

1. Ajustez les autres attributs de style, tels que la couleur du texte, la famille de polices, la bordure, la marge intérieure, la marge, et d’autres éléments à partir de l’onglet **[!UICONTROL Styles]**.

   ![Capture d’écran affichant l’onglet des styles pour les composants de texte dans le Concepteur d’e-mail.](assets/email_designer_12.png){zoomable="yes"}

## Diviseur {#divider}

Utilisez le composant **[!UICONTROL Diviseur]** pour insérer une ligne de séparation afin d’organiser la disposition et le contenu de l’e-mail.

Vous pouvez ajuster les attributs de style, tels que la couleur, le style et la hauteur des lignes depuis l’onglet **[!UICONTROL Styles]**.

![Capture d’écran affichant comment ajouter un composant diviseur dans le Concepteur d’e-mail.](assets/email_designer_16.png){zoomable="yes"}

## HTML {#HTML}

Utilisez le composant **[!UICONTROL HTML]** pour copier-coller les différentes parties de votre code HTML existant. Vous pouvez ainsi créer des composants HTML modulaires autonomes afin de réutiliser du contenu externe.

1. À partir des **[!UICONTROL Composants]**, faites glisser et déposez le composant **[!UICONTROL HTML]** dans une **[!UICONTROL structure]**.

   ![Capture d’écran affichant la manière de faire glisser et déposer un composant HTML dans le Concepteur d’e-mail.](assets/email_designer_22.png){zoomable="yes"}

1. Cliquez sur le composant que vous venez d’ajouter, puis sélectionnez **[!UICONTROL Afficher le code source]** dans la barre d’outils contextuelle pour ajouter votre code HTML.

   ![Capture d’écran affichant l’option de code source pour les composants HTML dans le Concepteur d’e-mail.](assets/email_designer_23.png){zoomable="yes"}

>[!NOTE]
>
>Pour rendre un contenu externe compatible avec le Concepteur d’e-mail, Adobe recommande de [créer un message en partant de zéro](create-email-content.md) et de copier le contenu de l’e-mail existant dans des composants.

## Image {#image}

Utilisez le composant **[!UICONTROL Image]** pour insérer une image dans votre e-mail.

1. Dans le menu **[!UICONTROL Contenu]**, faites glisser et déposez **[!UICONTROL Image]** dans un composant de **[!UICONTROL structure]**.

   ![Capture d’écran affichant la façon de faire glisser et déposer un composant d’image dans le Concepteur d’e-mail.](assets/email_designer_9.png){zoomable="yes"}

1. Sélectionnez l’une des options suivantes pour ajouter votre image :

   ![Copie d’écran affichant les options des composants d’image dans le Concepteur d’e-mail.](assets/email_designer_28.png){zoomable="yes"}

   +++**[!UICONTROL Parcourir]**

   Sélectionnez cette option pour choisir une image dans votre bibliothèque Adobe Experience Manager Assets.

   >[!IMPORTANT]
   >
   >Cette option nécessite une licence Adobe Experience Manager as a Cloud Service active.

   Parcourez vos dossiers pour localiser la ressource spécifique dont vous avez besoin ou utilisez la barre de recherche pour la chercher efficacement. Une fois que vous avez trouvé la ressource recherchée, cliquez sur **[!UICONTROL Sélectionner]**.

   ![Capture d’écran affichant le processus de sélection de ressources dans le Concepteur d’e-mail.](assets/email_designer_29.png){zoomable="yes"}

   Pour en savoir plus sur le chargement et l’ajout de ressources dans Adobe Experience Manager, reportez-vous à la [documentation d’Adobe Experience Manager as a Cloud Service](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/assets/manage/add-assets.html?lang=fr).

   +++

   +++**[!UICONTROL Importer]**

   Sélectionnez cette option pour charger une nouvelle image depuis votre ordinateur. Le fichier est chargé en tant que ressource publique sur votre instance Adobe Campaign.

   +++

   +++**[!UICONTROL Importer la ressource publique]**

   Sélectionnez cette option pour choisir une image déjà disponible sur votre instance Adobe Campaign, par exemple un fichier précédemment importé dans le Concepteur d’e-mail ou une ressource publique depuis la console cliente.

   ![Copie d’écran affichant le processus de sélection de ressources publiques dans le Concepteur d’e-mail.](assets/email_designer_30.png){zoomable="yes"}

   Recherchez la ressource par nom. Vous pouvez également utiliser des filtres et réorganiser les colonnes.

   >[!NOTE]
   >
   >Les contraintes de sécurité sont les mêmes que dans la console cliente : vous ne pouvez sélectionner que les ressources auxquelles vous avez accès, en fonction de vos droits d’utilisation.

   Sélectionnez la ressource et cliquez sur **[!UICONTROL Confirmer]**.

   +++

1. Cliquez sur le composant que vous venez d’ajouter et configurez les propriétés de l’image à l’aide de l’onglet **[!UICONTROL Paramètres]** :

   * Le **[!UICONTROL Titre de l’image]** permet de définir un titre pour l’image.
   * **[!UICONTROL Texte alternatif]** permet de définir la légende associée à votre image. Cela correspond à l’attribut HTML alternatif.

   ![Capture d’écran affichant l’onglet Paramètres pour les composants d’image dans le Concepteur d’e-mail.](assets/email_designer_10.png){zoomable="yes"}

1. Ajoutez un lien pour rediriger votre audience vers un autre contenu. [En savoir plus](message-tracking.md)

1. Ajustez d’autres attributs de style, tels que la marge, la bordure et autres à l’aide de l’onglet **[!UICONTROL Styles]**.

## Social {#social}

Utilisez le composant **[!UICONTROL Social]** pour insérer des liens vers des pages de réseaux sociaux dans le contenu de l’e-mail.

1. À partir du menu **[!UICONTROL Composants]**, faites glisser et déposez le composant **[!UICONTROL Social]** dans un composant de **[!UICONTROL structure]**.

1. Cliquez sur le composant que vous venez d’ajouter.

1. Dans le champ **[!UICONTROL Social]** de l’onglet **[!UICONTROL Paramètres]**, sélectionnez les médias sociaux à ajouter ou à supprimer.

   ![Capture d’écran affichant l’onglet Paramètres pour les composants sociaux dans le Concepteur d’e-mail.](assets/email_designer_20.png){zoomable="yes"}

1. Sélectionnez la taille des icônes dans le champ **[!UICONTROL Taille des images]**.

1. Cliquez sur chaque icône de réseau social pour configurer l’**[!UICONTROL URL]** vers laquelle votre audience est redirigée.

   ![Capture d’écran affichant la configuration de l’URL pour les icônes de médias sociaux dans le Concepteur d’e-mail.](assets/email_designer_21.png){zoomable="yes"}

1. Modifiez les icônes de chaque média social si nécessaire dans le champ **[!UICONTROL Source]**.

1. Ajustez d’autres attributs de style, tels que le style, la marge, la bordure et d’autres depuis l’onglet **[!UICONTROL Styles]**.
