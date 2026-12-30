---
title: Utiliser les formulaires personnalisés
description: Découvrez comment créer, modifier et gérer des enregistrements dans des schémas personnalisés à l’aide de formulaires de saisie de données.
exl-id: c997d676-bfe1-4e28-9e11-41e902a782c1
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '477'
ht-degree: 86%
---
# Utiliser les formulaires personnalisés {#custom-forms}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer et publier des schémas personnalisés, configurer leur définition d&#39;écran et ajouter des entrées de navigation afin de pouvoir créer, modifier et parcourir des enregistrements dans les schémas personnalisés à partir de l&#39;interface utilisateur web.

>[!ENDSHADEBOX]

Les formulaires personnalisés sont des interfaces de saisie de données qui vous permettent de gérer des enregistrements dans des schémas personnalisés directement à partir de l’interface d’utilisation web. Chaque formulaire personnalisé correspond à un schéma personnalisé spécifique et fournit une vue de liste pour parcourir les enregistrements et une vue détaillée pour créer, modifier et supprimer des enregistrements.

Les formulaires personnalisés sont basés sur la définition de formulaire du schéma (définition d’écran), qui configure les champs affichés et leur organisation.

>[!NOTE]
>
>Les formulaires personnalisés ne sont disponibles que pour les schémas dont la définition de formulaire est configurée.

## Créer et publier des schémas personnalisés {#form-schema}

Vous devez d’abord créer et publier vos schémas personnalisés. Pour des consignes détaillées, voir cette [section](schemas-create-publish.md).

Voici le modèle de données utilisé pour cet exemple :

* Une personne destinataire effectue plusieurs achats.
* Un achat est lié à un produit.
* Un produit est lié à une marque.

Pour ce cas d’utilisation, trois schémas sont créés : les schémas Achats, Produits et Marque. Voici un exemple :

![Formulaires personnalisés](assets/schemas-forms.png)

## Configurer la définition d’écran {#form-screen-schema}

Définissez les champs à afficher et leur organisation. Pour des consignes détaillées, voir cette [section](schemas-browse-access.md#screen-def).

Voici un exemple pour le schéma Marque dans lequel la liste personnalisée Produits est ajoutée. Le formulaire affiche alors la liste des produits associés à la marque.

![Formulaires personnalisés](assets/schemas-forms2.png)

Pour le schéma Produits , nous ajoutons la liste personnalisée Achats. Et pour le schéma Achats, les champs Produit et Destinataire.

## Créer des saisies de navigation {#form-screen-entries}

Créez des dossiers dans l’Explorateur pour accéder à votre formulaire personnalisé. Pour des instructions détaillées, voir cette [section](schemas-create-publish.md#navigation).

![Formulaires personnalisés](assets/schemas-forms3.png)

La vue Liste affiche tous les enregistrements de ce schéma. Si le schéma comporte une définition de formulaire configurée, la liste est modifiable et vous pouvez créer, modifier et supprimer des enregistrements.
![Formulaires personnalisés](assets/schemas-forms4.png)

Vous pouvez ensuite effectuer ce qui suit :

* **Afficher et modifier des enregistrements** : cliquez sur un enregistrement dans la vue Liste pour l’ouvrir dans la vue Détail et modifier directement les champs.
* **Créer de nouveaux enregistrements** : cliquez sur le bouton **[!UICONTROL Créer]** et renseignez les champs requis. Pour les champs liés, utilisez l’icône de recherche pour effectuer une sélection parmi les enregistrements associés disponibles.
* **Supprimer des enregistrements** : sélectionnez un enregistrement et utilisez l’action de suppression disponible dans la vue Détails de l’enregistrement ou dans la vue Liste.
* **Afficher les données associées dans les onglets** : accédez aux enregistrements associés via des onglets dédiés dans la vue détaillée (par exemple, afficher tous les produits liés à une marque ou tous les achats liés à un produit).
* **Appliquer des filtres** : utilisez le panneau de filtrage pour affiner la vue Liste et rechercher des enregistrements spécifiques en fonction de n’importe quel champ de votre schéma.
* **Personnaliser les colonnes de la liste** : configurez les colonnes affichées par défaut dans les vues Liste via la définition d’écran.
