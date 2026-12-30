---
audience: end-user
title: Rapports de diffusion Notifications push
description: Découvrez comment accéder aux rapports de diffusion des notifications push et les utiliser.
exl-id: 4187b553-8de7-40f4-8f30-f62e43323862
TQID: 'https://experienceleague.adobe.com/guXWmt9-cw6X5O897TQ9iZR4e7QccWG9iI-OK6XEIDQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '611'
ht-degree: 94%
---
# Rapports de diffusion Notifications push {#push-report}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_sending_push"
>title="Envoi des rapports"
>abstract="L’onglet **Envoi** de votre rapport fournit des informations détaillées sur les interactions de vos visiteurs et visiteuses avec vos diffusions, ainsi que sur les erreurs potentielles qu’ils ont pu rencontrer."

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment lire les mesures de présentation de la diffusion push, analyser la population ciblée et interpréter les statistiques globales, afin de pouvoir suivre les notifications réussies, les erreurs et les mises en quarantaine pour une diffusion individuelle.

>[!ENDSHADEBOX]

Le **rapport de diffusion des notifications push** offre une vue d’ensemble complète du canal de notification push, avec des informations détaillées et des données spécifiques. Il fournit des informations complètes sur les performances, l’efficacité et les résultats de chaque diffusion.

## Résumé de notifications push {#push-summary}

### Vue d’ensemble de la diffusion {#push-delivery-overview}

>[!CONTEXTUALHELP]
>id="acw_push_report_overview"
>title="Vue d’ensemble de la diffusion des notifications push"
>abstract="La **Vue d’ensemble de la diffusion des notifications push** offre une vue d’ensemble complète de votre diffusion de notifications push, avec des informations détaillées et des données spécifiques. Elle fournit des informations complètes sur les performances, l’efficacité et les résultats de votre diffusion."

Le rapport **[!UICONTROL Vue d’ensemble de la diffusion]** fournit des indicateurs clés de performances (KPI) qui donnent des informations détaillées sur la manière dont vos visiteurs et visiteuses interagissent avec vos messages push.

![Cette capture d’écran montre le rapport de vue d’ensemble de la diffusion, qui fournit des KPI sur l’engagement des visiteurs avec les messages Push.](assets/reporting_push_3.png){zoomable="yes"}

+++Découvrez-en plus sur les mesures des rapports de diffusion des notifications push.

* **[!UICONTROL Total envoyé]** : nombre total de messages traités lors de la préparation de la diffusion.
* **[!UICONTROL Diffusés]** : nombre de messages envoyés avec succès, par rapport au nombre total de messages envoyés.
* **[!UICONTROL Clics]** : nombre total de destinataires ayant interagi avec le message push.
* **[!UICONTROL Erreurs]** : nombre total d’erreurs survenues au cours d’une diffusion ayant empêché celle-ci d’être envoyée aux profils.

+++

### Population ciblée {#push-delivery-targeted-population}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_push_targeted_population"
>title="Population ciblée des notifications push"
>abstract="Le tableau et le graphe **Population ciblée** affichent des données relatives à votre audience de notifications push : messages à délivrer et exclusions."

Le tableau et le graphe **Population ciblée** affichent des données relatives à votre audience : messages à délivrer et exclusions. Les mesures sont détaillées ci-dessous.

![Cette capture d’écran montre le graphique et le tableau Population ciblée, qui affichent les données relatives aux messages à diffuser et aux exclusions.](assets/reporting_push_4.png){zoomable="yes"}

+++Découvrez-en plus sur les mesures des rapports de diffusion des notifications push.

* **[!UICONTROL À délivrer]** : nombre total de messages traités lors de la préparation de la diffusion.
* **[!UICONTROL Exclusions]** : nombre de profils qui ont été exclus de l’analyse.

+++

### Statistiques globales {#push-delivery-overall}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_push_overall_stats"
>title="Statistiques globales des notifications push"
>abstract="Le rapport **Statistiques globales** présente des données relatives aux notifications push envoyées : succès, erreurs et mises en quarantaine."

Le rapport **Statistiques globales** présente des données relatives aux notifications push envoyées : succès, erreurs et mises en quarantaine. Les mesures sont détaillées ci-dessous.

![Cette capture d’écran montre le rapport Statistiques globales, qui présente des données sur les succès, les erreurs et les mises en quarantaine pour les notifications Push envoyées.](assets/reporting_push_5.png){zoomable="yes"}

+++Découvrez-en plus sur les mesures des rapports de diffusion des notifications push.

* **[!UICONTROL Succès]** : nombre de messages traités avec succès.
* **[!UICONTROL Erreurs]** : nombre total d’erreurs qui se sont produites pendant la diffusion, empêchant l’envoi des messages à certains profils.
* **[!UICONTROL Nouvelle quarantaine]** : nombre de profils qui ont été exclus et ajoutés à la quarantaine.

+++

### Exclusions {#push-delivery-exclusions}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_push_exclusions"
>title="Exclusions de notifications push"
>abstract="Le graphe et le tableau **Exclusions** affichent les différentes raisons qui ont empêché les profils utilisateur, qui ont été exclus des profils ciblés, de recevoir le message."

Le graphe et le tableau **[!UICONTROL Exclusions]** affichent les différentes raisons qui ont empêché les profils utilisateur, qui ont été exclus des profils ciblés, de recevoir le message. Les règles d’exclusion sont détaillées dans la [Documentation de Campaign v8 (console)](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/failures/delivery-failures.html?lang=fr#push-error-types){_blank}.

![Cette capture d’écran montre le graphique et le tableau Exclusions, qui affichent les raisons empêchant les profils utilisateur exclus de recevoir des messages.](assets/reporting_push_6.png){zoomable="yes"}

## Débit des diffusions {#delivery-throughput}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_throughput_push"
>title="Rapport de débit de diffusion"
>abstract="Le rapport Débit de diffusion présente des informations détaillées sur le débit de diffusion de l’ensemble de la plateforme dans un délai donné."

Le rapport **Débit de diffusion** présente des informations détaillées sur le débit de diffusion de l’ensemble de la plateforme dans un délai donné. La mesure principale utilisée pour mesurer la vitesse de diffusion des messages est le nombre de messages envoyés par heure.

![Cette capture d’écran montre le rapport Débit des diffusions, qui fournit des détails sur la vitesse de diffusion des messages de la plateforme pour une période spécifiée.](assets/reporting_push_2.png){zoomable="yes"}