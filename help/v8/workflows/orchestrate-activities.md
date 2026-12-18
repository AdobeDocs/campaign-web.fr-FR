---
audience: end-user
title: Créer des workflows à l’aide d’Adobe Campaign Web
description: Découvrez comment créer des workflows à l’aide d’Adobe Campaign Web.
exl-id: 0c8e2158-518c-4620-9971-00ed2eccdd4f
TQID: 'https://experienceleague.adobe.com/D9lkZe8AvBCas-wt-Fe6GLaAoBR-JJNfAHSrRrpkP-w'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '1862'
ht-degree: 92%
---
# Orchestrer les activités {#orchestrate}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment ajouter et connecter des activités sur la zone de travail visuelle du workflow, utiliser la barre d’outils pour parcourir et manipuler le diagramme, et enregistrer ou ignorer vos modifications pour que votre workflow reste organisé.

>[!ENDSHADEBOX]

Une fois que vous avez [créé un workflow](create-workflow.md), à partir du menu de workflow ou au sein d’une campagne, vous pouvez commencer à orchestrer les différentes tâches qu’il exécutera. Pour ce faire, une zone de travail visuelle dédiée vous permet de créer un diagramme de workflow. Dans ce diagramme, vous pouvez ajouter différentes activités et les enchaîner dans un ordre séquentiel. Des barres de défilement horizontales et verticales s’affichent autour de la zone de travail, ce qui vous permet de parcourir les workflows volumineux en faisant glisser directement la souris sur la zone à afficher.

## Ajouter des activités {#add}

À ce stade de la configuration, le diagramme comporte une icône de démarrage, qui représente le début de votre workflow. Pour ajouter votre première activité, cliquez sur le bouton **+** associé à l’icône de démarrage.

La liste des activités pouvant être ajoutées au diagramme s’affiche. Les activités disponibles dépendent de votre position dans le diagramme de workflow. Par exemple, lorsque vous ajoutez votre première activité pour démarrer votre workflow, vous pouvez cibler une audience, fractionner le chemin du workflow ou définir une activité **Attente** pour retarder l’exécution du workflow. Après une activité **Créer une audience**, vous pouvez affiner votre cible avec des activités de ciblage, envoyer une diffusion à votre audience avec des activités de canal ou organiser le processus du workflow avec des activités de contrôle de flux.

![Icône de démarrage du workflow et options d’activité](assets/workflow-start.png){zoomable="yes"}

Une fois qu’une activité a été ajoutée au diagramme, un volet s’affiche à droite. Il vous permet de configurer l’activité nouvellement ajoutée avec des paramètres spécifiques. Des informations détaillées sur la configuration de chacune des activités sont disponibles dans [cette section](activities/about-activities.md).

![Panneau de configuration des activités](assets/workflow-configure-activities.png){zoomable="yes"}

Répétez ce processus pour ajouter autant d’activités que vous le souhaitez en fonction des tâches que votre workflow exécute. Vous pouvez également insérer une nouvelle activité entre deux activités. Pour ce faire, cliquez sur le bouton **+** sur la transition entre les activités, puis sélectionnez l’activité souhaitée et configurez-la dans le volet de droite.

