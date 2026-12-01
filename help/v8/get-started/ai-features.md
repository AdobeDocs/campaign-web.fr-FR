---
title: Utiliser l’IA
description: Utilisez Adobe Coworker dans Campaign Web pour explorer, créer et surveiller votre instance Adobe Campaign en langage naturel
feature: Overview
role: User
level: Beginner
mini-toc-levels: 2
hide: true
exl-id: e2a28ef3-b673-40db-b554-386f112d2d01
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
subfeature_v2:
  - id: b2044d1a-3b9b-4bf9-af40-0a221e7e1e53
    internal-label: AI Assistant
  - id: fdac7813-bd56-47ae-9f6d-fa94ad1c5dee
    internal-label: Overview
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: fac753687b4d21f2b691ec3b1d30a839b2818eb9
workflow-type: tm+mt
source-wordcount: '2485'
ht-degree: 0%
---
# Utiliser l’IA {#ai-features}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment ouvrir Adobe Coworker à partir de Campaign Web, ce que vous pouvez lui demander de faire sur votre instance Adobe Campaign, avec quelles invites commencer et quels mécanismes de sécurisation vous gardez le contrôle.

>[!ENDSHADEBOX]

Adobe Coworker Adobe l’expérience de conversation pour le travail sur l’expérience client. Dans Campaign Web, vous décrivez vos besoins dans le langage courant et Coworker trouve, crée, vérifie et génère des rapports sur des objets Campaign réels, tels que des workflows, des diffusions, des rapports et votre modèle de données. Il vous demande votre approbation avant de modifier quoi que ce soit.

Coworker se connecte à votre instance Campaign par le biais du serveur MCP Campaign et fonctionne toujours avec vos propres connexions à Adobe et autorisations Campaign.

## Navigation rapide {#quick-navigation}

Utilisez ces liens groupés pour accéder directement à la rubrique dont vous avez besoin :

