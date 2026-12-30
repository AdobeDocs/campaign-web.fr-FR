---
audience: end-user
title: À propos des workflows en lecture seule
description: Découvrez pourquoi les workflows sont en mode lecture seule.
exl-id: 5eaffe2c-7a9c-4508-8dd1-495cfcf99c59
TQID: 'https://experienceleague.adobe.com/7yCq55pTgMBqdDxeRXmvHeVQLeGCFUIaxCUcdJlmYik'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '335'
ht-degree: 88%
---
# À propos des workflows en lecture seule {#readonly-workflows}

>[!CONTEXTUALHELP]
>id="acw_wf_read_only_canvas"
>title="Ce workflow est en lecture seule."
>abstract="Vous ne pouvez pas modifier ce workflow en raison de vos droits ou du type du workflow."

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment utiliser les workflows de campagne en lecture seule et les workflows techniques intégrés, trouver leurs limites d’accès et identifier les actions de pause et d’arrêt qui restent disponibles, afin de savoir ce que vous pouvez faire avec chaque type.

>[!ENDSHADEBOX]

Certains workflows sont en lecture seule. Les workflows techniques natifs sont toujours en lecture seule, mais cette restriction peut également être appliquée à d’autres types de workflows.

Les personnes utilisant Campaign peuvent avoir un accès restreint aux données d’Adobe Campaign. L’équipe d’administration de Campaign peut leur accorder le droit d’afficher certaines fonctionnalités, mais pas de les modifier. Les autorisations d’utilisation sur les données sont essentielles pour assurer la sécurité des données et des processus. En savoir plus sur la gestion des autorisations de Campaign dans [cette section](../get-started/permissions.md).

Lorsqu’un workflow est en mode lecture seule :

* La mention **[!UICONTROL Lecture seule]** apparaît à côté du bouton **[!UICONTROL Paramètres]**.
* Les boutons d’action ne sont pas accessibles.

![Interface de workflow en lecture seule affichant le bouton des paramètres et les boutons d’action désactivés.](assets/readonly-workflow.png){zoomable="yes"}

Il est impossible de modifier quoi que ce soit dans un workflow en lecture seule. Il est impossible de modifier les paramètres des activités.

![Interface du planificateur en mode lecture seule, affichant les options de paramètres désactivés.](assets/scheduler-readonly.png){zoomable="yes"}

Le workflow ne peut pas être supprimé.

![Interface affichant des droits restreints pour la suppression de workflows.](assets/readonly-rights.png){zoomable="yes"}

## Types de workflows en lecture seule {#readonly-workflow-types}

Selon le type de workflow, le mode lecture seule peut varier.

### Les workflows des opérations {#readonly-campaign-wf}

Dans le cas d’un workflow de campagne en lecture seule, l’utilisateur ou l’utilisatrice ne peut pas accéder au bouton de surveillance.

![Interface de workflow d’une campagne en mode lecture seule, affichant les options de surveillance désactivées.](assets/readonly-campaign-workflow.png){zoomable="yes"}

### Workflows techniques {#readonly-tech-wf}

Les workflows techniques natifs sont en lecture seule pour toutes les personnes utilisant Campaign, même pour l’équipe d’administration. L’utilisateur ou l’utilisatrice peut toutefois les mettre en **pause** ou les **arrêter** si nécessaire. Ce sont les seules actions autorisées.

![Interface de workflow technique en mode lecture seule, affichant les options permettant de suspendre ou d’arrêter les workflows.](assets/readonly-technical-workflow.png){zoomable="yes"}

En savoir plus sur les workflows techniques dans [cette section](https://experienceleague.adobe.com/fr/docs/campaign/automation/workflows/introduction/wf-type/technical-workflows).