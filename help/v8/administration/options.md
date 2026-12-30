---
title: Configurer les options de [!DNL Campaign]
description: Découvrez comment configurer les options de Campaign et créer vos propres options personnalisées.
exl-id: 44f90e34-e72e-4506-90d5-06ab68242d34
TQID: 'https://experienceleague.adobe.com/a3MU21qEI7ggDv-gUT4--glIkWdU05mz14v3U9Q2wnM'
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
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '623'
ht-degree: 95%
---
# Configurer les options de [!DNL Campaign] {#options}

>[!CONTEXTUALHELP]
>id="acw_options_list"
>title="Options"
>abstract="Options"

>[!CONTEXTUALHELP]
>id="acw_options_create"
>title="Option Créer"
>abstract="Option Créer"

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment accéder aux options techniques [!DNL Campaign] et les filtrer, comment créer des options personnalisées et comment limiter l’adresse e-mail de l’expéditeur pour les diffusions, afin de personnaliser l’application en fonction de vos besoins.

>[!ENDSHADEBOX]

Adobe Campaign Web propose des options techniques qui vous permettent de configurer l’application de manière plus spécifique. Certaines de ces options sont intégrées, tandis que d’autres peuvent être ajoutées manuellement selon vos besoins.

>[!IMPORTANT]
>Les options intégrées sont préconfigurées et ne doivent être modifiées que par des personnes expérimentées. Pour toute question ou demande, contactez votre représentant ou représentante Adobe.

## Accéder aux options de Campaign {#access}

Les options sont disponibles à partir du menu **[!UICONTROL Administration]** / **[!UICONTROL Options]**. Utilisez le volet de filtrage pour affiner la liste et trouver rapidement l’option dont vous avez besoin.

![](assets/options-list.png)\
[Liste des options du menu Administration/Options]

>[!NOTE]
>Bien que l’emplacement du menu des options diffère entre la console Adobe Campaign et l’interface d’utilisation web, la liste est identique et fonctionne comme un miroir. Pour plus d’informations sur les options disponibles, consultez la liste des options dans la [documentation de Campaign v7](https://experienceleague.adobe.com/fr/docs/campaign-classic/using/installing-campaign-classic/appendices/configuring-campaign-options){target="_blank"}.

Dans la liste des options, vous pouvez effectuer les actions suivantes :

* **Dupliquer ou supprimer une option** : cliquez sur le bouton représentant des points de suspension et sélectionnez l’action souhaitée.
* **Modifier une option** : cliquez sur le nom de l’option pour ouvrir ses propriétés. Apportez vos modifications et enregistrez-les.
* **Créer une option personnalisée** : cliquez sur le bouton **[!UICONTROL Créer une option]**.

## Créer une option {#create}

L’interface d’utilisation d’Adobe Campaign Web vous permet de créer vos propres options personnalisées en fonction de vos besoins. Cela s’avère particulièrement utile lorsque vous utilisez des activités de workflow **[!UICONTROL Code JavaScript]** pour stocker des données intermédiaires.

Pour créer une option, procédez comme suit :

1. Accédez à la liste des options et cliquez sur **[!UICONTROL Créer une option]**.
1. Attribuez un nom à l’option, sélectionnez son type et définissez la valeur souhaitée.
1. Cliquez sur **[!UICONTROL Créer]** pour créer l’option.

![Interface de création d’options montrant les champs de nom, de type et de valeur](assets/options-create.png)

Les options peuvent servir d’espace de stockage temporaire pour des données, ce qui offre les avantages suivants :

* Valeurs typées : les options prennent en charge les types de données spécifiques, tels que les dates, les entiers, les chaînes, etc.
* Flexibilité : les options permettent aux utilisateurs et aux utilisatrices de stocker et de récupérer les données efficacement sans avoir à gérer des tables de bases de données.

Dans l’exemple ci-dessous, une option personnalisée nommée `sampleOption` est créée avec la valeur initiale « a ». Une activité **[!UICONTROL Code JavaScript]** dans un workflow modifie la valeur de cette option et la stocke dans une variable. La valeur mise à jour s’affiche dans les logs du workflow et est reflétée dans le menu **[!UICONTROL Options]**.

1. Créez l’option.

   ![Interface de création d’option personnalisée montrant le nom `sampleOption` et la valeur initiale « a »](assets/options-sample-create.png)

1. Configurez une activité **[!UICONTROL Code JavaScript]** et démarrez le workflow.

   Interface de configuration de l’activité de code ![JavaScript](assets/options-sample-javascript.png)

1. Exécutez le workflow pour afficher la valeur mise à jour dans les logs du workflow.

   ![Logs de workflow montrant la valeur mise à jour de l’option personnalisée](assets/options-sample-logs.png)

1. La valeur mise à jour est désormais visible dans le menu **[!UICONTROL Options]**.

   ![Menu Options affichant la valeur mise à jour de l’option personnalisée](assets/options-sample-updated.png)

## Restreindre l’adresse e-mail d’expédition pour les diffusions {#restrict-sender-address}

Par défaut, les spécialistes du marketing peuvent saisir n’importe quelle adresse dans le champ **[!UICONTROL E-mail d’expédition]** d’une diffusion par e-mail. Pour restreindre ce champ à une liste prédéfinie d’adresses, créez ou modifiez l’option `NmsDelivery_senderAddressMask` intégrée et définissez sa valeur sur une liste séparée par des virgules des adresses d’expédition autorisées, par exemple `abc@adobe.com,bcd@adobe.com`.

![Option permettant de restreindre les valeurs dans le menu De](assets/option-restrict-from.png)

Une fois que cette option a une valeur, le champ **[!UICONTROL E-mail d’expédition]** devient une liste déroulante contenant uniquement ces adresses, au lieu d’un champ de texte libre. Si l’option n’existe pas ou si sa valeur est vide, le champ reste en texte libre, comme auparavant.

![Valeurs disponibles dans un e-mail](assets/option-restrict-from2.png)

Cette restriction est globale. Elle s’applique à chaque marque et modèle de diffusion et ne prend pas en charge les champs de personnalisation, mais uniquement les adresses statiques.

Pour plus d’informations sur le champ **[!UICONTROL E-mail d’expédition]**, consultez [Configurer le contenu de l’e-mail](../email/edit-content.md#edit-content).
