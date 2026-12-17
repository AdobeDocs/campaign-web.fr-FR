---
title: Migration des utilisateurs et utilisatrices techniques vers Adobe Developer Console
description: Découvrez comment migrer la gestion des accès utilisateur de Campaign Standard vers Campaign v8
feature: Technote
role: Admin
exl-id: a7f333ba-0b84-47de-8f91-b6c8f3f3322a
TQID: 'https://experienceleague.adobe.com/mzGXV-UDaMU1UlCJPmmP6jPD9jSdRLesXnsHPvUfbRY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: ab81f6c3-9317-564f-af92-6670a8784294
    internal-label: Technote
subfeature_v2:
  - id: bf97c196-a4d1-4fa3-a151-e68a114c8ac0
    internal-label: REST API
  - id: e3988c18-3cfa-4f16-b812-ac2d2b1056fa
    internal-label: Permissions
  - id: efa38731-2723-4334-8d8b-a778af834835
    internal-label: Access management
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: f4a1136890e690d81132a520fa2cbd957109a225
workflow-type: tm+mt
source-wordcount: '1485'
ht-degree: 6%
---
# Gestion de l’accès des utilisateurs de Campaign Standard à Campaign v8 {#user-management-acs}

Adobe Campaign Standard et Adobe Campaign v8 permettent aux utilisateurs de définir et de gérer des autorisations pour différents utilisateurs/opérateurs. Ces autorisations se composent de droits spécifiques qui accordent aux utilisateurs l’accès à diverses fonctionnalités du produit. Toutefois, les deux produits utilisent des approches et des implémentations distinctes pour gérer l’accès des utilisateurs et utilisatrices.

Les concepts ci-dessous sont utilisés dans Adobe Campaign Standard et Campaign v8 pour gérer l’accès des utilisateurs et utilisatrices :

| Campaign Standard | Campaign v8 |
|---------|----------|
| Utilisateur | Opérateur |
| Rôle | Droit nommé |
| Groupe de sécurité | Groupe D’Opérateurs |
| Organizational unit | Autorisation Dossier |

## Approche de migration du groupe de sécurité vers le groupe d’opérateurs

>[!IMPORTANT]
>
>Les fonctionnalités de ces rôles/droits nommés peuvent varier dans l’implémentation, ce qui peut entraîner des problèmes d’autorisation (par exemple, élévation des privilèges ou perturbations des fonctionnalités). Nous recommandons aux utilisateurs de passer en revue ces mappages après la transition pour garantir un contrôle d’accès approprié. [En savoir plus sur les autorisations](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/admin/permissions/manage-permissions)

Le tableau ci-dessous décrit l’approche de migration des groupes de rôles utilisateur lors de la transition de Adobe Campaign Standard vers Campaign v8. Dans Campaign Standard, un **groupe de sécurité**, appelé **groupe d’opérateurs** dans Campaign v8, est utilisé pour affecter un ensemble de rôles à un utilisateur. Bien que certains groupes de sécurité/groupes d’opérateurs soient disponibles par défaut, les utilisateurs peuvent créer des groupes ou modifier des groupes existants si nécessaire.

| | **Campaign Standard** | **Campaign v8** |
|---------|----------|---------|
| **Terminologie**  | Groupe de sécurité | Groupe D’Opérateurs |

Dans Adobe Campaign Standard et Campaign v8, les **groupes de sécurité** et les **groupes d’opérateurs** sont mappés sur les profils de produit dans Admin Console. Si vous souhaitez affecter un **groupe de sécurité** ou un **groupe d’opérateurs** à un utilisateur, vous pouvez lier le **profil de produit** correspondant dans Admin Console. Cette association est synchronisée lorsque l’utilisateur se connecte. [En savoir plus sur le profil de produit](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/admin/permissions/manage-permissions)

| **Groupe de sécurité Campaign Standard** | **Groupe d’opérateurs Campaign v8** |
|----------|---------|
| Administrateurs | Administrateurs |
| Responsables de la diffusion | Administrateurs |
| Superviseurs de workflow | Superviseurs de workflow  |

## Approche de migration des rôles utilisateur vers les droits nommés

>[!IMPORTANT]
>
>Lors de la migration de Adobe Campaign Standard vers Campaign v8, les utilisateurs disposant du rôle **Modèle de données** mais pas de **Administration** obtiendront automatiquement l’accès **Administration**, car la création d’un schéma dans Campaign v8 nécessite des droits d’administration. Pour éviter cela, supprimez leur rôle de **modèle de données** avant la migration.

Dans Adobe Campaign Standard, le terme **rôle d’utilisateur** est appelé **droit nommé** dans Campaign v8. Le tableau ci-dessous décrit la terminologie utilisée pour **Droits nommés** dans Campaign v8 correspondant à **rôles d’utilisateur** dans Campaign Standard.

