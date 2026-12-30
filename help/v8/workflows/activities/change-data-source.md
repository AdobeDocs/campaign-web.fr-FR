---
audience: end-user
title: Utiliser l’activité de workflow Modifier la source de données
description: Découvrez comment utiliser l’activité de workflow Modifier la source de données.
exl-id: 4dd28746-7bc7-49fc-91ac-3312af02ef45
TQID: 'https://experienceleague.adobe.com/fJB0PL8T0B6A8aIFuLp8prh6-l28GQACQT91YR8hrBo'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '431'
ht-degree: 91%
---
# Modifier la source de données {#change-data-source}

>[!CONTEXTUALHELP]
>id="acw_orchestration_change_data_source"
>title="Modifier la source de données"
>abstract="L’activité **Modifier la source de données** vous permet de sélectionner une autre source de données pour la table de travail de votre workflow."

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment utiliser Modifier la source de données pour traiter la table de travail du workflow dans une autre base de données, configurer l’activité et suivre un exemple ciblant les clients VIP afin de gérer les données de vos bases de données.

>[!ENDSHADEBOX]

L’activité **Modifier la source de données** est une activité de **ciblage**. Cette activité permet de modifier la source de données utilisée par la table de travail de votre workflow. Vous bénéficiez ainsi d’une plus grande flexibilité grâce à la gestion des données dans vos différentes bases de données et à l’amélioration des performances.

Dans les workflows, les données véhiculées d’une activité à l’autre via les transitions sont stockées dans une **table de travail** temporaire. Par défaut, les tables de travail sont créées dans la même base de données que la source des données traitées. Par exemple, lors de l’interrogation de la table « Profils » stockée dans la base de données cloud, une table de travail est créée sur la même base de données cloud.

Dans certains cas, les données ne sont pas disponibles dans la base de données actuelle ou ne sont pas suffisamment efficaces pour effectuer des opérations unitaires. Vous devrez peut-être donc forcer le workflow à utiliser une autre base de données pour effectuer ces opérations en ajoutant une activité **[!UICONTROL Modifier la source de données]**.

Des informations détaillées sur l’architecture de Campaign sont disponibles dans la [documentation de Campaign v8 (console cliente)](https://experienceleague.adobe.com/docs/campaign/campaign-v8/config/architecture/architecture.html?lang=fr).

>[!IMPORTANT]
>
>Notez que les activités **[!UICONTROL Changer la dimension]** et **[!UICONTROL Modifier la source de données]** ne doivent pas être ajoutées sur une même ligne. Si vous devez utiliser les deux activités consécutivement, incluez une activité **[!UICONTROL Enrichissement]** entre les deux. Cela garantit une bonne exécution et évite les erreurs et conflits potentiels.

>[!NOTE]
>
>L’activité **Modifier la source de données** peut traiter un maximum d’un million d’enregistrements par exécution. Contactez votre représentant ou représentante Adobe si vous avez besoin d’augmenter cette limite.

<!--

Let's say you want to send VIP customers a unique offer code that they can redeem on your online store. To do this, you need to:

1. Query VIP customers on the "Profiles" table located on the Cloud database,
1. Retrieve an offer code for each targeted profile through API calls,
1. Update each profile with the assigned offer code,
1. Send an email to the profiles with their offer code.

In this situation, it is recommended to execute the offer code assignment operation on the local database, which is better suited for unitary operations. To do this, you need to add a **[!UICONTROL Change data source]** activity before the operation in order to execute it on the Campaign local database.

Before executing the operation, the working table is copied to the local database so that the operation can run there. Once done, the system detects that the profiles that we want to update are on another location. The data is therefore automatically copied back to the Cloud database where the "Profiles" table is located.
-->

## Configurer l’activité Modifier la source de données {#configure}

Pour configurer l’activité **Modifier la source de données**, procédez comme suit :

![Capture d’écran montrant comment ajouter l’activité Modifier la source de données à un workflow.](../assets/workflow-change-data-source-add.png)

1. Ajoutez une activité **Modifier la source de données** à votre workflow.

1. Définissez la source de données où déplacer la table de travail :

   * **[!UICONTROL Base de données Campaign par défaut (PostgreSQL)]** : utilisez la base de données locale Campaign par défaut.
   * **[!UICONTROL Compte externe FDA]** : utilisez des bases de données cloud externes connectées à Adobe Campaign par le biais de la fonctionnalité Federated Data Access.

     >[!AVAILABILITY]
     >
     >La configuration de Campaign et la connexion à des systèmes externes sont limitées aux utilisateurs et utilisatrices expérimentés et ne sont disponibles que depuis la console cliente. [En savoir plus](https://experienceleague.adobe.com/docs/campaign/campaign-v8/connect/fda.html?lang=fr){target="_blank"}

1. Configurez votre workflow pour effectuer les opérations souhaitées à l’aide de la nouvelle source de données.

<!--
## Example {#example}

The workflow below illustrates the use case detailed earlier, sending VIP customers offer codes that they can redeem on our online store.

-->