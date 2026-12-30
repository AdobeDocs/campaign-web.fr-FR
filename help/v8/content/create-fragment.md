---
audience: end-user
title: Créer des fragments de contenu
description: Découvrez comment créer des fragments de contenu.
exl-id: 8f37e9e6-3085-4a68-9746-8ca34cfa4242
TQID: 'https://experienceleague.adobe.com/ZUkswLXR1inqS45Gt9H7BlaJGkMQbTc22RM9vz5k174'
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
source-wordcount: '1078'
ht-degree: 96%
---
# Créer des fragments de contenu {#fragments}

>[!CONTEXTUALHELP]
>id="acw_fragments_create"
>title="Définir vos propres fragments de contenu"
>abstract="Définissez les propriétés du fragment et le type de fragment à créer. Vous pouvez ensuite utiliser le Concepteur d’e-mail ou l’éditeur d’expression pour configurer le contenu de votre fragment."

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer des fragments de contenu à partir du menu dédié, enregistrer des parties de contenu d&#39;e-mail en tant que fragments visuels et les modifier, supprimer, archiver ou dupliquer afin qu&#39;un fragment enregistré soit disponible dans n&#39;importe quelle diffusion ou modèle de contenu.

>[!ENDSHADEBOX]

<!-- pas vu dans l'UI-->

>[!CONTEXTUALHELP]
>id="acw_fragments_properties"
>title="Propriétés des fragments"
>abstract="Saisissez le libellé du fragment. Si nécessaire, vous pouvez définir d’autres options, telles que le nom interne du fragment, son dossier et une description."

>[!CONTEXTUALHELP]
>id="acw_fragments_type"
>title="Type de fragment de contenu"
>abstract="Sélectionnez le type de fragment que vous souhaitez créer : Les **fragments visuels** sont des blocs visuels prédéfinis que vous pouvez réutiliser dans plusieurs diffusions e-mail ou dans des modèles de contenu. Les **fragments d’expression** sont des expressions prédéfinies disponibles à partir d’une entrée dédiée dans l’éditeur d’expression."

Il y a deux manières de créer des fragments de contenu :