| **Rôle d’utilisateur Campaign Standard** | **Droit nommé dans Campaign v8** | **Description**  |
|----------|---------|---------|
| Administration | Administration | L’utilisateur disposant du droit d’administration dispose d’un accès complet à l’instance. |
| Modèle de données  | Administration | Droit pour exécuter des publications et créer des ressources personnalisées. Fonctionnalité liée à la création de schémas disponible pour l’administrateur dans Campaign v8.  |
| Délivrabilité  | Administration  | Droit pour valider les diffusions préalablement analysées.  |
| Exporter | Exporter | Droit pour exporter des données.  |
| Accès aux fichiers  | Accès aux fichiers  | Droit pour valider les diffusions préalablement analysées.  |
| Import générique  | Import  | Droit pour l&#39;import de données génériques |
| Préparation des diffusions | Préparation des diffusions | Droit pour créer, modifier, préparer et supprimer des diffusions.  |
| Exécution du script SQL | Exécution du script SQL | Droit pour exécuter toute commande SQL directement sur la base de données. |
| Démarrer les diffusions  | Démarrer les diffusions  | Droit pour valider les diffusions préalablement analysées.  |
| Exécution des commandes système | Exécution du programme | Droit pour exécuter des commandes système sur le serveur. |
| Workflow | Workflow | Droit pour gérer l&#39;exécution des workflows, démarrer, arrêter, mettre en pause, etc. |

## Approche de la migration depuis l’entité organisationnelle

>[!IMPORTANT]
>
>Les entités organisationnelles dans Adobe Campaign Standard sans **Toutes (toutes)** en tant que parent direct ou indirect ne seront pas migrées vers Campaign v8.
></br>
>Les utilisateurs appartenant à plusieurs groupes de sécurité sont affectés à l&#39;entité organisationnelle du groupe de sécurité ayant le rang le plus élevé. Si plusieurs groupes comportent des entités de niveau supérieur parallèles, le système sélectionne l’entité organisationnelle de l’utilisateur dans Campaign Standard et l’utilisateur n’a accès qu’à l’entité organisationnelle sélectionnée par le système et à ses enfants. Dans Campaign v8, après la migration, l’utilisateur aurait accès à **toutes les entités organisationnelles attribuées et leurs enfants**, ce qui pourrait augmenter les privilèges. Pour éviter cela, évitez d&#39;affecter des utilisateurs à des groupes de sécurité ayant des entités organisationnelles parallèles. En savoir plus sur l’affectation d’entité organisationnelle parallèle [&#128279;](#parallel-assignments).


Dans Adobe Campaign Standard, l’**entité organisationnelle** est mappée au modèle de hiérarchie **Dossier** existant dans Campaign v8 afin de conserver un contrôle d’accès similaire. [En savoir plus sur la gestion des dossiers](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/admin/permissions/folder-permissions)

| | **Campaign Standard** | **Campaign v8** |
|---------|----------|---------|
| **Terminologie**  | Organizational unit | Dossier |


### À propos de l’affectation parallèle d’entités organisationnelles {#parallel-assignments}

Une affectation d’entité organisationnelle parallèle a lieu lorsqu’un utilisateur a accès à plusieurs entités (affectées via des groupes de sécurité) qui existent dans des branches distinctes de la hiérarchie sans avoir accès à une entité organisationnelle parent commune. Cela crée un risque de sécurité lors de la migration.

Prenons l’exemple de la hiérarchie d’entités organisationnelles suivante :

