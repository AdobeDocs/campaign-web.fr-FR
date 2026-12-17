---
title: Collègue dans Campaign Web
description: Découvrez ce qu’est Adobe Coworker, comment il fonctionne avec Adobe Campaign Web et comment démarrer
feature: Overview
role: User
level: Beginner
mini-toc-levels: 2
exl-id: e2a28ef3-b673-40db-b554-386f112d2d01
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
source-wordcount: '444'
ht-degree: 1%
---
# Collègue dans Campaign Web {#ai-features}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez ce qu’est Adobe Coworker, comment il fonctionne avec Adobe Campaign et comment commencer. Ensuite, trouvez où ouvrir Coworker, ce que vous pouvez lui demander de faire, les invites à commencer par et les mécanismes de sécurisation qui vous permettent de garder le contrôle.

>[!ENDSHADEBOX]

Adobe Coworker Adobe l’expérience de conversation pour le travail sur l’expérience client. Dans Campaign Web, vous décrivez vos besoins dans le langage courant et Coworker trouve, crée, vérifie et génère des rapports sur des objets Campaign réels, tels que des workflows, des diffusions, des rapports et votre modèle de données. Il vous demande votre approbation avant de modifier quoi que ce soit.

Coworker se connecte à votre instance Campaign par le biais du serveur MCP Campaign et fonctionne toujours avec vos propres connexions à Adobe et autorisations Campaign.

## Navigation rapide {#quick-navigation}

Utilisez ces liens groupés pour accéder directement à la rubrique dont vous avez besoin :

* **Conversational AI and Coworker :** [À propos de Coworker](#about-cx-coworker), [Fonctionnement](#how-it-works), [Prise en main](#get-started), [Accéder à Coworker](coworker-access.md)
* **Compétences :** [Ce que vous pouvez faire](coworker-what-you-can-do.md), [Suggested prompts](coworker-what-you-can-do.md#suggested-prompts), [Exemple : de l&#39;idée à l&#39;e-mail d&#39;offre](coworker-what-you-can-do.md#example)
* **Contrôle et sécurité :** [Mécanismes de sécurisation intégrés](coworker-guardrails.md#guardrails), [Étendue actuelle](coworker-guardrails.md#scope)
* **Aide :** [FAQ](coworker-guardrails.md#faq)

## À propos de Coworker {#about-cx-coworker}

Coworker Adobe une expérience de conversation qui s’intègre à vos applications d’entreprise pour vous aider à travailler plus efficacement, en automatisant l’expérience client et les workflows marketing dans vos applications Adobe. Au lieu d’exécuter les étapes de configuration manuelles une par une, vous décrivez un objectif commercial en langage naturel, et un collègue planifie, exécute et valide le travail.

Pour en savoir plus, consultez la documentation de Coworker :

* [Prise en main du Chat des collègues](https://experienceleague.adobe.com/en/docs/coworker/content/chat/ui-guide){target="_blank"} — Comment accéder au Chat des collègues et y naviguer, et où chaque expérience est disponible.
* [Cas d’utilisation de la discussion avec des collègues](https://experienceleague.adobe.com/en/docs/coworker/content/chat/use-cases/workflows#campaign-v8){target="_blank"} - toutes les compétences de Campaign, les outils derrière et des exemples d’invites.

## Fonctionnement {#how-it-works}

Le serveur MCP Campaign connecte les assistants d’IA, tels que Coworker, directement à votre instance Adobe Campaign.

1. Vous posez une question ou décrivez une tâche dans un langage courant.
1. Un collègue envoie la requête au serveur MCP Campaign, ce qui la transforme en actions Campaign sécurisées.
1. Le serveur MCP Campaign exécute ces actions sur votre instance Campaign (workflows, diffusions, rapports, modèle de données) et renvoie le résultat à ses collègues.

Tout s’exécute sur votre propre instance. Chaque action est effectuée avec votre connexion à Adobe et vos propres autorisations Campaign. Vous ne pouvez donc voir et faire que ce que vous êtes déjà autorisé à voir et à faire dans Campaign.

## Prise en main {#get-started}

1. **Connexion :** Collègue affiche les instances Campaign auxquelles vous pouvez accéder.
1. **Explorer :** Commencez par les questions suivantes : qu&#39;est-ce qui est en cours d&#39;exécution, qu&#39;est-ce qui a échoué, comment s&#39;est-il comporté ?
1. **Créer :** des brouillons de workflows et de diffusions et approuver chaque modification.
