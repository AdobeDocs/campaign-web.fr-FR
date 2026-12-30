---
audience: end-user
title: Rapports globaux du canal SMS
description: Comprendre les rapports globaux du canal SMS
exl-id: 346cf2ff-b6e4-4d8f-ba26-197eadeaf5e6
TQID: 'https://experienceleague.adobe.com/I0CK5wcp99rHrQUw6e-dYpHQzms7kS5IW-RY-k4-W24'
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
source-wordcount: '722'
ht-degree: 95%
---
# Rapports globaux du canal SMS {#campaign-reports-sms}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment lire des résumés de diffusion SMS au niveau du canal, analyser les données d’audience ciblée et interpréter les statistiques de diffusion, afin de comprendre les messages réussis, les erreurs et les quarantaines dans votre instance Campaign.

>[!ENDSHADEBOX]

Les rapports globaux offrent aux utilisateurs et aux utilisatrices une vue d’ensemble complète des mesures de trafic et d’engagement au niveau d’un canal.

Accédez au menu **[!UICONTROL Rapports]** dans la section **[!UICONTROL Reporting]**. Vous pouvez filtrer vos données en fonction de la date, du dossier ou des règles du rapport. [En savoir plus](global-reports.md)

## Synthèse des diffusions {#delivery-summary-sms}

### Vue d’ensemble de la diffusion {#delivery-overview-sms}

>[!CONTEXTUALHELP]
>id="acw_sms_global_report_overview"
>title="Vue d’ensemble de la diffusion SMS"
>abstract="Les KPI **Vue d’ensemble de la diffusion SMS** offrent un résumé complet de votre diffusion SMS, avec des informations détaillées et des données spécifiques. Ils fournissent des informations complètes sur les performances, l’efficacité et les résultats de chaque diffusion."

Le rapport **[!UICONTROL Vue d’ensemble de la diffusion]** offre des indicateurs clés de performance (KPI) complets, qui fournissent des informations détaillées sur les schémas d’interaction de vos visiteurs et de vos visiteuses avec chaque diffusion SMS. Les mesures suivantes sont décrites ci-dessous.

![Capture d’écran du rapport Vue d’ensemble de la diffusion, présentant les indicateurs de performances clés pour la diffusion par SMS.](assets/global_report_sms_delivery_overview.png){zoomable="yes"}

+++Découvrez-en plus sur les mesures de la vue d’ensemble de la diffusion.

* **[!UICONTROL Messages à diffuser]** : nombre total de messages traités lors de la préparation de la diffusion.

* **[!UICONTROL Diffusés]** : pourcentage de messages envoyés avec succès par rapport au nombre total de messages envoyés.

* **[!UICONTROL Taux de clics]** : pourcentage de destinataires distincts ayant cliqué dans une diffusion au moins une fois.

* **[!UICONTROL Erreurs]** : pourcentage d’erreurs accumulées lors des diffusions et du traitement automatique des retours par rapport au nombre total de messages envoyés.

+++

### Audience ciblée {#delivery-summary-sms-initial-target}

>[!CONTEXTUALHELP]
>id="acw_global_reporting_sms_targeted_audience"
>title="Population ciblée par les SMS"
>abstract="Le graphique et tableau pour la **Population ciblée** présentent les données relatives à votre audience SMS, y compris les informations sur les messages à diffuser et les exclusions."

Le tableau et le graphe **[!UICONTROL Audience ciblée]** présentent les données relatives à vos destinataires pour chaque diffusion SMS envoyée. Les mesures sont détaillées ci-dessous.

![Capture d’écran du rapport Audience ciblée, présentant les données sur les destinataires et les exclusions pour les diffusions par SMS.](assets/global_report_sms_targeted_audience.png){zoomable="yes"}

+++Découvrez-en plus sur les mesures Audience ciblée.

* **[!UICONTROL Audience ciblée]** : nombre total de destinataires ciblés.

