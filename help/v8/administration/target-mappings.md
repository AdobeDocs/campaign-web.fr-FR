---
title: Gérer les mappings de ciblage
description: Découvrez comment gérer les mappings de ciblage.
exl-id: 144d5650-9632-4af3-b64e-f6e81503a621
TQID: 'https://experienceleague.adobe.com/z1xVr4EklA-E-ftQfChptYCaC0zYrdY0Ykr-cDI8sM8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '952'
ht-degree: 82%
---
# Gérer les mappings de ciblage {#target-mappings}

>[!CONTEXTUALHELP]
>id="acw_targetmapping_list"
>title="Mappings de ciblage "
>abstract="Mappings de ciblage"

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment utiliser des mappings de ciblage qui lient les canaux de communication aux données des destinataires, vérifier les mappings existants et créer un nouveau mapping, afin de cibler la population qui répond à vos besoins.

>[!ENDSHADEBOX]

## À propos des mappings de ciblage {#about}

Chaque canal de communication utilise un mapping de ciblage par défaut pour cibler ses destinataires. Par défaut, les modèles de diffusion par e-mail et SMS ciblent les **[!UICONTROL destinataires]**. Leur mapping de ciblage utilise donc les champs de la table **nms:recipient**. Pour les notifications push, le mapping de ciblage par défaut est **Applications abonnées (nms:appSubscriptionRcp)**, qui est lié à la table des personnes destinataires.

Les mappings de ciblage sont accessibles à partir du menu **[!UICONTROL Administration]** > **[!UICONTROL Mappings de ciblage]**. Depuis cet écran, vous pouvez accéder aux détails de chaque mapping de ciblage ou en créer de nouveaux en fonction de vos besoins.

![Écran de la liste des mappings de ciblage affichant les mappings disponibles](assets/target-mappings-list.png)