* **L’IA dédiée à la conversation et le collègue :** [À propos du collègue](#about-cx-coworker), [Accédez au collègue](#access-coworker), [Fonctionnement](#how-it-works), [Prise en main](#get-started)
* **Compétences :** [Ce que vous pouvez faire](#what-you-can-do), [Suggested prompts](#suggested-prompts), [Exemple : de l&#39;idée à l&#39;e-mail d&#39;offre](#example)
* **Contrôle et sécurité :** [Mécanismes de sécurisation intégrés](#guardrails), [Étendue actuelle](#scope)
* **Aide :** [FAQ](#faq)

## À propos de Coworker {#about-cx-coworker}

Coworker Adobe une expérience de conversation qui s’intègre à vos applications d’entreprise pour vous aider à travailler plus efficacement, en automatisant l’expérience client et les workflows marketing dans vos applications Adobe. Au lieu d’exécuter les étapes de configuration manuelles une par une, vous décrivez un objectif commercial en langage naturel, et un collègue planifie, exécute et valide le travail.

Pour en savoir plus, consultez la documentation de Coworker :

* [Prise en main du Chat des collègues](https://experienceleague.adobe.com/fr/docs/coworker/content/chat/ui-guide){target="_blank"} — Comment accéder au Chat des collègues et y naviguer, et où chaque expérience est disponible.
* [Cas d’utilisation de la discussion avec des collègues](https://experienceleague.adobe.com/fr/docs/coworker/content/chat/use-cases/workflows#campaign-v8){target="_blank"} - toutes les compétences de Campaign, les outils derrière et des exemples d’invites.

## Accéder à un collègue {#access-coworker}

Vous pouvez utiliser Coworker avec Adobe Campaign de deux manières :

* **Dans Campaign Web :** ouvrez Coworker directement depuis l’interface Web de Campaign, dans le panneau de droite.
* **Dans l’application Coworker :** Ouvrez Coworker en tant qu’expérience autonome, pleine page.

Pour les deux options, vous devez utiliser l’instance Campaign à laquelle vous êtes connecté.

### Ouvrir un collègue depuis Campaign Web {#access-campaign-web}

1. Dans Campaign Web, cliquez sur l’icône **[!UICONTROL Demander à un collègue]** dans la barre supérieure.

   ![](assets/coworker-ask-icon.png){width="100%"}

1. Le panneau **[!UICONTROL Demander à un collègue]** s’ouvre dans la partie droite de l’écran. Sélectionnez l&#39;une des invites suggérées ou saisissez votre propre demande dans le champ **[!UICONTROL Demander quelque chose à votre collègue]**.

   ![](assets/coworker-side-panel.png){width="100%"}

Les invites suggérées dépendent de la page sur laquelle vous vous trouvez. Voir les [invites suggérées](#suggested-prompts).

### Ouvrir l’application Coworker {#access-coworker-app}

1. Connectez-vous à Adobe CX Enterprise à l’aide de votre Adobe ID.

1. Dans la section **[!UICONTROL Accès rapide]**, cliquez sur **[!UICONTROL Collègue]**.

   ![](assets/coworker-quick-access.png){width="100%"}

1. Sélectionnez l&#39;une des invites suggérées ou saisissez votre propre demande dans le champ **[!UICONTROL Demander quelque chose à votre collègue]**.

   ![](assets/coworker-app.png){width="100%"}

### Comparer les deux options {#compare-access}

| | Directement dans Campaign Web | Dans l’application Coworker |
|---|---|---|
| **Où elle s&#39;ouvre** | Dans un panneau sur le côté droit de Campaign Web, avec l’icône **[!UICONTROL Demander à votre collègue]** | Comme une expérience de pleine page à partir de la section Accès rapide **[!UICONTROL CX Enterprise]** |
| **Point de départ** | Page Web de Campaign sur laquelle vous vous trouvez | La page d&#39;accueil de Coworker, avec les invites suggérées **[!UICONTROL Discover]** |
| **Suggested prompts** | En rapport avec la page web de Campaign sur laquelle vous vous trouvez | Invites suggérées générales |
| **Navigation** | Contrôles de panneau pour démarrer une nouvelle conversation, développer le panneau et le fermer | Rail de navigation avec **[!UICONTROL Nouvelle conversation]**, **[!UICONTROL Accueil]**, **[!UICONTROL Conversations]**, **[!UICONTROL Artefacts]** et **[!UICONTROL Personnalisations]**, et vos conversations récentes |
| **Compétences en matière de campagne** | Mêmes compétences | Mêmes compétences |

Pour plus d&#39;informations sur les options d&#39;accès et sur leur disponibilité, consultez [Prise en main du Chat avec un collègue](https://experienceleague.adobe.com/fr/docs/coworker/content/chat/ui-guide){target="_blank"}.

## Fonctionnement {#how-it-works}

Le serveur MCP Campaign connecte les assistants d’IA, tels que Coworker, directement à votre instance Adobe Campaign.

1. Vous posez une question ou décrivez une tâche dans un langage courant.
1. Un collègue envoie la requête au serveur MCP Campaign, ce qui la transforme en actions Campaign sécurisées.
1. Le serveur MCP Campaign exécute ces actions sur votre instance Campaign (workflows, diffusions, rapports, modèle de données) et renvoie le résultat à ses collègues.

Tout s’exécute sur votre propre instance. Chaque action est effectuée avec votre connexion à Adobe et vos propres autorisations Campaign. Vous ne pouvez donc voir et faire que ce que vous êtes déjà autorisé à voir et à faire dans Campaign.

## Prise en main {#get-started}

1. **Connexion :** Collègue affiche les instances Campaign auxquelles vous pouvez accéder.
1. **Explorer :** Commencez par les questions suivantes : qu&#39;est-ce qui est en cours d&#39;exécution, qu&#39;est-ce qui a échoué, comment s&#39;est-il comporté ?
1. **Créer :** des brouillons de workflows et de diffusions et approuver chaque modification.

## Ce que vous pouvez faire {#what-you-can-do}

Dans Adobe Campaign, Coworker fournit des compétences pour l’ensemble des fonctionnalités suivantes :

* **Découvrez :** recherchez des campagnes, des workflows, des diffusions et des modèles, et obtenez des détails complets sur un objet.
* **Créer des workflows :** Décrivez un workflow et obtenez un brouillon validé à réviser.
* **Exécuter et surveiller :** Contrôler les workflows et comprendre pourquoi les exécutions échouent.
* **Diffusions et contenu :** créez et mettez à jour des diffusions e-mail, SMS, iOS push et Android push.
* **Assets :** chargez, publiez et joignez des images et des fichiers.
* **Rapports de performances :** extrait les 18 rapports de diffusion intégrés de Campaign sous forme de données.
* **Modèle de données :** explorez les schémas et étendez le modèle de données avec des tables personnalisées.

Chaque fonctionnalité est décrite ci-dessous, avec des exemples d’invites utilisables.

### Découvrir {#discover}

Recherchez des termes commerciaux au lieu de créer des requêtes dans la console.

* Rechercher des campagnes, workflows et diffusions par nom, dossier, statut, propriétaire ou date.
* Parcourez les modèles de diffusion et de contenu prêts à être réutilisés pour de nouveaux envois.
* Recherchez les workflows en fonction de leur contenu, par exemple chaque workflow qui envoie des SMS.
* Obtenez des chiffres exacts, tels que le nombre de workflows en cours d’exécution.
* Obtenez des détails complets sur un objet : ses activités, flux et diffusions liées.

+++**Exemples d’invites**

* « Afficher les workflows modifiés au cours de la dernière semaine. »
* « Quels workflows envoient des e-mails et sont en pause ? »
* « Répertoriez les diffusions de la campagne Ventes de printemps. »

+++

### Créer des workflows {#build-workflows}

Décrivez le workflow dont vous avez besoin et envoyez un brouillon à réviser. Rien n&#39;est écrit dans Campaign tant que vous n&#39;avez pas approuvé le brouillon.

1. **Décrire :** Expliquez ce que le workflow doit faire, dans vos propres mots.
1. **Brouillon :** un brouillon est créé pour vous, généralement en quelques minutes.
1. **Révision :** Consultez chaque étape et ses conditions en anglais brut.
1. **Affiner :** Demander des modifications. Le brouillon se met à jour et est vérifié à nouveau.
1. **Enregistrer :** Choisissez un nom et un dossier. Vous obtenez un lien pour ouvrir le workflow.

Vous pouvez également modifier les workflows existants de la même manière (une sauvegarde est conservée), rechercher les erreurs éventuelles dans un workflow avant son exécution et rediriger ses activités de diffusion vers une autre diffusion ou un autre modèle. L’enregistrement d’un workflow ne le démarre jamais.

+++**Exemples d’invites**

* « Brouillon de workflow d’audience pour les destinataires avec une adresse e-mail. »
* « Afficher les champs de commande susceptibles d’enrichir une audience, en signalant les relations de type « un à plusieurs ». »
* « Rechercher des workflows qui ciblent les destinataires avec des adresses e-mail manquantes. »

+++

### Exécution et surveillance des workflows {#run-monitor}

Maintenez les workflows en cours d’exécution et sachez pourquoi ils s’arrêtent.

**Contrôle**

* Démarrer, mettre en pause, reprendre et arrêter un workflow.
* Redémarrez un workflow ou exécutez-le en tant que simulation (exécution d’essai).
* Réveiller un workflow en attente.
* Nettoyage des anciens journaux et des tâches terminées.

**Surveillance et dépannage**

* Obtenez un résumé de l’intégrité pour jusqu’à 10 workflows à la fois.
* Lisez le journal des erreurs pour voir pourquoi une exécution a échoué.
* Découvrez quand un workflow s’est réellement exécuté pour la dernière fois et comment il a été lancé.
* Rechercher les workflows en échec, bloqués ou oubliés

+++**Exemples d’invites**

* « Quels workflows sont en cours d’erreur ? »
* « Expliquez en langage clair les derniers échecs de workflow et suggérez-nous d’abord les éléments à vérifier. »
* « Quels workflows planifiés semblent en retard en fonction de leur planification configurée ? »
* « Quels workflows sont en attente d’approbation ou d’un événement externe ? »

+++

### Diffusions et contenu {#deliveries}

Créez et ajustez des diffusions e-mail, SMS, iOS push et Android push à partir de vos modèles.

* Créez des diffusions à partir d’un modèle de diffusion ou créez de nouveaux modèles.
* Définissez le contenu : objet, HTML, texte, expéditeur et destinataire de la réponse.
* Réutilisez les conceptions d’e-mail enregistrées comme corps d’un nouvel e-mail.
* Mettre à jour les brouillons sans perdre le reste du contenu.
* Définissez les options d’e-mail : adresses de rebond et d’erreur, codage et désabonnement en un clic.
* Ajoutez des balises Web Analytics aux diffusions par e-mail.
* Connecter une diffusion à l’activité de diffusion d’un workflow.
* Préparez une diffusion pour vérifier le ciblage et la personnalisation. Vous l’envoyez depuis Campaign.

+++**Exemples d’invites**

* « Afficher les diffusions envoyées au cours des sept derniers jours avec leur statut et leur volume d’envoi. »
* « Quels brouillons de diffusions e-mail ont des objets vides ou un contenu de message manquant ? »
* « Quels brouillons de diffusions e-mail contiennent des champs de personnalisation qui ne peuvent pas être résolus à partir de leurs données cible ? »
* « Quelles diffusions préparées contiennent encore des avertissements à vérifier ? »

+++

### Assets {#assets}

Intégrez des images et des fichiers dans vos messages.

1. **Charger :** importer un fichier à partir d&#39;un lien public, jusqu&#39;à 10 Mo.
1. **Choisissez le stockage :** utilisez le stockage public pour les images affichées dans un e-mail ou le stockage privé pour les pièces jointes.
1. **Publier :** Rendez un fichier privé public ultérieurement, si nécessaire.
1. **Joindre ou lier :** Joignez un fichier à une diffusion ou obtenez son lien public.

+++**Exemple d’invite**

* « Chargez cette image de bannière et donnez-moi son lien public. »

+++

### Rapports de performance {#reporting}

Obtenez les 18 rapports de diffusion intégrés de Campaign sous forme de données, pour une diffusion, une liste de diffusions ou une campagne entière. Les taux sont recalculés à partir des totaux réels, de sorte que les rapports combinés restent exacts.

* **Portée :** Résumé de la diffusion, statistiques par diffusion, exclusions et débit d&#39;envoi.
* **Délivrabilité :** causes des rebonds, rebonds par domaine et résultats par fournisseur d&#39;e-mail.
* **Engagement :** ouvertures et clics dans le temps, à l’heure et le jour de la semaine, principaux liens ayant fait l’objet d’un clic, appareils, systèmes et navigateurs.
* **Partage :** partages par réseau social, ouvertures mensuelles, visiteurs et partages.

+++**Exemples d’invites**

* « Résumez les performances de diffusion des e-mails au cours des sept derniers jours. »
* « Quelles diffusions d’e-mail ont eu le taux de rebond le plus élevé au cours des sept derniers jours ? »
* « Quels liens ont reçu le plus de clics dans les diffusions e-mail au cours des sept derniers jours ? »
* « Comparez les diffusions e-mail envoyées au cours des sept derniers jours à celles envoyées au cours des sept jours précédents. »

+++

### Modèle de données {#data-model}

Comprendre et étendre votre modèle de données.

**Explorer**

* Voir chaque schéma de l’instance.
* Afficher les champs, les liens, les listes de valeurs et les clés d&#39;une table.
* Lisez les lignes de n’importe quel tableau.
* Voir comment les tables se connectent, par exemple les destinataires aux commandes.

**Étendre**

* Créez un tableau personnalisé à partir d’une description simple.
* Chaque définition est vérifiée avant l’enregistrement de tout élément.
* Prévisualisez d&#39;abord la modification de la base de données, puis appliquez-la.

+++**Exemples d’invites**

* « Quels schémas personnalisés sont disponibles dans cette instance ? »
* « Quels schémas personnalisés étendent le schéma des destinataires ? »
* « Y a-t-il des références rompues entre les schémas ? »
* « Quels schémas et champs sont référencés par les workflows ? »

+++

## Invites suggérées {#suggested-prompts}

Lorsque vous ouvrez Coworker à partir d’une page de l’interface de Campaign, il suggère des invites liées à cette page. Vous pouvez les utiliser tels quels ou comme point de départ pour vos propres questions.

+++**Accueil**

* « Donnez-moi un aperçu de l’intégrité de cette instance Campaign. »
* « Quels sont les problèmes opérationnels sur lesquels je dois me pencher en ce moment ? »
* « Résumer l’activité de workflow au cours des sept derniers jours. »
* « Quels workflows et schémas ont été récemment modifiés ? »
* « Quelles diffusions ont eu le taux d’échec le plus élevé au cours des sept derniers jours ? »
* « Pourquoi les destinataires ont-ils été exclus des diffusions au cours des sept derniers jours ? »
* « Quels objets n’ont aucune activité enregistrée au cours des 90 derniers jours ? »
* « Proposez un examen de nettoyage avec des preuves à l’appui, sans rien supprimer. »

+++

+++**Workflows**

* « Quels workflows sont en cours d’erreur ? »
* « Quels workflows ont enregistré le plus d’erreurs au cours des sept derniers jours ? »
* « Quels workflows sont en pause ? »
* « Quels workflows ont été exécutés aujourd’hui et combien de fois l’ont-ils été chacun ? »
* « Quels workflows prennent plus de temps que leurs exécutions récentes ? »
* « Quels workflows écrivent dans la même liste ou la même destination de sortie ? »
* « Quels workflows ont été modifiés depuis leur dernière exécution ? »
* « Brouillon de workflow d’audience pour les destinataires avec une adresse e-mail. »

+++

+++**Schémas**

* « Quels schémas personnalisés sont disponibles dans cette instance ? »
* « Quels schémas ont été modifiés au cours des sept derniers jours ? »
* « Quels champs de destinataire sont personnalisés et à quoi servent-ils ? »
* « Quels schémas n’ont pas de description ? »
* « Combien de valeurs d’e-mail en double existent dans les données de destinataire ? »
* « Quels schémas personnalisés n’ont aucune référence de workflow détectée ? »
* « Proposez des améliorations du modèle de données et expliquez leur impact sans appliquer de modifications. »

+++

+++**Diffusions**

* « Quelles sont les diffusions dont l’envoi est prévu au cours des sept prochains jours ? »
* « Quelles diffusions ont enregistré des échecs au cours des sept derniers jours ? »
* « Quelles diffusions ont exclu la plus grande part de leur audience cible ? »
* « Quels échecs de diffusion se produisent le plus souvent, regroupés par raison de l’échec ? »
* « Quels domaines de messagerie sont à l’origine du plus grand nombre de messages en échec au cours des sept derniers jours ? »
* « Quelles diffusions ont généré le plus de désabonnements au cours des 30 derniers jours ? »
* « Suggérer des améliorations pour les prochaines diffusions en fonction des résultats des 30 derniers jours. »

+++

+++**Campagnes**

* « Affiche les campagnes planifiées pour les 30 prochains jours avec leur statut actuel. »
* « Quelles campagnes sont affectées par les workflows en échec ou en pause ? »
* « Quelles campagnes ont des diffusions en attente de validation ? »
* « Résumer les résultats de la campagne des 30 derniers jours, regroupés par canal. »
* « Quelles campagnes se chevauchent dans leurs dates configurées au cours des 30 prochains jours ? »
* « Quelles campagnes ont affiché les taux de désabonnement les plus élevés au cours des 30 derniers jours ? »
* « Rédigez un brief pour une campagne de suivi en utilisant les résultats d’engagement récents, sans enregistrer quoi que ce soit. »

+++

## Exemple : de l&#39;idée à l&#39;e-mail d&#39;offre {#example}

En une seule conversation, vous pouvez passer d’une idée à un e-mail d’offre. Par exemple, demandez à un collègue : « Ciblez les destinataires californiens avec un e-mail de nouvelle offre ».

1. **Rechercher :** Un collègue recherche les champs du destinataire, tels que le code d&#39;état.
1. **Brouillon :** Il crée le workflow de ciblage et vous affiche un aperçu à réviser.
1. **Créer :** l’e-mail est créé à partir de votre modèle et de la conception enregistrée.
1. **Vérification :** elle valide le workflow et prépare la diffusion.
1. **Rapport :** Une fois la diffusion envoyée, elle extrait les ouvertures, les clics et les bounces.

Vous validez chaque étape qui apporte une modification et vous envoyez la diffusion depuis Campaign.

## Mécanismes de sécurisation intégrés {#guardrails}

Coworker est puissant, et vous gardez le contrôle.

* **Vous approuvez chaque modification :** Tout ce qui écrit dans Campaign vous demande d&#39;abord votre approbation.
* **Aperçu d&#39;abord :** les brouillons, les simulations et les aperçus de base de données sont affichés avant que tout soit réel.
* **Vos autorisations s’appliquent :** Votre connexion à Adobe et vos droits Campaign déterminent ce qui est autorisé.
* **Objets protégés :** Les modèles et les workflows intégrés et les workflows en cours d&#39;exécution ne peuvent pas être modifiés. Seuls les brouillons de diffusions et les workflows arrêtés peuvent être modifiés.
* **Aucun envoi accidentel :** Un collègue peut préparer une diffusion, mais il ne peut ni l&#39;envoyer ni la planifier. L’envoi de messages reste dans Campaign.
* **Modifications sécurisées :** les sauvegardes sont conservées lorsque vous remplacez un objet, et les modifications sont refusées si quelqu’un d’autre a modifié l’objet entre-temps.
* **Validation avant écriture :** les liens, références, canaux et définitions de schémas sont vérifiés avant d&#39;être enregistrés.
* **Minimisation des données :** les exemples de journaux sont désactivés par défaut, car le texte du journal peut citer les données client.

## Portée actuelle {#scope}

**Pris en charge aujourd&#39;hui**

* Diffusions par e-mail, SMS, notifications push iOS et Android.
* Modèles et diffusions marketing.
* Toute instance Campaign à laquelle vous pouvez accéder.

**Pas encore pris en charge, ou par défaut**

* L&#39;envoi et la planification restent dans Campaign.
* Le publipostage direct et les canaux sociaux ne sont pas encore pris en charge.
* Les messages transactionnels (Message Center) seront bientôt disponibles.
* Examinez les brouillons générés par l’IA : des filtres complexes peuvent nécessiter un dernier ajustement dans Campaign.

## FAQ {#faq}

+++**Quelles versions de Campaign Coworker prend-il en charge ?**

Les compétences de collègue fonctionnent avec Adobe Campaign v8. Campaign Classic v7 et Campaign Standard ne sont pas pris en charge.

+++

+++**Un collègue peut-il envoyer une diffusion ?**

Non. Mes collègues peuvent créer et préparer une diffusion, qui vérifie le ciblage et la personnalisation, mais l’envoi et la planification restent dans Campaign.

+++

+++**Un collègue peut-il modifier mes données sans mon approbation ?**

Non. Tout ce qui écrit dans Campaign doit d&#39;abord être approuvé, et vos autorisations Campaign s&#39;appliquent à chaque action.

+++

+++**Où puis-je trouver la liste complète des compétences et des outils de Campaign ?**

Voir les [cas d&#39;utilisation du Chat des collègues : Campaign](https://experienceleague.adobe.com/fr/docs/coworker/content/chat/use-cases/workflows#campaign-v8){target="_blank"}.

+++
