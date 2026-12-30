---
title: Créer et publier des schémas
description: Découvrez comment créer, étendre et publier des schémas.
exl-id: 1da53fe0-1d64-4907-ba06-206f69e83d7c
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '573'
ht-degree: 93%
---
# Créer et publier des schémas {#create-publish}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer ou étendre des schémas, définir l’édition de l’écran et publier les modifications de schéma avec une entrée de navigation, de sorte que vos données personnalisées soient synchronisées avec la base de données et accessibles dans Adobe Campaign.

>[!ENDSHADEBOX]

## Création et publication de schémas {#create-schemas}

Vous pouvez créer des schémas, étendre les schémas existants et accéder à des bases de données externes.

### Création ou extension d’un schéma {#create-new}

Pour créer ou étendre un schéma :

1. Accédez à **[!UICONTROL Administration]** > **[!UICONTROL Schémas]**.
1. Cliquez sur **[!UICONTROL Créer un schéma]**.

   ![Boîte de dialogue de création de schéma](assets/schemas-create1.png)

1. Saisissez un espace de noms pour votre schéma (par exemple, `cus` pour les schémas personnalisés).
1. Saisissez un nom et un libellé uniques, puis choisissez si vous souhaitez créer un schéma ou étendre un schéma existant.

1. Cliquez sur **[!UICONTROL Créer]**.
   ![Boîte de dialogue de création de schéma](assets/schemas-create2.png)

Le schéma est créé et la structure de schéma générée s’affiche.

Par défaut, le schéma est vide. Vous devez maintenant ajouter les champs que vous souhaitez inclure dans votre schéma à l’aide de l’éditeur de schémas :

1. Cliquez sur l’icône en forme de crayon dans la section **[!UICONTROL Contenu]** de l’écran des détails du schéma.
1. Ajoutez les éléments nécessaires. Voici un exemple de structure de schéma personnalisée :

   ![Boîte de dialogue de création de schéma](assets/schemas-create3.png)

1. Cliquez sur le bouton **[!UICONTROL Vérifier]** pour vérifier la structure XML de votre schéma avant d’enregistrer. Les erreurs identifiées s’affichent en bas de l’écran, par exemple « Format XML non valide ».

   ![Erreurs de la boîte de dialogue de création de schéma](assets/schemas-create3bis.png)

1. Corrigez les erreurs éventuelles, puis enregistrez vos modifications pour générer le schéma.

### Définition de la modification d’écran {#define-attributes}

Après avoir créé le schéma, vous devez définir la modification d’écran.

Pour plus d’informations sur l’écran de définition d’écran et la façon d’y accéder, consultez la section [Accéder à la définition d’écran](schemas-browse-access.md#screen-def).

Dans notre exemple, nous ajoutons simplement deux champs personnalisés :

1. Cliquez sur le bouton **[!UICONTROL Modification d’écran]** dans la vue des détails du schéma pour accéder à la définition d’écran.

1. Cliquez sur l’icône représentant des points de suspension au-dessus du tableau **[!UICONTROL Liste de champs personnalisés]** et choisissez **[!UICONTROL Sélectionner des attributs]**.
1. Sélectionnez les champs personnalisés à ajouter et confirmez votre choix.

   ![Boîte de dialogue de création de schéma](assets/schemas-create4.png)

## Publication et synchronisation de schémas {#publish}

Après avoir créé ou modifié un schéma, vous devez le publier pour synchroniser le schéma logique avec la structure physique de la base de données.

### Publication des modifications du schéma {#publish-changes}

>[!CAUTION]
>
>La publication des modifications du schéma modifie la structure de la base de données. Assurez-vous de comprendre l’impact de ces modifications avant de confirmer la publication.

Pour publier vos modifications de schéma :

1. Accédez à **[!UICONTROL Administration]** > **[!UICONTROL Schémas]** pour accéder à la liste des schémas.
1. Cliquez sur **[!UICONTROL Publication]** et confirmez.

   ![Boîte de dialogue de publication de schéma affichant les modifications à appliquer](assets/schemas-publish1.png)

1. Dans la liste, sélectionnez le schéma à synchroniser.

   ![Boîte de dialogue de publication de schéma affichant les modifications à appliquer](assets/schemas-publish2.png)

1. Vérifiez le script SQL qui sera exécuté pour mettre à jour la structure de la base de données.
1. Cliquez sur **[!UICONTROL Publier]** et confirmez pour lancer la publication.

>[!NOTE]
>
>Le processus peut prendre un certain temps en fonction de la taille de votre base de données et de la complexité des modifications.

### Création d’une entrée de navigation {#navigation}

Après avoir publié un schéma personnalisé, vous pouvez créer une entrée de navigation dans l’Explorateur pour accéder à vos données personnalisées :

1. Accédez au menu **[!UICONTROL Explorateur]** et sélectionnez un dossier dans lequel vous souhaitez placer votre schéma personnalisé.
1. Cliquez sur l’icône représentant des points de suspension, puis sur **[!UICONTROL Créer un dossier]**.
   ![Création d’une entrée de navigation pour le schéma personnalisé](assets/schemas-publish3.png)
1. Ajoutez un libellé et choisissez votre schéma dans le champ **[!UICONTROL Type de dossier]**.
   ![Création d’une entrée de navigation pour le schéma personnalisé](assets/schemas-publish5.png)
1. Le schéma personnalisé est désormais accessible à partir de la vue **[!UICONTROL Explorateur]**.

À partir du nouveau dossier, vous pouvez effectuer les opérations suivantes :

* Afficher la liste des enregistrements dans votre schéma personnalisé
* Créer de nouveaux enregistrements
* Modifier et supprimer des enregistrements existants
* Personnaliser les colonnes affichées par défaut dans la vue Liste
