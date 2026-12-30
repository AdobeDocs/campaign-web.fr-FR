---
audience: end-user
title: Messages transactionnels
description: À propos des messages transactionnels avec Adobe Campaign Web
exl-id: 90830dca-acff-4aa3-a88b-1005e349cf52
TQID: 'https://experienceleague.adobe.com/7PS3KXngsimgWdtbGMNbW6SR2XGB-hYYjkletiJR0nM'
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
source-wordcount: '294'
ht-degree: 87%
---
# À propos des messages transactionnels {#transactional-messaging}

>[!CONTEXTUALHELP]
>id="acw_transacmessages"
>title="Messages transactionnels"
>abstract="Les messages transactionnels constituent un module spécialisé d’Adobe Campaign conçu pour gérer les messages déclenchés."

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment utiliser les événements de vos systèmes d&#39;information pour déclencher des messages personnalisés et où trouver des listes de messages transactionnels, des modèles et un historique d&#39;exécution, afin d&#39;envoyer des notifications telles que des confirmations de commande.

>[!ENDSHADEBOX]

<!--
>[!CONTEXTUALHELP]
>id="acw_transacmessages_exclusionlogs"
>title="Transactional messaging exclusion logs"
>abstract="Transactional messaging exclusion logs" 
-->

Les messages transactionnels constituent un module spécialisé d’Adobe Campaign conçu pour gérer les messages déclenchés. Ces messages sont générés automatiquement en réponse aux événements provenant des systèmes d’information. Parmi les exemples courants de ces événements, citons les clics sur des boutons ou des liens, l’abandon de panier, la demande d’alertes de disponibilité de produits, la création ou la modification de compte.

Les messages transactionnels sont utilisés pour envoyer :

* des notifications importantes, telles que les confirmations de commande ou les réinitialisations de mot de passe ;
* des réponses en temps réel aux actions des clientes et clients, telles que la création d’un compte, la finalisation d’un achat ;
* du contenu non promotionnel essentiel aux interactions des clientes et clients.

Le module des messages transactionnels s’intègre parfaitement à vos systèmes d’information. Les événements, tels que les actions des clientes et clients, sont transmis à Adobe Campaign qui envoie le message personnalisé correspondant. Ces messages peuvent être envoyés individuellement ou par lots via divers canaux, comme e-mail, SMS ou notifications push.

Vous pouvez retrouver le module **[!UICONTROL Message transactionnel]** dans la section **[!UICONTROL Messages déclenchés]**.

![Interface des messages transactionnels affichant les messages déclenchés et leur statut](assets/transactional.png){zoomable="yes"}

La page **[!UICONTROL Message transactionnel]** contient trois onglets :

* **[!UICONTROL Parcourir]**, où vous disposez de la liste des messages transactionnels avec leur statut.
* **[!UICONTROL Modèles]**, où vous retrouvez et créez les modèles de messages transactionnels.
* **[!UICONTROL Historique]**, où vous disposez des détails sur tous les messages transactionnels qui ont été exécutés.

Dans cette documentation, découvrez comment effectuer les opérations suivantes :

* [Créer des messages transactionnels](create-transactional.md) à l’aide d’un modèle et connaître les paramètres nécessaires.
* [Valider le contenu de vos messages transactionnels](validate-transactional.md) et simuler une personnalisation.
* [Surveiller vos messages transactionnels](monitor-transactional.md).