* **[!UICONTROL Message à diffuser]** : nombre total de messages à diffuser après la préparation de la diffusion.

* **[!UICONTROL Exclusion]** : nombre total d’adresses ignorées pendant l’analyse lors de l’application des règles : adresse manquante, en quarantaine, sur liste de blocage, etc.

+++

### Statistiques de diffusion {#delivery-summary-sms-exec-stats}

>[!CONTEXTUALHELP]
>id="acw_global_reporting_sms_delivery_stats"
>title="Statistiques de diffusion SMS"
>abstract="Le rapport **Statistiques de diffusion** fournit des informations complètes sur le SMS envoyé, en fournissant une répartition de diverses mesures telles que les taux de succès, les occurrences d’erreurs et l’audience mise en quarantaine. Cette présentation détaillée permet un examen approfondi des performances globales et des résultats du processus de diffusion SMS."

Le tableau **[!UICONTROL Statistiques de diffusion]** détaille le succès de chaque diffusion SMS. Les mesures sont détaillées ci-dessous.

![Capture d’écran du rapport Statistiques de diffusion, présentant les taux de succès, les erreurs et les quarantaines des diffusions par SMS.](assets/global_report_sms_delivery_statistics.png){zoomable="yes"}

+++Découvrez-en plus sur les mesures Statistiques de diffusion.

* **[!UICONTROL Nombre total de messages]** : nombre total de messages à diffuser après la préparation de la diffusion.

* **[!UICONTROL Succès]** : nombre de messages traités avec succès par rapport au nombre de messages à délivrer.

* **[!UICONTROL Erreurs/Rebonds]** : nombre total d’erreurs accumulées lors des diffusions et du traitement automatique des rebonds par rapport au nombre de messages à diffuser.

* **[!UICONTROL Nouvelles quarantaines]** : nombre total d’adresses mises en quarantaine à la suite d’un échec de diffusion (par exemple, personne inconnue, domaine invalide) par rapport au nombre de messages à diffuser.

  Les types d’erreur des SMS sont répertoriés dans la [documentation d’Adobe Campaign v8 (console cliente)](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/failures/delivery-failures.html?lang=fr#sms-quarantines){target="_blank"}.

+++

### Causes d’exclusion {#causes-exclusion}

>[!CONTEXTUALHELP]
>id="acw_global_reporting_sms_exclusions"
>title="Causes d’exclusion SMS"
>abstract="Le graphe et le tableau **Causes d’exclusion** illustrent les différentes raisons qui ont empêché des profils utilisateur de recevoir les SMS."

Le graphe et le tableau **[!UICONTROL Causes d’exclusion]** affichent les raisons qui ont empêché des profils utilisateurs exclus des profils ciblés de recevoir vos diffusions SMS.

Les types d’erreurs sont répertoriés dans la [documentation d’Adobe Campaign v8 (console cliente)](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/failures/delivery-failures.html?lang=fr#email-error-types){target="_blank"}.

![Capture d’écran du rapport Causes d’exclusion, présentant les raisons des exclusions de la diffusion SMS.](assets/global_report_sms_causes_exclusion.png){zoomable="yes"}

## Débit des diffusions {#delivery-throughput-sms}

>[!CONTEXTUALHELP]
>id="acw_global_reporting_throughput_sms"
>title="Débit des diffusions par SMS"
>abstract="Le rapport **Débit de diffusion** fournit des informations détaillées sur l’efficacité du système de diffusion des SMS, et présente une vue d’ensemble détaillée des taux de succès et d’erreur dans un délai donné."

![Capture d’écran du rapport Débit des diffusions, affichant les taux de succès et d’erreur pour les diffusions SMS au fil du temps.](assets/global_report_sms_delivery_throughput.png){zoomable="yes"}

Le rapport **[!UICONTROL Débit de diffusion]** fournit des informations complètes sur l’efficacité du système de diffusion des SMS, et offre un résumé détaillé des taux de succès et d’erreur pendant une période donnée.