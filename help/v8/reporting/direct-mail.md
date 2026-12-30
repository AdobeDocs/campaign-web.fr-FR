---
audience: end-user
title: Rapports de courrier
description: Découvrir comment accéder aux rapports de courrier pour les utiliser
exl-id: 268fe1e3-bd5c-40f1-8973-7671cd8c9960
TQID: 'https://experienceleague.adobe.com/1HplEC3KMsKLbAMeYgCLlFo5oIJI2gJUhksr2mmOv5o'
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
source-wordcount: '743'
ht-degree: 95%
---
# Rapport de diffusion externe {#direct-mail-report}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment lire les mesures de vue d&#39;ensemble de la diffusion courrier, analyser la population cible initiale et interpréter les statistiques de diffusion, afin de comprendre les messages réussis et les erreurs pour votre diffusion externe.

>[!ENDSHADEBOX]

Le **rapport de diffusion externe** fournit des informations et des données complètes relatives à votre diffusion externe. Il fournit des informations détaillées sur les performances, l’efficacité et les résultats de vos diffusions individuelles, ce qui vous permet d’obtenir une vue d’ensemble complète.

Le rapport suivant est présenté dans le contexte du courrier. Il est également disponible pour les canaux du centre d’appel et externes personnalisés.

## Synthèse des diffusions {#delivery-summary-direct-mail}

### Vue d’ensemble de la diffusion {#delivery-overview-direct-mail}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_delivery_overview_direct_mail"
>title="Vue d’ensemble de la diffusion"
>abstract="La **Vue d’ensemble de la diffusion** affiche des KPI, ou indicateurs clés de performance, qui offrent des informations détaillées sur la manière dont vos visiteurs et visiteuses interagissent avec les diffusions courrier. Les mesures sont décrites ci-dessous."

La **[!UICONTROL Vue d’ensemble de la diffusion]** fournit des informations détaillées sur la manière dont vos visiteurs et visiteuses interagissent avec chaque diffusion par courrier, en exposant les KPI essentiels. Les mesures sont décrites ci-dessous.

![Graphique des mesures de vue d’ensemble de la diffusion affichant les indicateurs de performances clés pour la diffusion courrier.](assets/direct-overview.png){zoomable="yes"}{align="center"}

+++Découvrez-en plus sur les mesures de la vue d’ensemble de la diffusion.

* **[!UICONTROL Messages à diffuser]** : nombre total de messages traités lors de la préparation de la diffusion.
* **[!UICONTROL Ciblés]** : nombre de profils de personnes qui remplissent les critères de ciblage pour les messages par courrier.
* **[!UICONTROL À exclure]** : nombre de profils de personnes exclues des profils ciblés, qui ne recevront pas les messages par courrier.
+++

### Population cible initiale {#direct-mail-delivery-targeted-population}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_initial_target_direct_mail"
>title="Population cible initiale"
>abstract="Le graphe **Population cible initiale** affiche les données relatives à vos destinataires et messages, en fonction des résultats de la préparation de la diffusion."

Le graphique **[!UICONTROL Population cible initiale]** affiche les données relatives à vos destinataires. Les mesures sont calculées lors de la préparation de la diffusion. Elles incluent l’audience initiale, le nombre de messages à envoyer et le nombre de destinataires exclus.

![Graphique de la population cible initiale affichant la taille de l’audience, les messages à envoyer et les exclusions.](assets/direct-mail-delivery-targeted-population.png){zoomable="yes"}

Placez le pointeur de la souris sur une partie du graphe pour afficher le nombre exact.

![Vue détaillée du graphique de la population cible initiale avec la fonctionnalité de survol du curseur.](assets/direct-mail-delivery-targeted-population_2.png){zoomable="yes"}

+++En savoir plus sur les mesures des rapports de diffusion Courrier.

* **[!UICONTROL Audience initiale]** : nombre total de personnes destinataires ciblées.
* **[!UICONTROL À délivrer]** : nombre total de messages à délivrer après la préparation de la diffusion.
* **[!UICONTROL Exclusion]** : nombre total de destinataires exclus de la population cible.
+++