![Exemple de diagramme d&#39;affectation d&#39;entité organisationnelle parallèle](assets/do-not-localize/parallel-org-units-sample.png){width="50%" zoomable="yes"}

Une affectation sans entités organisationnelles parallèles se présenterait comme suit :

![Sans exemple de diagramme d’entité organisationnelle parallèle](assets/do-not-localize/without-parallel-org-units-assignment.png){width="50%" zoomable="yes"}

Ici, l’utilisateur a accès aux entités organisationnelles A, A1 et A2-1, toutes connectées sous l’entité organisationnelle parent A. L’utilisateur peut accéder à tous les éléments sous A.

L&#39;affectation suivante contient des entités organisationnelles parallèles :

![Avec un exemple de diagramme d’entité organisationnelle parallèle](assets/do-not-localize/with-parallel-org-units-assignment.png){width="50%" zoomable="yes"}

L’utilisateur a accès à A1-1, A2 et A2-1, qui existent dans des branches distinctes sans parent affecté commun.


**Incidences sur la sécurité**

* Dans Campaign Standard, le système sélectionne une entité organisationnelle de niveau supérieur (A1-1 ou A2) pour l’utilisateur ou l’utilisatrice, ce qui limite l’accès à cette entité et à ses enfants.
* Après la migration vers Campaign V8, l’utilisateur accède aux ressources de toutes les entités organisationnelles affectées et de leurs enfants.

**Résolution**

L’affectation parallèle d’entités organisationnelles peut être résolue en veillant à ce que toutes les entités organisationnelles affectées à un utilisateur appartiennent à une seule entité parente commune, également affectée à l’utilisateur.

Voici quelques moyens d’y parvenir :

1. Supprimer l’accès à plusieurs branches : révoquez l’accès à plusieurs branches parallèles et assurez-vous que tous les accès se trouvent sous un seul parent.
1. Attribuer un parent commun : accordez l’accès à une entité organisationnelle parente commune appropriée qui comprend tous les points d’accès nécessaires.
1. Restructurer la hiérarchie : modifiez la structure de l’entité organisationnelle pour placer tous les accès nécessaires sous une seule branche.

Pour l’exemple ci-dessus où un utilisateur a accès à A1-1, A2 et A2-1, les étapes de résolution spécifiques sont les suivantes :

1. Supprimez l’accès à plusieurs branches :

   1. Révoquer l’accès à A1-1, en ne laissant que l’accès à A2 (qui inclut A2-1), ou
   1. Révoquez l’accès à A2 et A2-1, en ne laissant que l’accès à A1-1.

1. Attribuez un parent commun :

   1. Accorder l’accès à l’entité organisationnelle A, qui est le parent commun de A1-1 et A2, ou
   1. Accorder l’accès à Tous, ce qui couvre l’ensemble de la hiérarchie

1. Restructurez la hiérarchie :

   1. Déplacez A1-1 sous A2, ou
   1. Déplacer A2 et A2-1 sous A1-1


## Approche de migration à partir du programme

Dans Campaign v8, les **programmes** sont représentés sous la forme de **dossiers**. Campaign v8 permet de créer des dossiers et de restreindre leur accès.

En utilisant les **groupes** et **droits nommés**, les **opérateurs** peuvent se voir accorder l’accès à des **dossiers** spécifiques dans la hiérarchie de navigation, avec la possibilité d’attribuer des autorisations de lecture, d’écriture et de suppression. [En savoir plus sur la gestion des dossiers](https://experienceleague.adobe.com/fr/docs/campaign/campaign-v8/admin/permissions/folder-permissions)

Puisqu’un **programme** est traité comme un **dossier** dans Campaign v8, son accès peut être géré de la même manière que n’importe quel autre dossier. Après la migration, les administrateurs Campaign Standard peuvent suivre les étapes suivantes :

1. Dans l’explorateur, cliquez avec le bouton droit sur un dossier et sélectionnez **[!UICONTROL Propriétés...]**.

1. Accédez à l’onglet **[!UICONTROL Sécurité]**.

1. Modifiez les autorisations du groupe d’opérateurs en fonction du modèle d’accès souhaité. 

## Mappage du profil de produit pour accéder aux API REST 

Pour accéder aux API transactionnelles à partir de l&#39;instance d&#39;exécution dans Campaign v8, un nouveau **profil de produit** est requis, en plus des profils de produit **Administrateur** et **Message Center**. Ce nouveau **profil de produit** sera ajouté aux comptes techniques existants ou précréés dans Campaign Standard.

Après la migration, les utilisateurs de Campaign Standard doivent vérifier leurs **mappages de profils de produit** et attribuer le **profil de produit** approprié s&#39;ils ne souhaitent pas lier leurs **comptes techniques** au **profil de produit administrateur**. Pour les intégrations futures, nous vous recommandons d’utiliser l’**ID client** de Campaign v8 dans l’**URL REST** au lieu de l’ancien **ID client** de Campaign Standard.

## Migration de l&#39;accès aux ressources Campaign intégrées pour les opérateurs Campaign Standard

Les opérateurs migrés depuis Campaign Standard disposeront d&#39;un accès en lecture à des ressources intégrées spécifiques dans Campaign v8.

## Groupes et rôles de sécurité non migrés {#non-migrated-groups-roles}

Vous trouverez ci-dessous une liste des rôles Campaign Standard qui n’ont pas été transférés :

* Compte Relais Par Défaut 

* Push Message Center 

Vous trouverez ci-dessous une liste des mappages de groupes de sécurité Campaign Standard qui n’ont pas fait l’objet d’une transition.

* Agents Message Center

* Agents Push Message Center

* Chargés d&#39;application Adobe Experience Manager

* Compte Relais

>[!NOTE]
>
>Les rôles personnalisés créés et affectés aux utilisateurs dans Adobe Campaign Standard ne seront pas migrés vers Adobe Campaign v8.
