---
title: Notes de mise à jour précédentes de l’interface d’utilisation web de Campaign v8
description: Versions de l’interface d’utilisation web de Campaign 2026
exl-id: 40735c57-94ae-4646-8c3d-68197569fbd4
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '2286'
ht-degree: 98%
---
# Notes de mise à jour 2026 {#2026-release}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment utiliser les mises à jour de l’interface utilisateur web Adobe Campaign 2026, en commençant par l’activité de workflow Approbation, les contrôles de suivi d’ouverture et la vue de liste de programme dédiée, pour bénéficier de chaque version.

>[!ENDSHADEBOX]

Cette page répertorie toutes les modifications et améliorations disponibles dans les **versions 2026**. Les dernières notes de mise à jour sont disponibles dans [cette page](release-notes.md).

## Version d’août 2026 {#26-8-release}

_18 août 2026_

### Nouvelles fonctionnalités {#26-8-features}

<table>
<thead>
<tr>
<th><strong>Activité du workflow de validation</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>L’activité du workflow d’<strong>approbation</strong>, auparavant uniquement disponible dans la console cliente, est désormais disponible dans l’interface d’utilisation de Campaign Web. Attribuez la tâche à un groupe, à un un opérateur individuel ou à une opératrice individuelle, personnalisez le titre et le message de la notification, puis définissez les réponses possibles (par exemple, Oui/Non) comme branches de sortie.</p>
<p>Pour plus d'informations, consultez la <a href="../workflows/activities/approval.md">documentation détaillée</a>.</p>
</td>
</tr>
</tbody>
</table>

### Améliorations {#26-8-improvements}