### Statistiques de diffusion {#direct-mail-delivery-stats}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_delivery_statistics_summary_direct_mail"
>title="Statistiques de diffusion"
>abstract="Le graphe **Statistiques de diffusion** détaille le succès de votre diffusion par courrier et les erreurs qui se sont produites."

Le graphique **[!UICONTROL Statistiques de diffusion]** offre une vue d’ensemble complète des performances des diffusions, avec des mesures détaillées du succès et de l’efficacité.

![Graphique des statistiques de diffusion affichant les taux de succès, les erreurs et les quarantaines.](assets/direct-mail-delivery-stats.png){zoomable="yes"}

+++En savoir plus sur les mesures de rapports de campagne par courrier.

* **[!UICONTROL Message envoyé]** : nombre total de messages à délivrer après la préparation de la diffusion.
* **[!UICONTROL Succès]** : nombre de messages traités avec succès par rapport au nombre de messages à diffuser.
* **[!UICONTROL Erreurs]** : nombre total d’erreurs accumulées lors des diffusions et du traitement automatique des retours par rapport au nombre de messages à diffuser.
* **[!UICONTROL Nouvelles quarantaines]** : nombre total d’adresses mises en quarantaine à la suite d’un échec de diffusion (par exemple, personne inconnue, domaine invalide) par rapport au nombre de messages à diffuser.
+++

### Causes d’exclusion {#direct-mail-delivery-exclusions}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_causes_exclusion_direct_mail"
>title="Causes d’exclusion lors d’une diffusion"
>abstract="Le graphe **Causes d’exclusion** illustre la distribution des messages rejetés, classés par règle, lors de la préparation de la diffusion."

La graphe **[!UICONTROL Causes d’exclusion]** fournit une répartition des raisons pour lesquelles les messages sont rejetés pendant la préparation de la diffusion. Cette répartition est organisée selon différentes règles, offrant une vue détaillée des facteurs contribuant à l’exclusion des messages. Les règles d’exclusion sont détaillées dans la [documentation de Campaign v8 (console)](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/failures/delivery-failures.html?lang=fr#email-error-types){_blank}.

![Graphique des causes d’exclusion affichant la répartition des messages rejetés par règle.](assets/direct-mail-delivery-exclusions.png){zoomable="yes"}{align="center" zoomable="yes"}

+++Découvrez les causes des mesures d’exclusion.

* **[!UICONTROL Adresse en quarantaine]** : type d’erreur générée lorsque l’adresse est mise en quarantaine.
* **[!UICONTROL Adresse non renseignée]** : type d’erreur générée lorsqu’une adresse n’existe pas.
* **[!UICONTROL Adresse de mauvaise qualité]** : type d’erreur générée lorsque la note de qualité de l’adresse postale est trop basse.
* **[!UICONTROL Adresse placée sur la liste de blocage]** : type d’erreur générée lors de la diffusion lorsque la personne destinataire a été placée sur la liste de blocage.
* **[!UICONTROL Double]** : type d’erreur générée lorsque la personne destinataire a été exclue, car ses valeurs de clés n’étaient pas uniques.
* **[!UICONTROL Population témoin]** : l’adresse de la personne destinataire fait partie de la population témoin.
* **[!UICONTROL Cible limitée en taille]** : la taille de diffusion maximale a été atteinte pour la personne destinataire.
+++

### Exclusions {#direct-mail-exclusions}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_exclusions_direct_mail"
>title="Exclusions"
>abstract="Le tableau **[!UICONTROL Exclusions]** affiche une répartition détaillée, par règle, des messages qui ont été rejetés pendant le processus de préparation de la diffusion."

Le tableau **[!UICONTROL Exclusions]** fournit une répartition détaillée, classée par règles spécifiques, des messages qui ont été rejetés lors de la préparation de la diffusion. Cette répartition permet de bien comprendre les raisons derrière les exclusions de messages.

![Tableau des exclusions affichant la répartition détaillée des messages rejetés par règle.](assets/direct-mail-exclusions.png){zoomable="yes"}{align="center" zoomable="yes"}

Les mesures disponibles sont les mêmes que celles des [causes d’exclusion](#direct-mail-delivery-exclusions) décrites ci-dessus.