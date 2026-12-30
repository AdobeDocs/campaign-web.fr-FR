---
audience: end-user
title: Ajouter des fragments visuels à vos e-mails
description: Découvrir comment ajouter des fragments visuels à vos e-mails
badge: label="Disponibilité limitée"
exl-id: 6d6f38f9-9d3e-47cb-beb8-177b5a5d8306
TQID: 'https://experienceleague.adobe.com/0ToLS9KSS60CgXGExzD633W-tSMQy3aOAX2byjsw-ck'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '661'
ht-degree: 94%
---
# Ajout de fragments visuels à vos e-mails {#use-visual-fragments}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment insérer des blocs visuels réutilisables dans des e-mails ou des modèles avec le Designer d’e-mail, utiliser des fragments en lecture seule et rompre l’héritage, afin de pouvoir modifier le contenu des fragments indépendamment lorsque votre e-mail en a besoin.

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>Cette fonctionnalité nécessite une mise à jour vers Campaign v8.6.4. Pour en savoir plus, consultez les [notes de mise à jour de la console cliente Campaign v8](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/releases/release-notes).

Dans l’interface de Campaign Web, les **fragments visuels** sont des blocs visuels prédéfinis que vous pouvez réutiliser dans plusieurs [diffusions par e-mail](../email/get-started-email-designer.md) ou dans des [modèles de contenu](../content/use-email-templates.md). Découvrez comment créer et gérer des fragments de contenu dans [cette section](fragments.md).

![Représentation visuelle de fragments visuels utilisés](assets/do-not-localize/fragments.gif)

## Utiliser un fragment visuel {#use-fragment}

>[!CONTEXTUALHELP]
>id="acw_fragments_details"
>title="Options des fragments"
>abstract="Ce volet fournit des options relatives au fragment sélectionné. Il vous permet de choisir les appareils sur lesquels vous souhaitez que le fragment s’affiche et d’ouvrir le contenu de ce fragment. Utilisez l’onglet **[!UICONTROL Styles]** pour personnaliser davantage votre fragment. Vous pouvez également rompre l’héritage avec le fragment visuel d’origine."

<!-- pas vu dans l'UI-->

Pour insérer un fragment visuel dans le contenu d’un e-mail, procédez comme suit :

1. Ouvrez un contenu d’e-mail ou de modèle à l’aide du [Concepteur d’e-mail](../email/get-started-email-designer.md).

1. Sélectionnez l’icône **[!UICONTROL Fragments]** dans le rail de gauche.

   ![Capture d’écran montrant l’icône Fragments dans l’interface du concepteur d’e-mail](assets/fragments-in-designer.png)

1. La liste de tous les fragments visuels créés sur le sandbox actuel s’affiche. Vous pouvez ainsi :

   * Recherchez un fragment spécifique en saisissant son libellé.
   * Triez les fragments par ordre croissant ou décroissant.
   * Modifiez l’affichage des fragments (mode Carte ou Liste).

   >[!NOTE]
   >
   >Les fragments sont triés par date de création. Les fragments récemment ajoutés apparaissent en premier dans la liste.

   Si des fragments visuels ont été modifiés ou ajoutés pendant que vous modifiez votre contenu, cliquez sur l’icône **Actualiser** pour mettre à jour la liste en incluant les dernières modifications.

1. Faites glisser un fragment visuel de la liste et déposez-le dans la zone où vous souhaitez l’insérer. Comme tout autre composant, vous pouvez déplacer le fragment dans votre contenu.

1. Sélectionnez le fragment pour afficher ses options dans le volet de droite.

   ![Capture d’écran montrant les options de fragment dans le volet de droite](assets/fragment-right-pane.png)

   Dans l’onglet **[!UICONTROL Paramètres]** vous pouvez effectuer les actions suivantes :

   * Sélectionner les appareils sur lesquels vous souhaitez que le fragment s’affiche.
   * Cliquer sur le bouton **Modifier le contenu** pour ouvrir le contenu de ce fragment. [En savoir plus](../content/fragments.md#edit-fragments)

     Vous pouvez personnaliser davantage votre fragment à l’aide de l’onglet **[!UICONTROL Styles]**.

1. Si nécessaire, désactivez l’héritage avec le fragment visuel d’origine. [En savoir plus](#break-inheritance)

   Vous pouvez également supprimer le fragment de votre contenu ou le dupliquer. Vous pouvez effectuer ces actions directement à partir du menu contextuel qui s’affiche au-dessus du fragment.

1. Ajoutez autant de fragments visuels que vous le souhaitez et **[!UICONTROL enregistrez]** vos modifications.

### Fragment visuel en mode lecture seule {#fragment-readonly}

Des droits d’accès peuvent s’appliquer aux fragments visuels.

Si vous ne disposez pas de l’autorisation de modification pour un fragment visuel spécifique, le modèle de contenu s’affiche en **lecture seule**. Dans ce cas, le bouton **[!UICONTROL Modifier le contenu]** est remplacé par le bouton **[!UICONTROL Afficher le contenu]**, ce qui vous permet d’afficher le fragment, mais sans apporter de modifications.

![Capture d’écran montrant un fragment visuel en lecture seule](assets/fragment-readonly.png){zoomable="yes"}

Comme illustré ci-dessous, toutes les icônes des fonctionnalités sont désactivées, ce qui limite l’interaction à l’affichage uniquement.

![Capture d’écran montrant les icônes des fonctionnalités désactivées en lecture seule](assets/fragment-readonly-view.png){zoomable="yes"}

## Rompre l’héritage {#break-inheritance}

Lorsque vous modifiez un fragment visuel, les modifications sont synchronisées et automatiquement propagées à toutes les diffusions e-mail et à tous les modèles de contenu contenant ce fragment.

Par défaut, les fragments sont synchronisés lorsqu’ils sont ajoutés à un e-mail ou à un modèle de contenu.

Vous pouvez toutefois rompre l’héritage du fragment d’origine. Dans ce cas, le contenu du fragment est copié dans la conception actuelle et les modifications ne sont plus synchronisées.

Pour désactiver l’héritage, procédez comme suit :

1. Sélectionnez le fragment visuel.

1. Cliquez sur l’icône Déverrouiller dans la barre d’outils contextuelle.

   ![Capture d’écran montrant l’icône Déverrouiller pour désactiver l’héritage](assets/fragment-break-inheritance.png)

1. Ce fragment devient alors un élément autonome qui n’est plus lié au fragment d’origine. Modifiez-le comme tout autre composant de contenu de votre contenu. [En savoir plus](../email/content-components.md)