---
title: Gérer un compte externe
description: Découvrir comment configurer des comptes externes
exl-id: 52b4ec99-4f55-4e0b-8a54-b25058d97b02
TQID: 'https://experienceleague.adobe.com/YS9Wajit0WQlARuXk-6m0cTI87bUjAOfDIkRH-ahV7E'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '248'
ht-degree: 85%
---
# Créer un compte externe {#create-external-account}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer un compte externe en choisissant son libellé et son type, configurez des informations d&#39;identification et des options supplémentaires, puis testez la connexion afin de vérifier votre configuration avant de l&#39;enregistrer.

>[!ENDSHADEBOX]

Pour créer un compte externe, procédez comme suit. Les paramètres de configuration spécifiques dépendent du type de compte externe que vous créez.

1. Dans le menu du volet de gauche, sélectionnez **[!UICONTROL Comptes externes]** sous **[!UICONTROL Administration]**.

1. Cliquez sur **[!UICONTROL Créer un compte externe]**.

   ![Capture d’écran montrant l’option de création d’un compte externe dans l’interface utilisateur web.](assets/external_account_create_1.png)

1. Saisissez votre **[!UICONTROL Libellé]** et sélectionnez le **[!UICONTROL Type]** de votre compte externe.

   * [Types spécifiques à Campaign](external-account.md)
   * [Intégration de solution Adobe](integration-external-account.md)
   * [Transférer des données](transfer-external-account.md)
   * [Base de données externe](external-account-database.md)

   ![Capture d&#39;écran montrant les champs permettant de saisir le libellé et de sélectionner le type de compte externe.](assets/external_account_create_2.png)

1. Cliquez sur **[!UICONTROL Créer]**.

1. Dans la liste déroulante **[!UICONTROL Options supplémentaires]**, vous pouvez modifier le **[!UICONTROL Nom interne]** ou le chemin du **[!UICONTROL Dossier]** si nécessaire.

   ![Capture d’écran montrant des options supplémentaires pour la configuration du nom interne et du chemin de dossier.](assets/external_account_create_3.png)

1. Activez l&#39;option **[!UICONTROL Exporter automatiquement dans les packages]** pour exporter automatiquement les données gérées par ce compte externe.<!--Exported where??-->

   ![Capture d’écran montrant l’option permettant d’activer l’exportation automatique dans les packages.](assets/external_account_create_exported.png)

1. Dans la section **[!UICONTROL Détails]**, configurez l’accès au compte en spécifiant des informations d’identification selon le type de compte externe choisi. [En savoir plus](#bounce)

1. Cliquez sur **[!UICONTROL Tester la connexion]** pour vérifier que votre configuration est correcte.

1. Dans le menu **[!UICONTROL Plus...]**, dupliquez ou supprimez votre compte externe.

   ![Capture d’écran montrant le menu Plus avec des options pour dupliquer ou supprimer le compte externe.](assets/external_account_create_4.png)

1. Une fois la configuration effectuée, cliquez sur **[!UICONTROL Enregistrer]**.
