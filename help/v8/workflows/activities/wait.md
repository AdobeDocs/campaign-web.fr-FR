---
audience: end-user
title: Utiliser l’activité de workflow d’attente
description: Découvrez comment utiliser l’activité de workflow d’attente.
exl-id: 970953a1-0091-477c-9f52-596af3a8857d
TQID: 'https://experienceleague.adobe.com/pe-T3-3w5HaS0pNOZITNC1YS5hiJpj3H3P1eM0GmXb8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '224'
ht-degree: 82%
---
# Attente {#wait}

>[!CONTEXTUALHELP]
>id="acw_orchestration_wait"
>title="Activité Attente"
>abstract="L’activité **Attente** est utilisée pour retarder la transition d’une activité à une autre."

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment insérer un délai entre les activités de workflow avec l’attribut Attente, définir sa durée et son unité de temps, et suivre un exemple d’envoi de SMS après une invitation par e-mail afin que les messages atteignent les destinataires au bon moment.

>[!ENDSHADEBOX]

L’activité d’**attente** est une activité de **contrôle de flux**. Elle est utilisée pour permettre qu’un certain temps s’écoule entre l’exécution de deux activités. Elle peut par exemple être utilisée pour attendre plusieurs jours après une activité de diffusion e-mail, puis analyser les ouvertures et les clics générés pendant cette période avant d’effectuer les opérations à suivre, comme l’envoi d’un e-mail de rappel ou la création d’une audience.

## Configuration {#wait-configuration}

Pour configurer l’activité d’**attente**, procédez comme suit :

1. Ajoutez une activité d’**attente** dans votre workflow.

1. Spécifiez la **durée** de l’attente entre les transitions entrante et sortante.

1. Sélectionnez l’unité de temps dans le champ **Périodes** : secondes, minutes, heures, jours.

## Exemple {#wait-example}

L’exemple suivant illustre l’activité **Attente** dans un cas typique. Un e-mail d’invitation à un événement est envoyé. Au bout de 24 heures, une diffusion SMS est envoyée à la même population.

![Exemple de workflow utilisant l’activité Attente pour envoyer un SMS 24 heures après une invitation par e-mail.](../assets/workflow-wait-example.png)