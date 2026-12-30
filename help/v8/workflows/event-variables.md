---
audience: end-user
title: Variables d’événement de workflow
description: Découvrez comment exploiter les variables d’événement dans vos workflows.
exl-id: 526dc98f-391d-4f3f-a687-c980bf60b93b
TQID: 'https://experienceleague.adobe.com/jAIMH7uI-9k8Fij7eGITONONHDaVMReEOpyZU9X6we0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '403'
ht-degree: 91%
---
# Variables d’événement de workflow {#event-variables}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment utiliser des objets de script de workflow et des variables d’événement, puis les utiliser dans l’éditeur d’expression pour récupérer des données d’activités antérieures, créer des conditions ou calculer des noms de fichier.

>[!ENDSHADEBOX]

Certaines activités de workflow vous permettent de modifier des scripts dans l’éditeur d’expression afin d’effectuer des actions spécifiques, telles que récupérer des données provenant d’activités précédentes, créer des conditions ou calculer les noms de fichiers en fonction de variables d’événement.

## Que sont les variables d’événement ? {#scripting}

Les scripts exécutés dans le contexte d’un workflow accèdent à une série d’autres **objets** globaux comme le workflow lui-même en cours d’exécution (`instance`), ses différentes tâches (`task`) ou les événements qui ont activé une tâche donnée (`event`).

Chaque type d’**objet** est associé à une catégorie de **variables** qui peuvent être utilisées dans l’éditeur d’expression lors de la modification de scripts dans des activités telles que le **[!UICONTROL code JavaScript]** ou le **[!UICONTROL test]**.

* Les **variables d’instance** (`instance.vars.xxx`) sont comparables à des variables globales. Elles sont partagées par toutes les activités.
* Les **variables de tâche** (`task.vars.xxx`) sont comparables à des variables locales. Elles ne sont utilisées que par la tâche en cours. Ces variables sont utilisées par des activités persistantes pour conserver des données et sont parfois utilisées pour échanger des valeurs entre différents scripts d’une même activité.
* Les **variables d’événement** (`vars.xxx`) activent l’échange des données entre les tâches élémentaires d’un processus de workflow. Ces variables sont transmises par la tâche qui a activé la tâche en cours. Elles sont ensuite transmises aux activités suivantes. Les **variables d’événement** sont les variables les plus communément utilisées et doivent être préférées aux variables d’instance.

>[!NOTE]
>
>Des informations supplémentaires sur les scripts et les objets et variables exposés dans Adobe Campaign sont disponibles dans la documentation de Campaign v8 (console cliente) dans [cette section](https://experienceleague.adobe.com/fr/docs/campaign/automation/workflows/advanced-management/javascript-scripts-and-templates).
>
>Bien que cette ressource offre de précieuses informations, des incohérences peuvent exister dans la mesure où elle s’applique spécifiquement à la console cliente plutôt qu’à l’interface utilisateur web de Campaign.

## Utiliser des variables d’événement dans l’éditeur d’expression {#expression-editor}

Les variables d’événement prédéfinies peuvent être utilisées dans le volet de gauche de l’éditeur d’expression. Vous pouvez également en créer de nouvelles en initialisant une nouvelle variable dans votre code.

![Capture d’écran affichant les variables d’événement prédéfinies dans le volet de gauche de l’éditeur d’expression](assets/event-variables.png)

Outre ces variables d’événement, vous pouvez également utiliser le menu **[!UICONTROL Conditions]** dans le volet de gauche pour créer des conditions et le menu **[!UICONTROL Ajouter la date actuelle]** pour utiliser les fonctions liées au formatage des dates.