* **Suivi des ouvertures** : vous pouvez désormais activer ou désactiver le suivi des ouvertures directement depuis l’interface d’utilisation de Campaign Web. Vous pourrez ainsi mieux respecter les réglementations en matière de protection des données. [En savoir plus](../advanced-settings/delivery-settings.md#tracking-tab)
* **Vue Liste des programmes** : les programmes sont désormais répertoriés dans une vue dédiée, comme les campagnes, les diffusions et les workflows. Vous pouvez parcourir les programmes existants et en créer de nouveaux directement à partir de cette vue. [En savoir plus](../administration/plans-programs.md#create-program)
* **Configuration de schéma personnalisé** : dans la section **Données d’action**, vous pouvez désormais interdire l’action **Dupliquer** sur les enregistrements d’un schéma personnalisé. [En savoir plus](../administration/schemas-action-data.md#action-data)
* **Filtres personnalisés** : dans l’éditeur de schémas, vous pouvez désormais limiter les valeurs disponibles dans le sélecteur pour un filtre personnalisé de type lien, à l’aide de la nouvelle boîte de dialogue **Paramètres du lien**. [En savoir plus](../administration/schemas-custom-filters.md#settings)
* **Validation du schéma** : vous pouvez désormais valider la structure d’un schéma directement à partir de l’éditeur de schémas, à l’aide du nouveau bouton **Vérifier**. [En savoir plus](../administration/schemas-create-publish.md#create-new)
* **Sécurité des dossiers** : les actions disponibles sur un dossier sont désormais régies de manière cohérente par les droits de l’opérateur ou de l’opératrice, conformément au comportement de la console cliente. [En savoir plus](../get-started/work-with-folders.md#about-folders).
  <!--* **Workflow and delivery templates (only msf???)**: When creating a new workflow or delivery, you must now explicitly select a template. A default template is no longer applied automatically.-->

## Version de juillet 2026 {#26-7-release}

_28 juillet 2026_

### Nouvelles fonctionnalités {#26-7-features}

<table>
<thead>
<tr>
<th><strong>Gestion des offres</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Vous pouvez désormais gérer les offres de bout en bout directement depuis l’interface d’utilisation de Campaign Web. Configurez les environnements d’offres et les emplacements, créez votre catalogue d’offres et vos catégories, créez des offres avec des règles d’éligibilité et des poids de priorité, puis approuvez et déployez-les pour les utiliser dans vos diffusions. Les configurations avancées restent disponibles dans la console cliente.</p>
<p>Pour plus d'informations, consultez la <a href="../offers/gs-offer-management.md">documentation détaillée</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Paramétrage des marques</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Les administrateurs et administratrices techniques peuvent désormais créer et configurer des marques directement à partir de l’interface d’utilisation de Campaign Web, sans utiliser la console cliente. Tous les paramètres de marque, notamment l’identité, le sous-domaine et les protocoles, les paramètres d’en-tête des e-mails et les paramètres de tracking des URL, sont désormais disponibles dans l’interface d’utilisation web.</p>
<p>Pour plus d'informations, consultez la <a href="../administration/branding/branding-configure.md">documentation détaillée</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Ressources publiques dans le Concepteur d’e-mail</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Lors de l’ajout d’images à vos e-mails, vous pouvez désormais sélectionner des <strong>ressources publiques</strong>. Cela vous permet de choisir une image déjà disponible sur votre instance Adobe Campaign, telle qu’un fichier précédemment importé dans le Concepteur d’e-mail ou une ressource publique chargée à partir de la console cliente.</p>
<p>Pour plus d'informations, consultez la <a href="../email/content-components.md#image">documentation détaillée</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Activité de workflow Chargement de données (SGBD)</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>L’activité <strong>Chargement de données (SGBD)</strong> est désormais disponible dans l’interface d’utilisation de Campaign Web. Utilisez cette activité pour charger des données directement à partir d’une base de données relationnelle externe dans votre workflow. Les données extraites sont disponibles tout au long du workflow et peuvent être utilisées pour le ciblage, l’enrichissement ou un traitement ultérieur des données.</p>
<p>Pour plus d'informations, consultez la <a href="../workflows/activities/data-loading-rdbms.md">documentation détaillée</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Pages JavaScript dynamiques</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Les pages JavaScript dynamiques (JSSP) vous permettent de créer des pages côté serveur qui génèrent du contenu dynamique lorsqu’elles sont accessibles via une URL, comme des API personnalisées, des exports ou une logique d’application web. Vous pouvez désormais créer, modifier, dupliquer et supprimer ces pages directement depuis l’interface d’utilisation de Campaign Web.</p>
<p>Pour plus d'informations, consultez la <a href="../administration/dynamic-javascript-pages.md">documentation détaillée</a>.</p>
</td>
</tr>
</tbody>
</table>

### Améliorations {#26-7-improvements}

* Les améliorations suivantes ont été apportées à la **configuration de schéma personnalisé** :
  * La nouvelle section **Données d’action** vous permet de restreindre les actions disponibles sur les enregistrements d’un schéma personnalisé, quelles que soient les règles de sécurité configurées sur des dossiers individuels. [En savoir plus](../administration/schemas-action-data.md)
  * Des **filtres personnalisés** ont été ajoutés dans la section **Configuration de la liste d’inventaire**. Ils vous permettent de choisir les attributs qui s’affichent en tant que champs d’accès rapide dans le volet Filtres de la vue Liste. [En savoir plus](../administration/schemas-custom-filters.md)

* Les améliorations suivantes ont été apportées aux **workflows** :
  * La suppression d’une activité de workflow est désormais plus flexible : lorsque l’activité comporte d’autres activités, vous pouvez choisir de toutes les supprimer, de ne supprimer que l’activité sélectionnée ou de la supprimer tout en conservant ses activités suivantes dans une nouvelle branche. [En savoir plus](../workflows/orchestrate-activities.md#delete-activity)
  * Vous pouvez désormais déconnecter une transition entre deux activités de workflow sans supprimer l’une ou l’autre. Vous pouvez ainsi réorganiser le diagramme du workflow, par exemple pour mettre temporairement de côté un groupe d’activités que vous souhaitez conserver, sans avoir à supprimer et à recréer les activités. [En savoir plus](../workflows/orchestrate-activities.md#disconnect-transition)
  * Des barres de défilement horizontales et verticales s’affichent désormais autour de la zone de travail du workflow. Vous pouvez ainsi parcourir les workflows volumineux en faisant glisser directement la souris vers la zone que vous souhaitez afficher. [En savoir plus](../workflows/orchestrate-activities.md)
  * Lors de l’enregistrement ou du démarrage/redémarrage d’un workflow, un avertissement s’affiche désormais si une autre personne a modifié le workflow dans l’interface d’utilisation web ou la console cliente depuis que vous l’avez ouvert. Vous pouvez choisir d’ignorer les autres modifications et d’appliquer les vôtres, de recharger le workflow pour obtenir la dernière version ou d’annuler.

* **Adresse e-mail d’expédition** : vous pouvez désormais restreindre le champ **E-mail d’expédition** de vos diffusions à une liste prédéfinie d’adresses, à l’aide de l’option **NmsDelivery_senderAddressMask**. [En savoir plus](../administration/options.md#restrict-sender-address)
* Amélioration des **messages d’erreur de connexion** : lorsqu’une tentative de connexion échoue, l’interface d’utilisation web affiche désormais un message d’erreur plus spécifique dans plusieurs cas (par exemple, si aucune zone de sécurité n’est affectée à l’utilisateur ou l’utilisatrice ou si son adresse IP est restreinte).

## Version de juin 2026 {#26-6-release}

_16 juin 2026_

### Améliorations {#26-6-improvements}

<!--
* Technical administrators can now create and configure brands directly from the Campaign Web User Interface, without using the Client Console. All brand settings, including identity, subdmain and protocols, email header parameters and URL tracking parameters, are now available in the Web UI. <!-- [Learn more](../administration/branding/branding-configure.md)
-->

* Vous pouvez désormais exporter des données depuis n’importe quel écran de liste, y compris les journaux de suivi. Trouvez votre liste et cliquez simplement sur le bouton d’export. L’export inclut les lignes actuellement chargées et prend en compte les colonnes affichées à l’écran, ainsi que les recherches ou filtres actifs. [En savoir plus](../get-started/list-filters.md)

* Les activités de workflow **Déduplication** et **Fin** prennent désormais en charge plusieurs transitions entrantes. Lorsque plusieurs transitions entrantes sont disponibles, utilisez la section **Ensembles à joindre** dans
les propriétés de l’activité pour sélectionner les transitions à connecter. En savoir plus dans ces pages : [Déduplication](../workflows/activities/deduplication.md), [Fin](../workflows/activities/end.md)

* Les paramètres avancés sont désormais exposés dans la section **Données d’enrichissement** des activités de workflow **Créer une audience** (type de requête) et **Enrichissement**. Ces paramètres vous permettent d’affiner la manière dont les données d’enrichissement sont créées, notamment le regroupement, la déduplication, la gestion des clés primaires et les données d’événement entrant. [En savoir plus](../workflows/activities/enrichment.md)

<!--
* Delivery templates now allow you to define a time zone in the Schedule settings.
-->

## Version d’avril 2026 {#26-4-release}

_29 avril 2026_

### Amélioration {#26-4-improvement}

La section **Données d’enrichissement** est désormais disponible dans l’activité de workflow **Créer une audience** (type requête). Vous pouvez afficher, ajouter, modifier et supprimer des **données supplémentaires** directement depuis l’interface d’utilisation de Campaign Web. Comme dans l’activité **Enrichissement**, vous pouvez ajouter des attributs d’enrichissement uniques, des liens de collection et des expressions.

[En savoir plus](../workflows/activities/build-audience.md)

## Version de mars 2026 {#26-3-release}

_24 mars 2026_

### Nouvelles fonctionnalités {#26-3-features}

<table>
<thead>
<tr>
<th><strong>Création de schémas (GA)</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>La fonctionnalité de création de schémas est désormais disponible pour toutes les clientes et tous les clients (GA). Cette fonctionnalité permet de créer et de gérer des schémas directement à partir de l’interface d’utilisation de Campaign Web. Vous pouvez créer des tables, étendre des schémas existants et créer des formulaires personnalisés. Vous pouvez définir des structures de données personnalisées pour répondre aux besoins spécifiques de votre entreprise, sans avoir à accéder à la console cliente.</p>
<p>Pour plus d'informations, consultez la <a href="../administration/schemas.md">documentation détaillée</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Thèmes dans le Concepteur d’e-mail (LA)</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Les thèmes offrent une expérience de création d’e-mails améliorée en vous permettant de définir des styles de thèmes réutilisables qui correspondent aux directives de votre marque. Vous pouvez désormais utiliser des variables de thème dans des fragments, ce qui garantit une mise en forme cohérente dans vos modèles d’e-mail. Cette fonctionnalité permet de créer des e-mails plus rapidement avec des modules prédéfinis qui résument des éléments de contenu tels que des titres, des descriptions, des images et des liens, tout en préservant la cohérence de la marque.</p>
<p>Remarque : cette fonctionnalité n’est disponible que pour un ensemble d’organisations donné (disponibilité limitée) et sera déployée en disponibilité générale dans une prochaine version.</p>
<p>Pour plus d'informations, consultez la <a href="../email/apply-email-themes.md">documentation détaillée</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Intégration de modèles Firefly personnalisés et de modèles de génération d’images tiers</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Activez l’intégration transparente des modèles Firefly standard et personnalisés, ainsi que des modèles d’image tiers approuvés, afin d’offrir une plus grande flexibilité, un meilleur contrôle et un meilleur alignement de la marque lors de la génération d’images.</p>
<p>Choisissez le modèle adapté à vos besoins :</p>
<ul><li> <strong>Modèle Adobe</strong> (optimisé par Firefly Image Model 4) pour la génération immédiate d’images sans configuration supplémentaire</li><li> <strong>Modèle de partenaire</strong> (optimisé par Gemini 2.5 Flash) pour des fonctionnalités spécialisées</li><li><strong>Modèles personnalisés</strong> (modèles spécifiques à la marque entraînés sur vos propres ressources) pour une génération conforme à la marque qui s’aligne précisément sur l’identité, le style et les directives visuelles de votre marque.</li></ul>
<p>Pour plus d’informations, consultez la <a href="../content/generative-models.md">documentation détaillée</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Activité de diffusion automatisée</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>L’activité de workflow <strong>Diffusion automatisée</strong> est désormais disponible dans la palette du workflow. Vous pouvez l’utiliser pour créer ou exécuter des actions de diffusion (préparer, envoyer un BAT, préparer et démarrer, etc.) directement dans votre workflow. Sélectionnez une diffusion existante, créée en dehors du workflow, pour la réutiliser à chaque exécution ou créez une diffusion à partir d'un modèle à chaque fois que l’activité s’exécute.</p>
<p><img src="assets/do-not-localize/workflow-automated-delivery.gif"/></p>
<p>Pour plus d’informations, consultez la <a href="../workflows/activities/automated-delivery.md">documentation détaillée.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Branches de workflow multiples et activité Jointure</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>

<p>Les <strong>branches multiples</strong> sont désormais prises en charge. Au lieu d’utiliser un <strong>branchement</strong>, vous pouvez cliquer sur <strong>Ajouter une branche</strong> dans la barre d’outils. L’activité <strong>Rendez-vous</strong> a également été améliorée. Il s’agit désormais d’une activité <strong>Jointure</strong> générique qui vous permet de choisir entre les options de jointure AND et OR.</p>
<p><img src="assets/do-not-localize/workflow-branches-join.gif"/></p>
<p>Pour plus d’informations, consultez les pages de documentation <a href="../workflows/orchestrate-activities.md#toolbar">Orchestrer les activités</a> et <a href="../workflows/activities/join.md">Jointure</a>.</p>
</td>
</tr>
</tbody>
</table>

### Améliorations {#26-3-improvements}

* L’activité de workflow **Démarrer** a été ajoutée pour améliorer la compatibilité avec la console cliente. Cette activité est facultative et n’est pas insérée par défaut dans les nouveaux workflows. Toutefois, elle est ajoutée automatiquement aux workflows existants.
  [En savoir plus](../workflows/activities/about-activities.md#flow-control)
* Le champ de sélection du fuseau horaire dans les paramètres **Planifier** d’une diffusion a été déplacé sous le champ **Date de contact**. [En savoir plus](../msg/create-deliveries.md#gs-schedule)

## Version de février 2026 {#26-2-release}

_17 février 2026_

### Nouvelles fonctionnalités {#26-2-features}

<!--
table>
<thead>
<tr>
<th><strong>Delivery scheduling compute process</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>You can now use a delivery scheduling compute process similar to the one available in Adobe Campaign Standard. This feature allows you to calculate sending dates based on recipient timezones, enabling you to send communications at the optimal time for each recipient. This is particularly useful for organizations operating across multiple timezones, as it allows you to target regions with different timezones using a single delivery configuration.</p>
<p>For more information, refer to the detailed documentation.</p>
</td>
</tr>
</tbody>
</table
-->

<!--
table>
<thead>
<tr>
<th><strong>Themes in the Email Designer (Beta)</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Themes provide an improved authoring experience for emails by allowing you to define reusable theme styles that fit your brand guidelines. You can now use theme variables in fragments, ensuring consistent styling across your email templates. This feature enables you to build emails faster with predefined modules that abstract content elements such as titles, descriptions, images, and links, while maintaining brand consistency.</p>
<p>For more information, refer to the detailed documentation.</p>
</td>
</tr>
</tbody>
</table
-->

<table>
<thead>
<tr>
<th><strong>Vue Chronologie dans l’inventaire des campagnes</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>L’inventaire des campagnes comprend désormais une vue Chronologie qui permet de visualiser et de gérer les campagnes au fil du temps : basculer entre la liste et la chronologie, naviguer par semaine, mois ou jour, utiliser le bouton Aujourd’hui pour accéder à la date du jour et ouvrir les détails de la campagne (statut, workflows, diffusions) dans un panneau de droite, avec les mêmes filtres et recherches que la vue Liste.</p>
<p>Pour plus d'informations, consultez la <a href="../campaigns/manage-campaigns.md#timeline">documentation détaillée</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Création de schémas (LA)</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Vous pouvez désormais créer et gérer des schémas directement à partir de l’interface d’utilisation web de Campaign. Cette fonctionnalité permet de créer des tables, d’étendre les schémas existants et de créer des formulaires personnalisés. Vous pouvez définir des structures de données personnalisées pour répondre aux besoins spécifiques de votre entreprise, sans avoir à accéder à la console cliente.</p>
<p>Remarque : cette fonctionnalité n’est disponible que pour un ensemble d’organisations donné (disponibilité limitée) et sera déployée en disponibilité générale dans une prochaine version.</p>
<p>Pour plus d'informations, consultez la <a href="../administration/schemas.md">documentation détaillée</a>.</p>
</td>
</tr>
</tbody>
</table>

<!--

### Improvement {#26-2-improvements}

* Brand guidelines now include a Colors section that defines standards for your brand's color system, ensuring consistent use of primary, secondary, accent, and neutral colors across all experiences. 
[Learn more](../content/brands-personalize.md)
-->

## Version de janvier 2026 {#26-1-release}

_27 janvier 2026_

### Nouvelles fonctionnalités {#26-1-features}

<table>
<thead>
<tr>
<th><strong>Fonctionnalités de diffusion multilingue (GA)</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>La fonctionnalité de diffusion multilingue est désormais disponible pour toutes les clientes et tous les clients (GA). Cette fonctionnalité permet d’envoyer plusieurs messages dans différentes langues dans l’interface d’utilisation d’Adobe Campaign Web. Vous pouvez choisir la langue par défaut de votre diffusion ainsi que les différentes langues dans lesquelles la diffusion peut être envoyée. Vous pouvez également prévisualiser ces diffusions dans les langues de votre choix. 
<p>Pour plus d'informations, consultez la <a href="../msg/multilingual.md">documentation détaillée</a>.</p>
<p>Les améliorations suivantes ont été apportées aux notifications push multilingues :</p>
<ul>
<li>Vous pouvez désormais remplir rapidement toutes les variantes de langue en chargeant un fichier CSV comportant votre contenu multilingue. <a href="../msg/multilingual.md#csv-upload">En savoir plus</a>
</li>
<li>Les notifications push riches sont désormais prises en charge.</li>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Enrichissement du profil dans les messages transactionnels (GA)</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>La fonctionnalité Enrichissement du profil dans les messages transactionnels est désormais disponible pour toutes les clientes et tous les clients (GA). En plus des e-mails, les SMS et les notifications push sont désormais pris en charge. Cette fonctionnalité permet de personnaliser les messages transactionnels en liant des champs de la base de données Adobe Campaign au contenu des messages. Vous pouvez sélectionner des mappings de ciblage, des colonnes d’enrichissement et une clé de réconciliation pour garantir une personnalisation précise en temps réel tout en maintenant vos seuils de performances.</p>
<p>Pour plus d'informations, consultez la <a href="../transactional-messaging/profile-enrichment.md">documentation détaillée</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Live Copies et copies de langue d’Adobe Experience Manager</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>L’intégration de contenu Adobe Experience Manager permet d’accéder à toutes les copies de langue et Live Copies créées dans Adobe Experience Manager directement dans Campaign lors de la création de diffusions. Vous pouvez actualiser le contenu en temps réel pour récupérer les dernières versions d’Adobe Experience Manager. Cette intégration élimine la synchronisation manuelle de contenu entre Adobe Experience Manager et Campaign, ce qui rationalise votre workflow de campagne multilingue.</p>
<p>Pour plus d'informations, consultez la <a href="../integrations/aem-multilingual.md">documentation détaillée</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Expériences de contenu - Tests AB</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Les expériences de contenu dans Adobe Campaign Web vous permettent de définir plusieurs variantes de diffusion de test A/B afin de mesurer celle qui fonctionne le mieux pour votre audience cible. Vous pouvez faire varier le contenu, l’objet ou l’expéditeur ou expéditrice de la diffusion afin de tester différentes versions et de déterminer la variante produisant les meilleurs résultats. Vous pouvez effectuer des tests AB sur divers éléments d’e-mail tels que l’objet, le nom de l’expéditeur ou de l’expéditrice et le contenu du corps de l’e-mail.</p>
<p>Pour plus d’informations, consultez la <a href="../email/ab-testing.md">documentation détaillée</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Activité de diffusion continue</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>L’activité Diffusion continue permet d’ajouter de nouveaux destinataires à une diffusion existante. Ce type de diffusion évite d’avoir à créer une diffusion à chaque fois, ce qui le rend plus efficace pour les alertes ou notifications à faible volume envoyées selon les besoins. Une diffusion continue crée une instance de diffusion unique. Tous les logs de diffusion (broadLog) et les logs de tracking référencent cette diffusion, ce qui simplifie la surveillance et le reporting.</p>
<p>Pour plus d’informations, consultez la <a href="../workflows/activities/continuous-delivery.md">documentation détaillée</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Gestion de la validation de campagne</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Le processus de validation permet de coordonner plusieurs parties prenantes et d’assurer un contrôle qualité avant l’envoi des diffusions. Utilisez les validations lorsque votre organisation nécessite la validation de différentes équipes, comme les responsables marketing qui examinent le contenu ou les analystes de données qui valident les audiences cibles.</p>
<p>Pour plus d'informations, consultez la <a href="../campaigns/campaign-approvals.md">documentation détaillée</a>.</p>
</td>
</tr>
</tbody>
</table>

### Améliorations {#26-1-improvements}

* Les rapports dynamiques prennent désormais en charge les notifications push et les SMS. [En savoir plus](../reporting/dynamic-reporting/get-started-reporting.md)
* Filtres prédéfinis - Une nouvelle option de « filtre partagé » permet de mettre un filtre prédéfini à disposition d’autres utilisateurs et utilisatrices de votre organisation. [En savoir plus](../get-started/predefined-filters.md#share-filter)
* Les champs de personnalisation créés dans Adobe Experience Manager, tels que le nom, l’e-mail, la date et l’adresse, sont désormais inclus et disponibles lors de l’utilisation de modèles de contenu.
* L’évaluation de la qualité du contenu recherche désormais les problèmes de lisibilité, de cohésion et d’efficacité, indépendamment des directives de la marque, en identifiant les messages imprécis, les incohérences de ton ou les problèmes structurels. [En savoir plus](../content/brands-score.md)
