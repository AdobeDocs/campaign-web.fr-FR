---
audience: end-user
title: Utiliser l’activité de workflow Déduplication
description: Découvrez comment utiliser l’activité de workflow Déduplication.
exl-id: 8efdc140-6cae-430d-b585-ff581993ff60
TQID: 'https://experienceleague.adobe.com/gpvGRMzvpKR3yi3yUiUe9NJPt-FR2FO-qzbhFsBd6ms'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '869'
ht-degree: 78%
---
# Déduplication {#deduplication}

>[!CONTEXTUALHELP]
>id="acw_orchestration_deduplication_fields"
>title="Champs pour identifier les doublons"
>abstract="Dans la section **Champs pour identifier les doublons**, cliquez sur le bouton **Ajouter un attribut** pour indiquer les champs pour lesquels des valeurs identiques permettent d’identifier les doublons, par exemple : adresse e-mail, prénom, nom, etc. L’ordre des champs permet de spécifier ceux à traiter en premier."

>[!CONTEXTUALHELP]
>id="acw_orchestration_deduplication"
>title="Activité Déduplication"
>abstract="La **déduplication** supprime les doublons dans les résultats des activités entrantes. Elle est principalement utilisée à la suite des activités de ciblage et avant les activités utilisant les données ciblées. Lorsque plusieurs transitions entrantes sont disponibles, utilisez la section **Ensembles à joindre** pour sélectionner celles à connecter à l’activité."

>[!CONTEXTUALHELP]
>id="acw_orchestration_deduplication_sets"
>title="Ensembles à joindre"
>abstract="Cochez les activités précédentes que vous souhaitez connecter en tant que transitions entrantes de l’activité **Déduplication**. Les activités sélectionnées sont ensuite connectées à l’activité **Déduplication**. Cette section s’affiche uniquement lorsque plusieurs transitions entrantes peuvent être connectées à l’activité."

>[!CONTEXTUALHELP]
>id="acw_orchestration_deduplication_complement"
>title="Générer un complément"
>abstract="Vous pouvez générer une transition sortante supplémentaire avec la population restante, qui a été exclue en tant que doublon. Pour ce faire, activez l’option **Générer un complément**."

>[!CONTEXTUALHELP]
>id="acw_orchestration_deduplication_settings"
>title="Paramètres de déduplication"
>abstract="Pour supprimer des doublons dans les données entrantes, définissez la méthode de déduplication dans les champs ci-dessous. Par défaut, un seul enregistrement est conservé. Sélectionnez également le mode de déduplication en fonction d’une expression ou d’un attribut. Par défaut, l’enregistrement à conserver en dehors des doublons est sélectionné de manière aléatoire."

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment supprimer les enregistrements en double des populations entrantes avec la déduplication, configurer la manière dont les doublons sont identifiés et conservés, et conserver les profils exclus dans une audience réutilisable, comme illustré dans un exemple.

>[!ENDSHADEBOX]

L’activité **Déduplication** est une activité de **ciblage**. Cette activité supprime les doublons dans les résultats des activités entrantes, tels que les profils dupliqués dans la liste des destinataires. L’activité **Déduplication** est généralement utilisée à la suite des activités de ciblage et avant les activités utilisant les données ciblées.

L’activité prend en charge plusieurs transitions entrantes. Lorsque plusieurs transitions entrantes sont disponibles, utilisez la section **Ensembles à joindre** dans les propriétés de l’activité pour sélectionner celles à connecter à l’activité. Les transitions sélectionnées sont ensuite liées à la **déduplication** dans la zone de travail du workflow.

## Configurer l’activité Déduplication {#deduplication-configuration}

Pour configurer l’activité **Déduplication**, procédez comme suit :

![Processus de configuration de la déduplication des workflows](../assets/workflow-deduplication.png)

1. Ajoutez une activité **Déduplication** à votre workflow.

