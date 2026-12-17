---
title: Mécanismes de sécurisation et FAQ
description: Découvrez les mécanismes de sécurisation qui vous permettent de garder le contrôle lors de l’utilisation d’Adobe dans Adobe Campaign, la portée actuelle et les questions fréquentes
feature: Overview
role: User
level: Beginner
mini-toc-levels: 2
exl-id: e0f68a8c-2c03-4305-bb89-19cd262f38c3
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
subfeature_v2:
  - id: b2044d1a-3b9b-4bf9-af40-0a221e7e1e53
    internal-label: AI Assistant
  - id: fdac7813-bd56-47ae-9f6d-fa94ad1c5dee
    internal-label: Overview
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: df4469c72d42165c5edc7cfe60d59a556322f2f4
workflow-type: tm+mt
source-wordcount: '364'
ht-degree: 0%
---
# Mécanismes de sécurisation et FAQ {#coworker-guardrails}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment Coworker vous permet de garder le contrôle, ce qui est pris en charge aujourd’hui et obtenez des réponses aux questions fréquentes.

>[!ENDSHADEBOX]

## Mécanismes de sécurisation intégrés {#guardrails}

Coworker est puissant, et vous gardez le contrôle.

* **Vous approuvez chaque modification :** Tout ce qui écrit dans Campaign vous demande d&#39;abord votre approbation.
* **Aperçu d&#39;abord :** les brouillons, les simulations et les aperçus de base de données sont affichés avant que tout soit réel.
* **Vos autorisations s’appliquent :** Votre connexion à Adobe et vos droits Campaign déterminent ce qui est autorisé.
* **Objets protégés :** Les modèles et les workflows intégrés et les workflows en cours d&#39;exécution ne peuvent pas être modifiés. Seuls les brouillons de diffusions et les workflows arrêtés peuvent être modifiés.
* **Aucun envoi accidentel :** Un collègue peut préparer une diffusion, mais il ne peut ni l&#39;envoyer ni la planifier. L’envoi de messages reste dans Campaign.
* **Modifications sécurisées :** les sauvegardes sont conservées lorsque vous remplacez un objet, et les modifications sont refusées si quelqu’un d’autre a modifié l’objet entre-temps.
* **Validation avant écriture :** les liens, références, canaux et définitions de schémas sont vérifiés avant d&#39;être enregistrés.
* **Minimisation des données :** les exemples de journaux sont désactivés par défaut, car le texte du journal peut citer les données client.

## Portée actuelle {#scope}

**Pris en charge aujourd&#39;hui**

* Diffusions par e-mail, SMS, notifications push iOS et Android.
* Modèles et diffusions marketing.
* Toute instance Campaign à laquelle vous pouvez accéder.

**Pas encore pris en charge, ou par défaut**

* L&#39;envoi et la planification restent dans Campaign.
* Le publipostage direct et les canaux sociaux ne sont pas encore pris en charge.
* Les messages transactionnels (Message Center) seront bientôt disponibles.
* Examinez les brouillons générés par l’IA : des filtres complexes peuvent nécessiter un dernier ajustement dans Campaign.

## FAQ {#faq}

* **Quelles versions de Campaign Coworker prend-il en charge ?**

  Les compétences de collègue fonctionnent avec Adobe Campaign v8. Campaign Classic v7 et Campaign Standard ne sont pas pris en charge.

* **Un collègue peut-il envoyer une diffusion ?**

  Non. Mes collègues peuvent créer et préparer une diffusion, qui vérifie le ciblage et la personnalisation, mais l’envoi et la planification restent dans Campaign.

* **Un collègue peut-il modifier mes données sans mon approbation ?**

  Non. Tout ce qui écrit dans Campaign doit d&#39;abord être approuvé, et vos autorisations Campaign s&#39;appliquent à chaque action.

* **Où puis-je trouver la liste complète des compétences et des outils de Campaign ?**

  Voir les [cas d&#39;utilisation du Chat des collègues : Campaign](https://experienceleague.adobe.com/fr/docs/coworker/content/chat/use-cases/workflows#campaign-v8){target="_blank"}.