Pour plus d’informations sur les mappings de ciblage intégrés fournis avec Adobe Campaign, reportez-vous à la [documentation de la console cliente Campaign v8](https://experienceleague.adobe.com/docs/campaign/campaign-v8/audience/add-profiles/target-mappings.html?lang=fr){target="_blank"}.

## Créer un mapping de ciblage {#create-mapping}

>[!CONTEXTUALHELP]
>id="acw_targetmapping_properties"
>title="Propriétés du mapping de ciblage"
>abstract="La section **[!UICONTROL Propriétés]** vous permet de définir des paramètres génériques pour le mapping de ciblage et la population ciblée."

>[!CONTEXTUALHELP]
>id="acw_targetmapping_mapping"
>title="Mapping du mapping de ciblage"
>abstract="La section **[!UICONTROL Mapping]** vous permet d’identifier les attributs du schéma du mapping de ciblage à utiliser pour les différents champs d’adresses de diffusion."

>[!CONTEXTUALHELP]
>id="acw_targetmapping_denylist"
>title="Liste bloquée du mapping de ciblage"
>abstract="Liste bloquée du mapping de ciblage"

>[!CONTEXTUALHELP]
>id="acw_targetmapping_storage"
>title="Stockage du mapping de ciblage"
>abstract="La section **[!UICONTROL Stockage]** vous permet d’identifier l’emplacement où les logs doivent être stockés."

Pour créer un mapping de ciblage, accédez au menu **[!UICONTROL Administration]** > **[!UICONTROL Mappings de ciblage]**. Cliquez sur le bouton **[!UICONTROL Créer un mapping]**, puis suivez les étapes présentées dans les sections ci-dessous.

1. Dans la section **[!UICONTROL Propriétés]**, saisissez un **[!UICONTROL Libellé]** pour le mapping de ciblage.

1. Développez la section **[!UICONTROL Options supplémentaires]** pour configurer les paramètres avancés, tels que le nom interne du mapping de ciblage, son dossier de stockage et sa description.

1. Activez l&#39;option **[!UICONTROL Mapping de ciblage pour les applications mobiles]** si vous ciblez des destinataires d&#39;applications mobiles.

   ![Écran des propriétés des mappings de ciblage affichant les options de population](assets/target-mappings-properties0.png)

   Vous pouvez ensuite effectuer l’une des opérations suivantes :

   * Laissez le champ **[!UICONTROL Schéma des applications abonnées existantes]** vide. Adobe Campaign génère automatiquement le schéma de stockage requis pour vous, en fonction du modèle du destinataire. Vous pouvez utiliser **[!UICONTROL Spécifier des champs supplémentaires]** pour ajouter des champs personnalisés au schéma généré.
   * Select schéma d’application d’abonné existant. Dans ce cas, l’option **[!UICONTROL Spécifier des champs supplémentaires]** est désactivée, puisque le schéma existe déjà, et les champs **[!UICONTROL Dimension de filtrage]** et **[!UICONTROL Dimension de ciblage]** sont automatiquement renseignés en fonction du schéma sélectionné.

   Les mappings de ciblage mobiles utilisent toujours leurs propres schémas de stockage dédiés, avec les logs d&#39;exclusion stockés séparément. L’option **[!UICONTROL Exclusions]**, décrite dans la section **[!UICONTROL Stockage]** ci-dessous, ne s’applique pas aux mappings de ciblage mobiles.

   >[!NOTE]
   >
   >Le suffixe de schéma ne peut pas contenir d’espaces.

1. Sélectionnez la population cible. Vous pouvez, au choix :

   * **[!UICONTROL Utiliser directement la dimension de ciblage]** : sélectionnez la dimension à cibler directement dans la liste des dimensions disponibles.
   * **[!UICONTROL Utiliser les données liées]** : démarrez d’une dimension de ciblage (par exemple, les abonnements), puis passez à la dimension de ciblage que vous souhaitez cibler (par exemple, les destinataires).

   ![Écran des propriétés des mappings de ciblage affichant les options de population](assets/target-mappings-properties.png)

1. Si la dimension sélectionnée n’est pas déjà utilisée par un mapping de ciblage existant, les schémas pour stocker les logs doivent être créés. D’autres options sont disponibles dans la section **[!UICONTROL Stockage]**. Pour plus d’informations, développez la section ci-dessous.

   +++Options de stockage pour les nouvelles dimensions de ciblage

   1. **[!UICONTROL Espace de noms]** : identifiez l’espace de noms qui sera utilisé pour créer les logs.
   1. **[!UICONTROL Suffixe du schéma d’extension]** : indiquez un suffixe pour le nouveau schéma.

      Dans l’exemple ci-dessous, le nom du broadlog est « cusbroadlogSupplier ».

      ![Exemple d’options de stockage pour les nouvelles dimensions de ciblage](assets/target-mappings-new.png)

   1. **[!UICONTROL Logs de diffusion]** : activez les options de cette section pour enrichir les logs d’envoi avec un champ de code segment ou un champ contenant l’adresse IP de diffusion. Par exemple, enregistrez un code segment calculé pendant le workflow dans les logs d’envoi afin d’affiner la cible ultérieurement. Cela permet de cibler les profils avec ce code segment spécifique.

   1. **[!UICONTROL Exclusions]** : indiquez comment stocker les logs d’exclusions.

   1. **[!UICONTROL Logs de tracking]** : activez l’option **[!UICONTROL Générer un schéma pour le tracking]** afin de générer un schéma de stockage pour les logs de tracking.

   +++

1. Utilisez la section **[!UICONTROL Mapping]** pour identifier les attributs du schéma du mapping de ciblage à utiliser pour chaque champ d’adresse de diffusion. Pour chaque champ, sélectionnez l’attribut souhaité à mapper. Vous pouvez également créer une expression pour identifier le champ. Par exemple, appliquez une fonction inférieure à l’attribut address.

   ![Section de mapping affichant la sélection des attributs pour les champs d’adresse de diffusion](assets/target-mappings-mapping.png)

1. Lorsque votre mapping de ciblage est prêt, cliquez sur le bouton **[!UICONTROL Créer]**. Le système crée automatiquement le mapping de ciblage et tous les schémas associés pour les logs.

Une fois votre mapping de ciblage créé, deux sections supplémentaires s’affichent à l’écran :

* **[!UICONTROL Liste bloquée]** : cette section permet d’identifier les attributs du schéma du mapping de ciblage à utiliser pour les listes bloquées.

  ![Section de Liste bloquée affichant la sélection d’attributs](assets/target-mappings-denylisting.png)

* **[!UICONTROL Stockage]** : cette section permet d’identifier les tables à utiliser pour stocker les logs.

  ![Section Stockage présentant les options du tableau pour les logs](assets/target-mappings-storage.png)

  * **[!UICONTROL Schéma des messages]** : identifie le schéma à utiliser pour stocker les logs d’envoi.
  * **[!UICONTROL Messages exclus]** : explique comment gérer le stockage des logs de diffusion et d’exclusion.

    * **[!UICONTROL Stocker les exclusions et les messages dans le même tableau]**
    * **[!UICONTROL Stocker les messages uniquement]** : ne pas stocker les exclusions.
    * **[!UICONTROL Stocker les exclusions et les messages dans des tableaux distincts]** : sélectionnez le schéma à utiliser pour stocker les logs d’exclusion dans le champ **[!UICONTROL Schéma de rejet]**.

  * **[!UICONTROL Logs de tracking]** : choisissez où stocker les logs de tracking et la source du trafic par défaut.
  * **[!UICONTROL Champs supplémentaires]** : indique une liste de champs supplémentaires à stocker dans les logs de diffusion. Ces champs peuvent stocker en permanence des informations sur les personnes individuelles de la cible (par exemple, `recipient/@firstName`) ou stocker des données supplémentaires calculées pendant le workflow (par exemple, `[targetData/@offeCode]`).

    Pour ce faire, sélectionnez **[!UICONTROL Ajouter un champ]**. Identifiez les informations à enregistrer dans le champ **[!UICONTROL Source]** et l’attribut à utiliser dans les logs d’envoi pour enregistrer ces informations dans le champ **[!UICONTROL Destination]**.

    ![Section Champs supplémentaires présentant les options de stockage des données supplémentaires](assets/target-mappings-additional.png){width="50%" zoomable="yes"}