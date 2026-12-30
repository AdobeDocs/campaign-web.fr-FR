---
audience: end-user
title: Utiliser un groupe de recouvrements
description: Découvrez comment utiliser un groupe de recouvrements pour votre diffusion dans l’interface d’utilisation de Campaign Web.
exl-id: 48c34581-8825-4798-b24e-c462303f7645
TQID: 'https://experienceleague.adobe.com/FLW4wHKHcUeZNDnlwmOSR344jNm8yLwOYtVXnnNWE2w'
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
source-wordcount: '469'
ht-degree: 91%
---
# Utiliser un groupe de recouvrements {#trap-group}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment travailler avec des groupes pièges qui ajoutent des destinataires en dehors de vos critères de ciblage, interprètent leur comportement de création de rapports et incluent des profils de test dans une diffusion par sélection ou condition, afin de vérifier la distribution et de protéger votre liste de diffusion.

>[!ENDSHADEBOX]

Un **[!UICONTROL groupe de recouvrements]** (également appelé **[!UICONTROL liste de contrôle]**) est utilisé pour inclure des adresses spécifiques dans vos diffusions afin de surveiller et vérifier le processus de distribution en ciblant les profils qui ne correspondent pas aux critères de ciblage définis. Ainsi, les personnes destinataires qui n’entrent pas dans le cadre de la diffusion peuvent la recevoir, comme toute autre personne destinataire cible.

Un **[!UICONTROL groupe de recouvrements]** est un groupe **[!UICONTROL d’adresses de contrôle]**, appelé **[!UICONTROL Profil de test]** sur l’interface d’utilisation de Campaign Web.

## Pourquoi utiliser un groupe de recouvrements ? {#why-trap-group}

Vous pouvez utiliser un **[!UICONTROL groupe de recouvrements]** dans les cas suivants :

1. **En tant que BAT** : chaque personne membre du **[!UICONTROL groupe de recouvrements]** reçoit la diffusion comme si elle faisait partie de l’audience.

1. **Pour protéger votre liste de publipostage** : en recevant ce que l’audience recevra, chaque **[!UICONTROL profil de test]** du **[!UICONTROL groupe de recouvrements]** sera informé si la liste de publipostage est utilisée par un tiers.

>[!NOTE]
>
>Outre [l’envoi d’épreuves lors de la création de la diffusion](../email/create-email.md#preview-test) et depuis [la population témoin](control-group.md), l’ajout d’un groupe de recouvrements est un bon moyen de tester votre audience.

## À propos des groupes de recouvrements {#about-trap-group}

Les profils de test sont automatiquement exclus des rapports sur les statistiques de diffusions suivants : **Clics**, **Ouvertures**, **Désinscriptions**. Les rapports ne portent que sur l’audience réelle.

Pour une diffusion par e-mail, seule l’adresse e-mail est requise pour le **[!UICONTROL groupe de recouvrements]**. La personnalisation des autres champs est renseignée de manière aléatoire par Campaign.

## Ajouter un groupe de recouvrements à une diffusion {#trap-group-in-delivery}

Pour configurer un **[!UICONTROL groupe de recouvrements]**, accédez aux paramètres **[!UICONTROL Audience]** de votre diffusion. Vous avez ensuite deux possibilités :

* [Sélectionner des profils de test](#select-test-profiles)
* [Créer une condition](#create-condition)

[Copie d’écran de l’interface Paramètres du groupe de pièges](assets/trap-group.png){zoomable="yes"}

### Sélectionner des profils de test {#select-test-profiles}

Lorsque vous choisissez **Sélectionner les profils de test**, utilisez le bouton **Ajouter un ou plusieurs profils de test** comme illustré ci-dessous :

[Copie d’écran du bouton Ajouter un profil de test](assets/trap-no-test-profile.png){zoomable="yes"}

Lorsque vous cliquez sur le bouton, vous pouvez accéder aux profils de test à ajouter à votre **[!UICONTROL groupe de recouvrements]**. Sélectionnez ceux que vous souhaitez utiliser.

Vous pouvez également créer de nouveaux profils de test. [En savoir plus](#create-seed)

[Copie d’écran de l’interface Sélectionner les profils de test](assets/trap-select-test-profiles.png){zoomable="yes"}

Après avoir confirmé vos profils de test, vérifiez que le nombre correct apparaît sous **[!UICONTROL Groupe de recouvrements]**.

[Copie d’écran de la confirmation du groupe de pièges](assets/trap-check.png){zoomable="yes"}

### Créer une condition {#create-condition}

Avec l’option **[!UICONTROL Créer une condition]**, créez une requête pour définir les profils de test que vous souhaitez utiliser :

[Copie d’écran de l’interface Créer une condition](assets/trap-create-condition.png){zoomable="yes"}

Votre requête s’affiche sous **[!UICONTROL Groupe de recouvrements]**.

[Copie d’écran de l’affichage des requêtes du groupe de pièges](assets/trap-custom.png){zoomable="yes"}

## Créer un profil de test {#create-seed}

Vous pouvez créer un **[!UICONTROL profil de test]** depuis le dossier **[!UICONTROL Explorateur]** > **[!UICONTROL Ressources]** > **[!UICONTROL Gestion de campagnes]** > **[!UICONTROL Membres de contrôle]**.

[Copie d’écran de la navigation Créer un profil de test](assets/trap-create.png){zoomable="yes"}

Configurez tous les paramètres de votre **[!UICONTROL profil de test]** comme pour n’importe quel profil :

[Copie d’écran de la configuration du profil de test](assets/trap-create-contact.png){zoomable="yes"}