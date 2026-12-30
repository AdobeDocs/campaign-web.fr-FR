---
audience: end-user
title: Charger une audience d’e-mail à partir d’un fichier
description: Découvrez comment charger des profils à partir d’un fichier externe pour créer l’audience de vos e-mails.
exl-id: e6e0dd01-5573-4261-aace-fd173827c383
TQID: 'https://experienceleague.adobe.com/nYbaAG2fwqgnoE-Xnw-k5frpOAuD1bkHfUMC91LpXxc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '1051'
ht-degree: 64%
---
# Charger une audience d’e-mail à partir d’un fichier {#audience-from-file}

>[!CONTEXTUALHELP]
>id="acw_audience_fromfile_select"
>title="Sélection de fichier"
>abstract="Sélectionnez le fichier local à télécharger. Les formats pris en charge sont TXT et CSV. Alignez votre format de fichier sur l’exemple de fichier ci-dessous."

>[!CONTEXTUALHELP]
>id="acw_audience_fromfile_columns"
>title="Définition des colonnes"
>abstract="Vérifiez le format des colonnes dans le fichier externe."

>[!CONTEXTUALHELP]
>id="acw_audience_fromfile_formatting"
>title="Paramètres de formatage"
>abstract="Indiquez le format du fichier externe pour vous assurer que les données seront correctement importées."

>[!CONTEXTUALHELP]
>id="acw_audience_fromfile_preview"
>title="Prévisualiser votre fichier"
>abstract="Vérifiez l’aperçu des colonnes du fichier externe. Cet écran n’affiche que 30 enregistrements au maximum."

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment répondre aux exigences de chargement de profils à partir d’un fichier, sélectionner et configurer un fichier d’entrée TXT ou CSV, prévisualiser et tester votre e-mail afin de pouvoir l’envoyer en toute confiance à des profils externes.

>[!ENDSHADEBOX]

L’interface utilisateur d’Adobe Campaign Web vous permet de cibler des profils contenus dans un fichier externe. Une fois les profils chargés, tous les champs du fichier d’entrée peuvent être utilisés pour personnaliser votre diffusion. [Découvrez comment personnaliser votre contenu](../personalization/personalize.md).

