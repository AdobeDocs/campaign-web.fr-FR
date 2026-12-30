---
audience: end-user
title: Ajouter un lien vers la page miroir
description: Découvrez comment ajouter et configurer un lien vers la page miroir.
exl-id: 0c22357f-0465-4fdc-833e-5fda5805fe42
TQID: 'https://experienceleague.adobe.com/iigr3vwibRH-qRbWaTXszxTuJqgdFJG6QEC1T9Z487s'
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
  - id: beb7a3c1-66ab-4786-b879-7621375b3c40
    internal-label: Email marketing
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '440'
ht-degree: 90%
---
# Page miroir {#mirror-page}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment ajouter une version en ligne de votre e-mail en insérant le bloc de personnalisation intégré Lien vers la page miroir , et comment Adobe Campaign contrôle la génération des pages miroir, afin que les destinataires puissent toujours voir le message en cas de problèmes de rendu.

>[!ENDSHADEBOX]

La page miroir est une version en ligne de votre e-mail. Il est recommandé, pour le marketing par e-mail, d’insérer un lien vers la page miroir. Les utilisateurs et utilisatrices peuvent consulter la page miroir d’un e-mail, par exemple en cas de problèmes de rendu ou d’images endommagées dans leur boîte de réception. Il est également recommandé de fournir une version en ligne pour des raisons d’accessibilité ou pour encourager le partage sur les réseaux sociaux.

La page miroir générée par Adobe Campaign contient toutes les données de personnalisation.

![Exemple de lien miroir dans un e-mail](assets/mirror-page-link.png){width="600"}

## Ajouter un lien vers la page miroir {#link-to-mirror-page}

Dans Adobe Campaign, insérez un lien vers la page miroir dans le contenu de l’e-mail à l’aide du **bloc de personnalisation** dédié. Le bloc de personnalisation intégré **Lien vers la page miroir** insère le code suivant dans le contenu de votre e-mail : `<%@ include view='MirrorPage' %>`.

Pour ajouter un lien vers une page miroir dans l’e-mail, procédez comme suit :

1. Sélectionnez un élément (texte ou image) et cliquez sur **[!UICONTROL Insérer un lien]** dans la barre d’outils contextuelle.

   ![Barre d’outils contextuelle affichant l’option Insérer un lien](assets/message-tracking-mirror-page.png){zoomable="yes"}

1. Sélectionnez l’icône **[!UICONTROL Ajouter une personnalisation]** pour accéder au menu de personnalisation.

   ![Menu Personnalisation dans Adobe Campaign](assets/message-tracking-mirror-page_2.png){zoomable="yes"}

1. Dans le menu **[!UICONTROL Fragments]**, sélectionnez **[!UICONTROL URL de la page miroir]** et cliquez sur **[!UICONTROL Ajouter]**. [Découvrez comment utiliser les fragments d’expression.](../content/use-expression-fragments.md)

   ![Option URL de page miroir dans le menu Fragments](assets/message-tracking-mirror-page_3.png){zoomable="yes"}

La page miroir est automatiquement créée.

Une fois l’e-mail envoyé, les personnes destinataires qui cliquent sur le lien de la page miroir voient le contenu de l’e-mail s’afficher dans leur navigateur web par défaut.

Par défaut, la période de conservation d’une page miroir est de **60 jours**. Une fois ce délai écoulé, la page miroir n’est plus disponible.

>[!CAUTION]
>
>* Les liens de pages miroir sont générés automatiquement et ne peuvent pas être modifiés. Ils contiennent toutes les données personnalisées chiffrées requises pour afficher l’e-mail original. L’utilisation d’attributs personnalisés avec des valeurs élevées peut générer de longues URL de pages miroir. Cela peut empêcher le lien de fonctionner dans les navigateurs web qui imposent des limites de longueur d’URL.
>
>* Dans le BAT envoyé aux profils de test, le lien vers la page miroir est inactif. Il n’est actif que dans les messages finaux.

## Génération de la page miroir {#mirror-page-generation}

Par défaut, Adobe Campaign génère automatiquement la page miroir si le contenu de l’e-mail n’est pas vide et contient un lien vers la page miroir (également appelé Lien miroir).

Contrôlez le mode de génération de la page miroir de l’e-mail via les options disponibles dans les propriétés de la diffusion. [En savoir plus](../advanced-settings/delivery-settings.md#mirror)