* Créez un fragment à partir de zéro, à l’aide du menu dédié **[!UICONTROL Fragments]**. [Voici comment procéder](#create-from-scratch)
* Lors de la conception de contenu, enregistrez une partie de votre contenu en tant que fragment. [Voici comment procéder](#save-as-fragment)

  >[!NOTE]
  >
  >Cette fonctionnalité n’est disponible que pour les fragments visuels. Les fragments d’expression sont créés exclusivement à partir du menu **Fragments**.

Une fois enregistré, le fragment de contenu peut être utilisé dans une diffusion ou un modèle de contenu.

## Créer un fragment de contenu à partir de zéro {#create-from-scratch}

Pour créer un modèle de contenu à partir de zéro, procédez comme suit.

1. [Accédez à la liste des fragments](#access-manage-fragments) par le biais du menu de gauche **[!UICONTROL Gestion de contenu]** > **[!UICONTROL Fragments]** et sélectionnez **[!UICONTROL Créer un fragment]**.

   ![Écran Liste des fragments présentant l’option Créer un fragment](assets/fragments-list.png)

1. Saisissez le libellé du fragment. Si nécessaire, définissez d’autres options, telles que le nom interne du fragment, son dossier et une description.

1. Choisissez le type de fragment à créer : **Fragment visuel** ou **Fragment d’expression**. [Découvrez les différences entre les fragments visuels et d’expression.](fragments.md)

   ![Écran de création de fragment affichant la sélection du type](assets/fragment-create.png)

   >[!AVAILABILITY]
   >
   >Les fragments visuels nécessitent une mise à jour vers Campaign v8.6.4. Pour en savoir plus, consultez les [notes de mise à jour de la console cliente Campaign v8](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/releases/release-notes).

1. Cliquez sur le bouton **Créer**.

   * Pour les **fragments visuels**, le [concepteur d’e-mail](../email/get-started-email-designer.md) s’affiche. Modifiez le contenu selon vos besoins, comme vous le feriez pour n’importe quel e-mail d’une campagne, puis cliquez sur le bouton **Enregistrer et fermer**. Ajoutez des images, des liens, des champs de personnalisation et du contenu dynamique.

     ![Écran du concepteur d’e-mail pour les fragments visuels](assets/fragment-designer.png)

   * Pour les **fragments d’expression**, l’éditeur d’expression s’ouvre. Utilisez ses fonctionnalités de personnalisation et de création pour créer le contenu, puis cliquez sur **Confirmer**. [Découvrez comment travailler avec l’éditeur d’expression](../personalization/personalize.md).

     ![Écran de l’éditeur d’expression pour les fragments d’expression](assets/fragment-expression.png)

1. Lorsque le contenu est prêt, cliquez sur **Enregistrer**.

Ce fragment de contenu est maintenant prêt à être utilisé lors de la création d’une diffusion ou d’un [modèle de contenu](../content/use-email-templates.md) dans Campaign. Découvrez comment utiliser des fragments d’expression et visuels dans ces sections :
* [Ajout de fragments visuels à vos e-mails](use-visual-fragments.md)
* [Ajout de fragments d’expression à l’éditeur d’expression](use-expression-fragments.md)

## Enregistrer du contenu en tant que fragment visuel {#save-as-fragment}

>[!CONTEXTUALHELP]
>id="acw_fragments_save"
>title="Enregistrer en tant que fragment"
>abstract="Pour enregistrer du contenu en tant que fragment visuel, sélectionnez les éléments à inclure dans le fragment, notamment les champs de personnalisation et le contenu dynamique. Seules les sections adjacentes peuvent être sélectionnées. Les structures vides ou autres fragments de contenu ne peuvent pas être sélectionnés. Le contenu devient ensuite un fragment autonome ajouté à la liste de fragments et accessible à partir du menu dédié. Ce fragment peut être utilisé lors de la création d’un e-mail ou d’un modèle de contenu dans Campaign."

<!--pas vu dans l'UI-->

Tout contenu d’e-mail peut être enregistré en tant que fragment visuel en vue d’une réutilisation ultérieure. Lors de la conception d’un [modèle de contenu](../content/use-email-templates.md) ou d’une diffusion par [e-mail](../email/get-started-email-designer.md), enregistrez une partie du contenu en tant que fragment visuel. Pour ce faire, procédez comme suit :

1. Dans le [Concepteur d’e-mail](../email/get-started-email-designer.md), cliquez sur le bouton **Plus** en haut à droite de l’écran.

1. Sélectionnez **[!UICONTROL Enregistrer en tant que fragment]** à partir du menu déroulant.

   ![Option Enregistrer en tant que fragment dans le Concepteur d’e-mail](assets/fragment-save-as.png)

1. L’écran **[!UICONTROL Enregistrer en tant que fragment]** s’affiche. Sélectionnez les éléments à inclure dans le fragment, notamment les champs de personnalisation et le contenu dynamique.

   >[!CAUTION]
   >
   >Seules les sections adjacentes peuvent être sélectionnées. Les structures vides ou autres fragments de contenu ne peuvent pas être sélectionnés.

   ![Écran Enregistrer en tant que fragment affichant la sélection d’éléments](assets/fragment-save-as-screen.png)

1. Cliquez sur **[!UICONTROL Créer]**. Renseignez le nom du fragment et enregistrez-le.

   ![Écran Enregistrer la confirmation pour les fragments visuels](assets/fragment-save-confirm.png)

   Ce contenu est désormais un fragment autonome ajouté à la [liste de fragments](#manage-fragments) et accessible à partir du menu dédié. Utilisez ce fragment lors de la création d’un [e-mail](../email/get-started-email-designer.md) ou d’un [modèle de contenu](../content/use-email-templates.md) dans Campaign. [Voici comment procéder](../content/use-visual-fragments.md)

>[!NOTE]
>
>Les modifications apportées au nouveau fragment ne sont pas propagées dans l’e-mail ou le modèle d’où elles proviennent. De même, lorsque le contenu d’origine est modifié dans l’e-mail ou le modèle, le nouveau fragment n’est pas modifié.

## Gérer vos fragments de contenu {#manage-fragments}

Vous pouvez modifier, mettre à jour, dupliquer ou supprimer un fragment de contenu de la liste des fragments.

### Modifier et mettre à jour un fragment de contenu {#edit-fragments}

Pour modifier un fragment de contenu, suivez les étapes ci-dessous.

1. Cliquez sur le nom du fragment à modifier dans la liste **[!UICONTROL Fragments]**.
1. Cliquez sur le bouton **Modifier le contenu** pour ouvrir le contenu du fragment.

   ![Bouton Modifier le contenu pour les fragments](assets/fragment-edit-content.png)

1. Effectuez les modifications nécessaires et enregistrez-les.

>[!CAUTION]
>
>Les modifications apportées à un fragment sont propagées aux diffusions ou aux modèles qui l’utilisent.

### Supprimer un fragment de contenu {#delete-fragments}

Pour supprimer un fragment de contenu, procédez comme suit :

1. Accédez à la liste des fragments, puis cliquez sur le bouton **[!UICONTROL Autres actions]** en regard du fragment à supprimer.
1. Cliquez sur **Supprimer** pour confirmer.

   ![Option de suppression dans la liste des fragments](assets/fragment-list-more-actions.png)

>[!CAUTION]
>
>Lors de la suppression d’un fragment, les diffusions et les modèles qui l’utilisent sont mis à jour. Le fragment est supprimé du contenu mais reste référencé. Pour conserver le contenu du fragment dans ces diffusions et modèles, rompez l’héritage avant de supprimer le fragment, [comme décrit dans cette section](use-visual-fragments.md#break-inheritance).

### Archiver un fragment de contenu {#archive}

Vous pouvez supprimer de la liste des fragments les fragments qui ne sont plus pertinents pour votre marque. Pour ce faire, cliquez sur le bouton **[!UICONTROL Autres actions]** en regard du fragment souhaité et sélectionnez **[!UICONTROL Archiver]**. Le fragment est supprimé de la liste des fragments, ce qui empêche les utilisateurs et utilisatrices de l’utiliser dans les futurs e-mails ou modèles.

Pour accéder aux fragments archivés, utilisez le volet de filtrage afin de les afficher. Pour désarchiver un fragment, cliquez sur le bouton **[!UICONTROL Autres actions]** et sélectionnez **[!UICONTROL Désarchiver]**.

![Option de désarchivage pour les fragments](assets/fragment-unarchive.png)

>[!NOTE]
>
>Si vous archivez un fragment utilisé dans un contenu, ce contenu n’est pas affecté.

### Dupliquer un fragment de contenu {#duplicate-fragments}

Vous pouvez facilement dupliquer un fragment de contenu pour en créer un nouveau. Pour dupliquer un fragment existant, procédez comme suit :

1. Accédez à la liste des fragments, puis cliquez sur le bouton **[!UICONTROL Autres actions]** en regard du fragment à dupliquer.
1. Cliquez sur **Dupliquer** pour confirmer.
1. Saisissez le libellé du nouveau fragment et enregistrez les modifications.

   Le fragment est alors ajouté à la liste des fragments de contenu. Modifiez et configurez-le selon vos besoins.