Vous pouvez choisir de charger uniquement les profils pour cette diffusion e-mail autonome spécifique, sans les ajouter à la base de données, ou de les importer et de les réconcilier dans la base de données. [En savoir plus](#upload).

>[!NOTE]
>
>Cet article décrit comment charger des profils externes à partir d’un fichier lors de la création d’une diffusion par e-mail autonome. Pour charger des données à partir d’un fichier dans un workflow, reportez-vous à [cette page](../workflows/activities/load-file.md).

## À lire absolument {#must-read}

* Cette fonctionnalité n’est disponible que pour les **diffusions par e-mail**.
* Les formats de fichier pris en charge sont les suivants : texte (TXT) et valeurs séparées par des virgules (CSV).
* Vous ne pouvez pas utiliser les [populations témoins](control-group.md) lors du chargement de la population cible à partir d’un fichier externe.

## Sélectionner et configurer le fichier d’entrée {#upload}

Pour cibler des profils à partir d’un fichier dans vos e-mails, procédez comme suit :

1. Ouvrez une diffusion par e-mail existante ou [créez une diffusion par e-mail](../email/create-email.md).
1. Dans la section **Audience**, cliquez sur **Sélectionner l’audience** puis choisissez **Sélectionner à partir d’un fichier**.

   ![Capture d’écran montrant l’option Sélectionner à partir d’un fichier dans la section Audience](assets/select-from-file.png){zoomable="yes"}

1. Sélectionnez le fichier local à charger. Le format doit correspondre à celui de l’[exemple de fichier](#sample-file).
1. Prévisualisez et vérifiez le mappage des données dans la section centrale de l’écran.

   ![Capture d’écran montrant la prévisualisation du mapping de données dans la section centrale](assets/select-from-file-map.png)

1. Sélectionnez la colonne contenant l’adresse e-mail dans la liste déroulante **Champ d’adresse**. Vous pouvez également sélectionner la colonne de liste bloquée si vous disposez de ces informations dans le fichier d’entrée.
1. Dans la section **[!UICONTROL Colonnes]**, développez une colonne pour ajuster ses paramètres et définir le format des données à l’aide des options disponibles. Pour chaque colonne que vous souhaitez utiliser pour la réconciliation, utilisez **[!UICONTROL le champ de destination Select]** pour la mapper à un attribut de schéma de destinataire.

1. Utilisez le commutateur **[!UICONTROL Ne pas importer les destinataires dans la base de données]** pour contrôler si les profils du fichier sont importés et réconciliés dans la base de données. Si vous choisissez de les importer, une section **[!UICONTROL Mappage et réconciliation des champs]** s&#39;affiche. Configurez les paramètres suivants :

   ![Capture d’écran montrant la prévisualisation du mapping de données dans la section centrale](assets/select-from-file-map2.png)

   +++**[!UICONTROL Opération]**

   Choisissez l&#39;action à effectuer sur la base de données :

   * **[!UICONTROL Mettre à jour ou insérer]** : met à jour l&#39;enregistrement s&#39;il existe dans la base de données et le crée dans le cas contraire.
   * **[!UICONTROL Insérer]** : insère les enregistrements dans la base de données.
   * **[!UICONTROL Mise à jour]** : met à jour uniquement les enregistrements existants.
   * **[!UICONTROL Réconciliation seule]** : recherche l’enregistrement dans la base de données mais n’effectue aucune mise à jour.
   * **[!UICONTROL Supprimer]** : supprime des enregistrements de la base de données.

   +++

   +++**[!UICONTROL Gestion des doublons]**

   Choisissez comment gérer un enregistrement qui existe à la fois dans le fichier et dans la base de données :

   * **[!UICONTROL Mettre à jour]** (par défaut) : met à jour l&#39;enregistrement.
   * **[!UICONTROL Rejeter l&#39;entité]** : l&#39;exclut et consigne une erreur.
   * **[!UICONTROL Ignorer]** : l&#39;exclut sans conserver de trace.

   +++

   +++**[!UICONTROL Gestion des doublons]**

   Choisissez comment gérer un enregistrement qui apparaît plusieurs fois dans le fichier lui-même :

   * **[!UICONTROL Mise à jour]** (par défaut) : ne déduplique pas ; le dernier enregistrement correspondant a la priorité.
   * **[!UICONTROL Rejeter l&#39;entité]** : exclut les enregistrements supplémentaires et consigne une erreur.
   * **[!UICONTROL Ignorer]** : exclut les enregistrements supplémentaires sans conserver de trace.

   +++

   +++**[!UICONTROL Type de rejet]**

   Choisissez comment gérer une erreur au niveau du champ lors de la réconciliation :

   * **[!UICONTROL Ignorer et enregistrer un avertissement]** : importe tous les autres champs et enregistre l&#39;erreur.
   * **[!UICONTROL Rejeter l&#39;élément parent]** : rejette l&#39;enregistrement entier.
   * **[!UICONTROL Rejeter tous les éléments]** : arrête l&#39;import et rejette tout.

   +++

   +++**[!UICONTROL Champs de clé de réconciliation]**

   Dans la section **[!UICONTROL Colonnes]**, vous avez mappé certaines colonnes à un champ de destination. Sélectionnez ici lequel de ces champs mappés doit être utilisé pour identifier un enregistrement.

   +++

1. Dans la section **[!UICONTROL Formatage]**, spécifiez le codage, le délimiteur de chaîne et le séparateur de colonne utilisés par le fichier.
1. Cliquez sur **Confirmer** une fois que les paramètres sont corrects.

Lors de la création du contenu du message, ajoutez de la personnalisation en utilisant les champs du fichier d’entrée. [Découvrir comment personnaliser le contenu](../personalization/personalize.md)

![Capture d’écran montrant les options de personnalisation à l’aide des champs du fichier d’entrée](assets/select-external-perso.png){zoomable="yes"}

## Exemple de fichier {#sample-file}

>[!CONTEXTUALHELP]
>id="acw_audience_fromfile_samplefile"
>title="Charger une audience à partir d’un fichier"
>abstract="Les formats de fichiers pris en charge sont TXT et CSV. Utilisez la première ligne comme en-tête de colonne. Alignez votre format de fichier sur l’exemple fourni dans le lien ci-dessous."

Lors du chargement d’un fichier externe pour cibler des profils dans vos diffusions, assurez-vous que le fichier d’entrée respecte les recommandations ci-dessous :

* Les formats pris en charge sont TXT et CSV.
* La première ligne du fichier correspond à votre en-tête de colonne.
* Choisissez le même format de fichier que celui de l’exemple de fichier ci-dessous :

  ```
  lastname,firstname,city,birthdate,email,denylist
  Smith,Hayden,Paris,23/05/1985,hayden.smith@example.com,0
  Mars,Daniel,London,17/11/1999,danny.mars@example.com,0
  Smith,Clara,Roma,08/02/1979,clara.smith@example.com,0
  Durance,Allison,San Francisco,15/12/2000,allison.durance@example.com,1
  ```

## Prévisualiser et tester votre e-mail {#test}

Campaign Web vous permet de prévisualiser et d’envoyer des BAT lors de l’utilisation d’une audience chargée à partir d’un fichier. Pour ce faire, procédez comme suit :

1. Cliquez sur le **[!UICONTROL bouton Simuler le contenu]** dans l’écran de modification du contenu de votre diffusion, puis cliquez sur le bouton **[!UICONTROL Ajouter un ou plusieurs profils de test]**.

1. Les profils contenus dans le fichier chargé s’affichent. Sélectionnez les profils à utiliser pour prévisualiser votre contenu, puis cliquez sur **[!UICONTROL Sélectionner]**.

1. Un aperçu du contenu de la diffusion s’affiche dans le volet de droite de l’écran. Les éléments personnalisés sont remplacés par les données du profil sélectionné dans le volet de gauche. [En savoir plus sur la prévisualisation du contenu de la diffusion](../preview-test/preview-content.md)

   ![Capture d’écran montrant la prévisualisation du contenu de la diffusion avec des éléments personnalisés](assets/file-upload-preview.png){zoomable="yes"}

1. Pour envoyer un BAT, cliquez sur le bouton **[!UICONTROL Envoyer un BAT]**.

1. Cliquez sur le bouton **[!UICONTROL Charger des profils de BAT]** et sélectionnez le fichier .txt ou .csv contenant les personnes destinataires de vos BAT.

   >[!CAUTION]
   >
   >Assurez-vous que le format de fichier correspond à celui utilisé pour charger votre audience. Toutes les erreurs de format affichent une alerte.

1. Une fois l’ajout des profils de BAT effectué et lorsque vous êtes en mesure d’envoyer les BAT, cliquez sur le bouton **[!UICONTROL Envoyer un BAT]**, puis confirmez l’envoi.

   ![Capture d’écran montrant le processus d’envoi du BAT](assets/file-upload-test.png){zoomable="yes"}

1. Surveillez à tout moment l’envoi du BAT à l’aide du bouton **[!UICONTROL Afficher les BAT]**. [En savoir plus sur la surveillance des BAT](../preview-test/test-deliveries.md#access-test-deliveries)