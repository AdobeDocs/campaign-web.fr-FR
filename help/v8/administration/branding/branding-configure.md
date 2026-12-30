---
title: Branding
description: Découvrir comment configurer votre marque
audience: administration
context-tags: branding,overview;branding,main
role: Admin
level: Experienced
exl-id: 7afc802d-e90c-48c8-aa04-3ea543dfdfbc
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '846'
ht-degree: 95%
---
# Configurer des marques {#branding-configure}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer ou modifier des marques dans l’interface utilisateur web, définir les attributs d’identité et de tracking e-mail, et configurer le branding pour les instances de messagerie transactionnelle et en temps réel, afin de gérer les paramètres de marque de manière centralisée.

>[!ENDSHADEBOX]

Les administrateurs et administratrices techniques peuvent créer et gérer plusieurs marques directement à partir de l’interface d’utilisation web. Vous pouvez ainsi définir tous les éléments qui constituent votre identité de marque, y compris les logos et même les paramètres de tracking e-mail.

>[!NOTE]
>
>Cette fonctionnalité nécessite le package de branding sur votre instance. Contactez votre représentant ou représentante Adobe si le menu **Branding** ne s’affiche pas.

## Créer ou modifier une marque {#create-edit-brand}

>[!CONTEXTUALHELP]
>id="acw_branding_create"
>title="Créer une marque"
>abstract="Cliquez sur **Créer une marque** pour définir une nouvelle identité de marque. Renseignez les détails de la marque dans les onglets de configuration, puis cliquez sur **Créer une marque** pour enregistrer. La marque peut désormais être associée à des modèles de diffusion et à des diffusions autonomes."

Pour créer une nouvelle marque, suivez les étapes suivantes :

1. Accédez à **[!UICONTROL Administration > Branding]** dans le menu de gauche, ou à **[!UICONTROL Administration > Plateforme > Branding]** dans l’**[!UICONTROL Explorateur]**.

1. Cliquez sur le bouton **[!UICONTROL Créer une marque]** situé au-dessus de la liste.

   ![Copie d’écran montrant la création de la marque](assets/branding-create.png)