1. Dans la section **Ensembles à joindre**, cochez les activités précédentes que vous souhaitez connecter en tant que transitions entrantes de l’activité de **Déduplication**. Les activités sélectionnées sont ensuite liées à la **déduplication** dans la zone de travail du workflow. Utilisez le champ **Ensemble principal** pour définir la transition entrante de référence. Les enregistrements des autres ensembles sont comparés à l’ensemble principal pour identifier les doublons.

   >[!NOTE]
   >
   >Cette section ne s’affiche que lorsque plusieurs transitions entrantes sont disponibles.

1. Dans la section **Champs pour identifier les doublons**, cliquez sur le bouton **Ajouter un attribut** pour indiquer les champs pour lesquels des valeurs identiques permettent d’identifier les doublons, par exemple : adresse e-mail, prénom, nom, etc. L’ordre des champs permet de spécifier ceux à traiter en premier. [Découvrez comment sélectionner des attributs et les ajouter aux favoris](../../get-started/attributes.md).

1. Dans la section **Paramètres de déduplication**, sélectionnez le nombre de **Doublons à conserver** uniques. La valeur par défaut de ce champ est 1. La valeur 0 conserve tous les doublons.

   Par exemple, si des enregistrements A et B sont considérés comme des doublons d’un enregistrement Y, et qu’un enregistrement C est considéré comme un doublon d&#39;un enregistrement Z :

   * Si la valeur du champ est 1 : seuls les enregistrements Y et Z sont conservés.
   * Si la valeur du champ est 0 : tous les enregistrements sont conservés.
   * Si la valeur du champ est 2 : les enregistrements C et Z sont conservés et deux enregistrements parmi A, B et Y sont conservés, au hasard ou en fonction de la méthode de déduplication choisie.

1. Sélectionnez la **méthode de déduplication** à utiliser :

   * **[!UICONTROL Sélection aléatoire]** : sélectionne au hasard parmi les doublons l’enregistrement à conserver.
   * **[!UICONTROL En utilisant une expression]** : conserve les enregistrements dont l&#39;expression spécifiée a la plus petite ou la plus grande valeur. Saisissez l’**[!UICONTROL Expression]**, puis choisissez l’ordre **[!UICONTROL Tri]** : **[!UICONTROL Croissant (valeurs les plus petites en premier)]** ou **[!UICONTROL Décroissant (valeurs les plus grandes en premier)]**.
   * **[!UICONTROL Valeur non vide]** : conserve les enregistrements pour lesquels l&#39;expression n&#39;est pas vide.
   * **[!UICONTROL En suivant une liste de valeurs]** : définit la priorité d’enregistrement en faisant correspondre une ou plusieurs valeurs pour un attribut ou une expression. Cliquez sur **[!UICONTROL Ajouter un attribut]** pour ajouter un attribut. Pour chaque attribut :

     * Dans le champ **[!UICONTROL Attribut]**, sélectionnez l’attribut ou créez une expression.
     * Cliquez sur **[!UICONTROL Ajouter une valeur]** pour créer la liste ordonnée de valeurs à prioriser.
     * Utilisez la liste déroulante **[!UICONTROL Trier pour d&#39;autres valeurs]** pour choisir comment trier les valeurs qui ne figurent pas dans la liste, par exemple **[!UICONTROL Indifférent (aléatoire)]**.

     Lorsque plusieurs attributs sont définis, le premier est utilisé comme critère de tri principal, et les attributs suivants agissent comme des disjoncteurs, dans l’ordre.

1. Cochez l’option **Générer le complément** si vous souhaitez exploiter la population restante. Le complémentaire est constitué de tous les doublons. Une transition supplémentaire sera alors ajoutée à l’activité.

## Exemple {#deduplication-example}

Dans l’exemple suivant, utilisez une activité Déduplication pour exclure les doublons de la cible avant l’envoi d’une diffusion. Les profils dupliqués identifiés sont ajoutés à une audience dédiée qui peut être réutilisée si nécessaire. Choisissez l’adresse **e-mail** pour identifier les doublons. Conservez une entrée et sélectionnez la méthode de déduplication **aléatoire**.

![Exemple d’une activité de déduplication dans un workflow](../assets/workflow-deduplication-example.png)