Pour supprimer une activité, sélectionnez-la dans la zone de travail et cliquez sur l’icône **Supprimer** dans les propriétés de l’activité. Consultez [Supprimer et déconnecter les activités](#delete) pour connaître les options disponibles.

>[!TIP]
>
>Vous pouvez personnaliser le nom des transitions entre chaque activité. Pour ce faire, sélectionnez la transition et modifiez son libellé dans le volet de droite.

## Barre d’outils {#toolbar}

La barre d’outils, située dans le coin supérieur droit de la zone de travail, offre des options permettant de manipuler facilement les activités et de naviguer dans la zone de travail.

* **Mode de sélection multiple** : sélectionnez plusieurs activités pour les supprimer toutes en même temps ou pour les copier et les coller. Voir [cette section](#copy).
* **Ajouter une branche** : cliquez sur le bouton **+** de la barre d’outils pour créer une branche d’exécution distincte sur la zone de travail. Le résultat est équivalent à l’utilisation d’une activité [Branchement](activities/fork.md) pour les chemins parallèles, mais le diagramme est plus clair graphiquement.
* **Faire pivoter** : retournez la zone de travail verticalement.
* **Ajuster à l’écran** : adaptez le niveau de zoom de la zone de travail à votre écran.
* **Zoom arrière**/**Zoom avant** : effectuez un zoom arrière ou avant dans la zone de travail.
* **Afficher la carte** : ouvre un instantané de la zone de travail indiquant où vous vous trouvez.

![Options de la barre d’outils pour la zone de travail du workflow](assets/workflow-toolbar.png){zoomable="yes"}{width="50%"}

## Enregistrer ou ignorer vos modifications {#save-cancel}

Utilisez le bouton **[!UICONTROL Enregistrer]**, en haut de l’écran, pour enregistrer les modifications apportées à votre workflow.

Dès que vous apportez une modification, un bouton **[!UICONTROL Annuler]** est également disponible à côté de **[!UICONTROL Enregistrer]**. Cliquez dessus pour ignorer toutes les modifications non enregistrées et restaurer la dernière version enregistrée du workflow. Comme cette action est irréversible, un message de confirmation s’affiche avant l’abandon des modifications.

## Gérer des activités {#manage}

Lors de l’ajout d’activités, des boutons d’action sont disponibles dans le panneau des propriétés, vous permettant d’effectuer plusieurs opérations.

![Boutons d’action d’activité](assets/activity-action.png){zoomable="yes"}

Vous pouvez ainsi :

* **Supprimer** l’activité à partir de la zone de travail. Voir [cette section](#delete-activity).
* **Désactivez/activez** l’activité. Lorsque le workflow est exécuté, les activités désactivées et les activités qui suivent sur le même chemin ne sont pas exécutées et le workflow est arrêté.
* **Mettez en pause/Reprenez** l’activité. Lorsque le workflow est exécuté, il s’arrête quand l’activité est en pause. La tâche correspondante, ainsi que toutes les suivantes dans le même chemin, ne sont pas exécutées.
* **Copiez** l’activité. Voir [cette section](#copy).
* **Déplacez** une activité et tous ses nœuds enfant vers une autre transition. Voir [cette section](#move).
* Accédez aux **Options d’exécution** de l’activité.
* Accédez aux **Logs et tâches** de l’activité.

>[!NOTE]
>
>Une activité désactivée ne produit aucune donnée. Vous ne pouvez donc pas démarrer le workflow si une activité activée a besoin de ces données, même avec d’autres activités entre les deux. Pour arrêter le workflow à une activité, mettez l’activité en pause à la place.

Plusieurs activités de **Ciblage**, telles que **Combiner** ou **Déduplication**, vous permettent de traiter la population restante et de l’inclure dans une transition de sortie supplémentaire. Par exemple, si vous utilisez une activité **Partage**, le complément est constitué de la population qui ne correspond à aucun des sous-ensembles définis précédemment. Pour utiliser cette fonctionnalité, activez l’option **Générer le complément**.

![Partager l’activité avec l’option complémentaire](assets/workflow-split-complement.png)

## Déplacer ou copier des activités {#move-copy}

### Activités de copier-coller {#copy}

Vous pouvez copier des activités de workflow et les coller dans n’importe quel workflow. Le workflow de destination peut se trouver dans un autre onglet du navigateur.

Pour copier des activités, vous avez deux possibilités :

* Copier une activité à l’aide du bouton d’action.

  ![Bouton Copier une seule activité](assets/workflow-copy.png){zoomable="yes"}{width="70%"}

* Copier plusieurs activités à l’aide du bouton de la barre d’outils.

  ![Bouton Copier plusieurs activités](assets/workflow-copy-2.png){zoomable="yes"}{width="70%"}

Pour coller les activités copiées, cliquez sur le bouton **+** sur une transition et sélectionnez « Coller l’activité X ».

![Option Coller les activités copiées](assets/workflow-copy-3.png){zoomable="yes"}{width="50%"}

### Déplacer des activités et leurs nœuds enfant {#move}

Journey Optimizer vous permet de déplacer une activité, ainsi que l’ensemble du contenu de ses nœuds enfant (y compris toutes les transitions et activités qu’elle contient), à la fin d’une autre transition au sein du même workflow.

Ce processus déconnecte l’activité et tout ce qui se trouve dans sa transition sortante de l’emplacement initial, en la déplaçant vers la nouvelle transition cible.

Pour déplacer une activité, procédez comme suit :

1. Sélectionnez l’activité que vous souhaitez déplacer.
1. Dans le volet des propriétés de l’activité, cliquez sur le bouton **Déplacer**.
1. Sélectionnez la transition où vous souhaitez placer l’activité et sa transition sortante, puis confirmez.

![Déplacer l’activité et les nœuds enfants](assets/activity-move.png)

## Supprimer et déconnecter des activités {#delete}

### Supprimer une activité {#delete-activity}

Pour supprimer une activité, sélectionnez-la dans la zone de travail et cliquez sur l’icône **Supprimer** dans les propriétés de l’activité. Une boîte de dialogue de confirmation s’affiche.

* Si l’activité n’est connectée à aucune autre activité, confirmez sa suppression.

  ![Supprimer une seule activité](assets/workflow-delete.png)

* Si l’activité est connectée à une ou plusieurs activités suivantes, choisissez la manière de les gérer :

  ![Supprimer plusieurs activités](assets/workflow-delete2.png)

  * **Supprimer toutes les activités suivantes** : supprime l’activité et chaque activité qui la suit sur le même chemin.
  * **Supprimer uniquement cette activité** : supprime uniquement l’activité sélectionnée et reconnecte le chemin d’accès restant. Cette option n’est disponible que si l’activité a un seul successeur.
  * **Supprimer et créer une nouvelle branche** : supprime l’activité sélectionnée mais conserve ses activités suivantes, en les déplaçant dans une nouvelle branche distincte.

Cliquez sur **Supprimer** pour confirmer votre choix, ou sur **Annuler** pour fermer la boîte de dialogue sans rien supprimer.

### Déconnecter une transition {#disconnect-transition}

Vous pouvez dissocier deux activités sans supprimer aucune d’entre elles. Les activités placées après la transition déconnectée ne sont pas supprimées : elles sont déplacées dans une nouvelle branche distincte du workflow.

Vous pouvez ainsi réorganiser le diagramme du workflow, par exemple pour mettre temporairement de côté un groupe d’activités que vous souhaitez conserver, sans avoir à supprimer et à recréer les activités.

Vous pouvez effectuer cette opération en une seule transition :

1. Sélectionnez la transition que vous souhaitez déconnecter.

1. Cliquez sur l’icône **Déconnecter** dans les propriétés de la transition.

   ![Icône Déconnecter dans le volet des propriétés de la transition](assets/workflow-transition.png)

   Cette icône n’est disponible que lorsque la transition mène à une activité en aval. Une boîte de dialogue de confirmation s’affiche.

1. Cliquez sur **Déconnecter** pour confirmer ou sur **Annuler** pour fermer la boîte de dialogue sans rien déconnecter.

   ![Boîte de dialogue de confirmation de déconnexion de la transition](assets/workflow-transition2.png)

Si l’activité source comporte plusieurs transitions sortantes (par exemple, une activité **Partage** avec plusieurs branches de résultats ou une activité **Branchement**), vous pouvez supprimer l’une d’elles individuellement depuis le volet des propriétés de l’activité :

1. Sélectionnez l’activité, puis localisez la transition à supprimer dans la section **Segment**.

1. Cliquez sur l’icône de corbeille située en regard de cette transition. Une boîte de dialogue de confirmation s’affiche.

   ![Icône Corbeille en regard d’un résultat de segment](assets/workflow-transition3.png)

1. Cliquez sur **Supprimer** pour confirmer ou sur **Annuler** pour fermer la boîte de dialogue sans rien supprimer.

   ![Boîte de dialogue de confirmation de suppression de la transition](assets/workflow-transition4.png)

## Options d’exécution {#execution}

Toutes les activités permettent de gérer les options d’exécution. Sélectionnez une activité et cliquez sur le bouton **Options d’exécution**. Vous pouvez ainsi définir le mode d’exécution et le comportement de l’activité en cas d’erreur.

![Panneau Options d’exécution](assets/workflow-execution-options.png){zoomable="yes"}{width="70%"}

### Propriétés {#properties}

>[!CONTEXTUALHELP]
>id="acw_workflow_activity_execution_options_properties"
>title="Propriétés d’une activité"
>abstract="Dans cette section, vous pouvez configurer les paramètres d’exécution d’une activité, notamment l’action à effectuer, la durée maximale, le fuseau horaire, l’affinité machine et le comportement asynchrone."

Le champ **Exécution** vous permet de définir l&#39;action à effectuer au moment du démarrage de la tâche.

Le champ **Durée d’exécution maximum** vous permet d’indiquer une durée de type « 30 s » ou « 1 h ». Si l’activité n’est pas terminée une fois la durée écoulée, une alerte est déclenchée, ce qui n’a par ailleurs aucun impact sur le fonctionnement du workflow.

Le champ **Fuseau horaire** vous permet de sélectionner le fuseau horaire de l’activité. Adobe Campaign gère les décalages horaires entre plusieurs pays sur par la même instance. La configuration appliquée est paramétrée lors de la création de l’instance.

Le champ **Affinité** vous permet de forcer l’exécution d’un workflow ou d’une activité de workflow sur une machine en particulier. Pour cela, vous devez définir une ou plusieurs affinités au niveau du workflow ou de l’activité concernée.

Le champ **Comportement** vous permet de définir la marche à suivre en cas de tâches asynchrones.

### Gestion des erreurs {#execution-options}

>[!CONTEXTUALHELP]
>id="acw_workflow_activity_execution_options_error"
>title="Script d&#39;initialisation"
>abstract="Dans cette section, vous pouvez définir ce qui se passe en cas d’échec d’une activité. Vous pouvez choisir des actions telles que l’arrêt du workflow, le passage à l’activité suivante ou le déclenchement d’un processus de gestion des erreurs personnalisé."

Dans le champ **En cas d’erreur**, vous pouvez définir l’action à effectuer si l’activité rencontre une erreur. Consultez cette [section](workflow-settings.md#error-settings).

### Script d&#39;initialisation {#initialization-options}

>[!CONTEXTUALHELP]
>id="acw_workflow_activity_execution_options_initialization"
>title="Script d&#39;initialisation"
>abstract="Dans cette section, vous pouvez ajouter du code JavaScript qui s’exécute au démarrage de l’activité. Cela permet d’initialiser des variables, de définir des paramètres ou de préparer des données spécifiques à l’exécution de cette activité."

Ce **script d’initialisation** vous permet d’initialiser des variables ou de modifier des propriétés d’activité. Cliquez sur le bouton **Modifier le code** et saisissez l’extrait de code à exécuter. Le script est appelé lors de l’exécution de l’activité. Consultez la section relative aux [variables d’événement](../workflows/event-variables.md).

## Exemple {#example}

Voici un exemple de workflow permettant d’envoyer un e-mail à l’ensemble de la clientèle (autres que les clientes et clients VIP) qui s’intéresse aux machines à café.

![Exemple de diagramme de workflow](assets/workflow-example.png){zoomable="yes"}

Pour y parvenir, les activités suivantes ont été ajoutées :

* une activité **[!UICONTROL Branchement]** qui divise le workflow en trois chemins (un pour chaque ensemble de clients et clientes)
* des activités **[!UICONTROL Créer une audience]** destinées à cibler les trois ensembles de clients et clientes :
  * les clients et clientes disposant d’une adresse e-mail
  * les clientes et clients appartenant à l’audience préexistante « Intéressés par la ou les machines à café »
  * les clientes et clients appartenant à l’audience préexistante « VIP ou récompense »
* une activité **[!UICONTROL Combiner]** qui regroupe les clients et clientes disposant d’une adresse e-mail et ceux ou celles intéressés par les machines à café
* une activité **[!UICONTROL Combiner]** qui exclut les clients et clientes VIP
* une activité **[!UICONTROL Diffusion e-mail]** qui envoie un e-mail aux clients et clientes correspondants

Une fois le workflow terminé, ajoutez l’activité **[!UICONTROL Fin]** à la fin du diagramme. Cette activité permet d’illustrer la fin d’un workflow et n’a aucun impact fonctionnel sur celui-ci.

Une fois le diagramme de workflow conçu, exécutez-le et suivez la progression de ses différentes tâches. [Découvrez comment démarrer un workflow et surveiller son exécution.](start-monitor-workflows.md)