1. Renseignez les détails de la marque dans les différentes sections. Chaque champ est décrit dans la section [Attributs de marque](#brand-attributes) ci-dessous.

   ![Copie d’écran montrant les champs de la création de la marque](assets/branding-create2.png)

1. Cliquez sur **[!UICONTROL Créer une marque]** pour enregistrer. La marque peut désormais être associée aux modèles de diffusion et aux diffusions autonomes. [Découvrez comment attribuer une marque](branding-assign.md).

Pour modifier une marque existante, sélectionnez-la dans la liste, mettez à jour les champs et enregistrez vos modifications.

## Attributs de la marque {#brand-attributes}

Une **[!UICONTROL marque]** est configurée en quatre sections : **[!UICONTROL Identité]**, **[!UICONTROL Configurations de marque]**, **[!UICONTROL Paramètres d’en-tête d’e-mail]** et **[!UICONTROL Paramètres de suivi des URL]**.

### Identité {#identity}

La section **[!UICONTROL Identité]** vous permet de définir et de personnaliser votre marque.

![Copie d’écran affichant l’onglet Identité lors de la création d’une marque](assets/branding-create3.png)

Cette section contient les champs suivants :

* **[!UICONTROL Nom de la marque]** : nom de votre marque. Ce champ est obligatoire.
* **[!UICONTROL Libellé]** : libellé visible dans l’interface.
* **[!UICONTROL ID]** : identifiant interne généré automatiquement. Vous pouvez le modifier. Seuls les lettres, les chiffres et les traits de soulignement sont autorisés. Les caractères spéciaux sont remplacés par des traits de soulignement.
* **[!UICONTROL URL du logo]** : URL de l’image du logo de la marque.
* **[!UICONTROL URL du site web]** et **[!UICONTROL Libellé du site web]** : URL du site web et libellé associés à la marque.


### Configurations de la marque {#brand-configs}

Dans la section **[!UICONTROL Configurations de marque]**, vous définissez les protocoles de sous-domaine et d’URL utilisés pour le suivi et l’accès aux pages de destination.

![Copie d’écran montrant l’onglet Configurations de marque](assets/branding-create4.png)

Cette section contient les champs suivants :

* **[!UICONTROL Sous-domaine de marque]** : URL de sous-domaine spécifique à cette marque, demandée pour délégation à partir d’Adobe.
* **[!UICONTROL Protocole d’URL de tracking]**, **[!UICONTROL Protocole d’URL de page miroir]** et **[!UICONTROL Protocole d’URL d’application]** : protocole utilisé pour chaque type d’URL (par exemple, **Sécurisé (https)**).

>[!NOTE]
>
>La configuration des serveurs de suivi, de mise en miroir et d’application est stockée dans des comptes externes distincts associés au routage. Ces paramètres sont appliqués pendant l’approvisionnement et ne doivent pas être modifiés. Pour afficher les URL, accédez à l’onglet **[!UICONTROL Préfixes de branding]** à partir de votre compte externe.

### Paramètres d&#39;en-tête des emails {#header-param}

Les **[!UICONTROL paramètres d’en-tête des e-mails]** vous permettent de personnaliser ce que les destinataires verront dans la section d’en-tête de vos campagnes.

![Copie d’écran affichant l’onglet Paramètres d’en-tête avec les champs d’en-tête des e-mails](assets/branding-create5.png)

Cette section contient les champs suivants :

* **[!UICONTROL Expéditeur (adresse e-mail)]** : adresse e-mail de la marque.
* **[!UICONTROL Expéditeur (nom)]** : nom de la marque.
* **[!UICONTROL Adresse de réponse (adresse e-mail)]** : adresse e-mail à laquelle le client ou la cliente peut répondre.
* **[!UICONTROL Réponse (nom)]** : nom d’affichage des réponses.
* **[!UICONTROL Erreur (adresse e-mail)]** : adresse e-mail à utiliser en cas d’erreur.

<!--
>[!IMPORTANT]
>
>After having updated the header parameters of the emails, if the name and email address of the sender have not changed in the email created from the template, check the template's advanced settings.
-->

### Paramètres du tracking d’URL {#tracking-param}

La section **[!UICONTROL Paramètres du tracking d’URL]** vous permet d’améliorer le tracking des URL en définissant des paramètres supplémentaires pour l’intégration aux outils d’analyse web tels qu’Adobe Analytics et Google Analytics.

![Copie d’écran affichant les paramètres de tracking d’URL dans l’onglet Paramètres d’en-tête](assets/branding-create6.png)

Cette section contient les champs suivants :

* **[!UICONTROL Paramètres d’URL supplémentaires]** : ajoutez des paramètres supplémentaires en tant que paires clé-valeur, ainsi que leurs conditions d’applicabilité. Chaque nom de paramètre doit être unique et renseigné, et chaque valeur de paramètre doit être complétée. La condition d’applicabilité peut être vide, mais aucune de ces valeurs ne peut inclure de balises JST.

* **[!UICONTROL Liste autorisée de noms de domaine]** : ajoutez des noms de domaine ou des expressions régulières pour correspondre aux URL où des paramètres de suivi seront ajoutés.

**Exemple :** une URL suivie telle que `https://www.luma.com` devient `https://www.luma.com/?age=21&deliveryName=DM101` lorsque les paramètres supplémentaires `age=21` et `deliveryName=DM101` sont configurés pour ce domaine.

## Configurer le branding pour les messages transactionnels {#branding-transactional-config}

>[!IMPORTANT]
>
>Cette section s’applique uniquement aux messages transactionnels (Message Center).
>
>Bien que les fonctionnalités transactionnelles soient disponibles dans l’interface d’utilisation d’Adobe Campaign Web, les étapes de vérification ci-dessous doivent être effectuées dans la console cliente de Campaign v8 (instance de pilotage).

Si vous utilisez la messagerie transactionnelle (Message Center) avec le branding, une configuration supplémentaire est nécessaire.

### Formules de tracking des instances en temps réel

Lorsque le branding est activé sur une instance de pilotage en temps réel (RT), des options de tracking spécifiques sont utilisées pour gérer les formules de tracking. Ces formules sont configurées de manière centralisée sur l’instance de pilotage en temps réel plutôt qu’individuellement sur chaque instance d’exécution en temps réel.

Les options suivantes définissent les formules de tracking utilisées par les diffusions en temps réel :

* **`NmsTracking_RT_ClickFormula`** : indique la formule utilisée pour le suivi des clics sur les instances en temps réel.

* **`NmsTracking_RT_OpenFormula`** : indique la formule utilisée pour le suivi des ouvertures sur les instances en temps réel.

Si votre implémentation nécessite des formules de tracking personnalisées pour les messages transactionnels, utilisez l’option ci-dessous :

* **`Branding_RT_ListXtkOptions_toPublish`** : listez ici les noms des options XTK pour vos formules personnalisées (séparées par des virgules). Cela permet de s’assurer que les diffusions en temps réel peuvent appliquer les formules de tracking personnalisées.
