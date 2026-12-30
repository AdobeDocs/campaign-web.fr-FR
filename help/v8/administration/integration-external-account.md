---
title: Gérer un compte externe
description: Découvrir comment configurer des comptes externes
exl-id: 99648377-112b-428a-8faf-5268d730f19a
TQID: 'https://experienceleague.adobe.com/ZkfG6g4YYAkefJI1Pi7xsdulm1zS1BFJdXBTS37x2T8'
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
source-wordcount: '249'
ht-degree: 85%
---
# Comptes externes d’intégration de solutions Adobe {#integration-external-account}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment configurer le compte externe Adobe Experience Cloud en définissant les paramètres de connexion IMS, les informations d’identification du client et les détails de l’organisation, afin de vous connecter à la console Adobe Campaign à l’aide d’une Adobe ID.

>[!ENDSHADEBOX]

Selon le type de compte externe d’intégration de solution Adobe que vous avez sélectionné, suivez les étapes ci-dessous pour configurer les paramètres de connexion et de compte afin d’assurer une intégration transparente aux services Adobe.

## Adobe Experience Cloud

Pour vous connecter à la console Adobe Campaign à l’aide d’un Adobe ID, vous devez configurer le compte externe Adobe Experience Cloud (MAC).

![Capture d’écran montrant les champs de configuration du compte externe Adobe Experience Cloud MAC.](assets/external-MAC.png)

Pour configurer le compte externe **[!UICONTROL Adobe Experience Cloud]**, renseignez les champs suivants :

* **[!UICONTROL Serveurs IMS]**

  URL de votre serveur IMS. Assurez-vous que les instances d’évaluation et de production pointent sur le même point d’entrée de production IMS.

* **[!UICONTROL Scope IMS]**

  Les périmètres définis ici doivent être un sous-ensemble de ceux provisionnés par IMS.

* **[!UICONTROL Identifiant du client IMS]**

  ID de votre client IMS.

* **[!UICONTROL Secret client IMS]**

  Informations d’identification de votre secret client IMS.

* **[!UICONTROL Serveur de rappel]**

  URL d’accès à votre instance Adobe Campaign.

* **[!UICONTROL Identifiant de l&#39;organisation IMS]**

  Identifiant de votre organisation. Pour trouver l’ID de votre organisation, reportez-vous à [cette page](https://experienceleague.adobe.com/docs/core-services/interface/administration/organizations.html?lang=fr){target=_blank}.

* **[!UICONTROL Masque de correspondance]**

  Syntaxe qui permettra la synchronisation des noms de configuration dans Enterprise Dashboard avec les groupes dans Adobe Campaign.

* **[!UICONTROL Serveur]**

  URL de votre instance Adobe Experience Cloud.

* **[!UICONTROL Tenant]**

  Nom de votre tenant Adobe Experience Cloud.
