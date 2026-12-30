---
audience: end-user
title: Alertes de diffusion
description: Découvrez comment utiliser les alertes de diffusion.
exl-id: 120afaa0-7017-4644-b6db-229b4a5c8a91
TQID: 'https://experienceleague.adobe.com/EGP8dJLZGnGqQDiDfeal6wv5UL0ygtw9Y6F9SKLGrC8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e3988c18-3cfa-4f16-b812-ac2d2b1056fa
    internal-label: Permissions
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '358'
ht-degree: 91%
---
# Commencer avec les alertes de diffusion {#gs-delivery-alerting}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment lire le contenu des notifications par e-mail des alertes de diffusion et configurer des alertes de diffusion afin que les groupes d’utilisateurs puissent surveiller les exécutions de diffusion et réagir rapidement aux problèmes.

>[!ENDSHADEBOX]

Les alertes de diffusion sont un système de gestion des alertes qui permet à des groupes d’utilisateurs et utilisatrices de recevoir automatiquement des notifications par e-mail contenant des informations sur leurs exécutions de diffusion. Les personnes destinataires surveillent les diffusions en cours traitées par Adobe Campaign et prennent les mesures appropriées en cas de problème.

Les notifications sont personnalisées en fonction de critères d’alertes spécifiques définis via l’interface d’utilisation web d’Adobe Campaign.

Pour plus d’informations sur la gestion des échecs de diffusions, reportez-vous à la [documentation d’Adobe Campaign v8 (console)](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/send/failures/delivery-failures#send){target="_blank"}.

## Table des matières des notifications par e-mail {#content}

Les notifications par e-mail comprennent les sections suivantes :

* **Résumé** : affiche le nombre de diffusions répondant aux critères que vous avez définis, avec des libellés et des couleurs pour chaque critère.
* **Détails** : répertorie tous les critères de diffusion définis pour le tableau de bord et les diffusions correspondantes pour chaque critère.

![Description : cette capture d’écran montre la disposition des notifications par e-mail, y compris les sections de résumé et de détails.](assets/alerting-email.png)

## Configurer des alertes de diffusion {#set-up}

Pour configurer ces alertes, l’interface d’utilisation web de Campaign vous permet de créer et de gérer les éléments suivants :

* **Tableaux de bord des alertes de diffusion** : indiquez les personnes destinataires, définissez les critères des alertes à inclure dans le tableau de bord et accédez à un historique des alertes envoyées. [Découvrez comment utiliser les tableaux de bord](../msg/delivery-alerting-dashboards.md).
* **Critères des alertes de diffusion** : l’interface d’utilisation web de Campaign fournit des critères d’alerte prédéfinis, tels que les diffusions à faible débit ou celles dont la préparation a échoué. Vous pouvez ajouter ces critères à votre tableau de bord ou créer vos propres critères en fonction de vos besoins. [Découvrez comment utiliser les critères](../msg/delivery-alerting-criteria.md).

Supposons que vous souhaitiez informer les utilisateurs et utilisatrices disposant de droits d’administration uniquement des échecs de diffusions et les utilisateurs et utilisatrices marketing des diffusions présentant un taux d’erreurs de rebonds temporaires élevé. Pour ce faire, créez deux tableaux de bord distincts avec les critères appropriés pour chaque groupe de personnes destinataires.

>[!NOTE]
>
>Pour accéder aux tableaux de bord ainsi qu’aux critères des alertes et les configurer, vous devez disposer de **droits d’administration** ou figurer dans le groupe de sécurité **Superviseurs et superviseuses de diffusion**. Les utilisateurs et utilisatrices standard ne peuvent pas accéder aux tableaux de bord dans l’interface Adobe Campaign, mais ils peuvent recevoir des notifications d’alertes. [En savoir plus sur l’accès et les autorisations](../get-started/permissions.md).