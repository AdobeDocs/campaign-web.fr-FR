---
audience: end-user
title: Envoyer un message LINE
description: Découvrez comment créer et envoyer une diffusion LINE dans l'interface utilisateur web d'Adobe Campaign
feature: Line App
topic: Content Management
role: User
level: Beginner
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: d9d413df-4e9e-4906-bbbc-28c06c2ccf59
    internal-label: LINE App
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '629'
ht-degree: 12%
---

# Envoyer un message LINE {#send-line}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment créer une diffusion LINE, sélectionner une audience, définir du texte, une image ou du contenu vidéo, et planifier et envoyer la diffusion, afin de pouvoir atteindre vos abonnés LINE avec le message approprié.

>[!ENDSHADEBOX]

Vous pouvez créer et envoyer des messages LINE à vos abonnés, à l&#39;aide de contenu texte, image ou vidéo. Les diffusions LINE peuvent être créées en tant que diffusions autonomes ou ajoutées à un workflow.

Cette page décrit comment créer une diffusion LINE autonome, mais les mêmes étapes s&#39;appliquent lors de la configuration d&#39;une activité de canal LINE dans un workflow.

>[!IMPORTANT]
>
>La prévisualisation des messages n’est actuellement pas prise en charge pour les diffusions LINE. Examinez soigneusement votre contenu dans l’éditeur avant l’envoi, car vous ne pouvez pas prévisualiser le message rendu au préalable.

## Créer une diffusion LINE {#create-line-delivery}

1. Parcourez le menu **[!UICONTROL Diffusions]** et cliquez sur **[!UICONTROL Créer une diffusion]**.

1. Choisissez **[!UICONTROL LINE]** et sélectionnez un modèle de diffusion, tel que le modèle de diffusion **[!UICONTROL LINE V2]** par défaut. [En savoir plus sur les modèles](../msg/delivery-template.md).

   ![Modèle de création de message Line](assets/line-message2.png)

1. Cliquez sur **[!UICONTROL Créer une diffusion]** pour confirmer et afficher l’écran de configuration de la diffusion.

1. Saisissez un **[!UICONTROL Libellé]** pour la diffusion et définissez des options supplémentaires ou personnalisées, si nécessaire. [En savoir plus](../push/create-push.md#configure-push-settings).

   ![Propriétés des messages LINE](assets/line-message3.png)

## Sélection de l’audience {#audience}

1. Cliquez sur **[!UICONTROL Sélectionner une audience]** pour cibler une audience existante ou en créer une. Le ciblage des diffusions LINE est basé sur **[!UICONTROL les abonnements des visiteurs]**. [En savoir plus sur les audiences](../audience/about-recipients.md).

1. Activez l’option **[!UICONTROL Activer la population témoin]** pour définir une population témoin et mesurer l’impact de votre diffusion. Les messages ne sont pas envoyés à cette population témoin. Vous pouvez ainsi comparer le comportement de la population qui a reçu le message avec celui des contacts qui ne l’ont pas reçu. [En savoir plus](../audience/control-group.md)

## Définir le contenu {#content}

Cliquez sur **[!UICONTROL Modifier le contenu]**.

![Bouton de modification du contenu du message Line](assets/line-message4.png)

L&#39;éditeur de contenu LINE s&#39;affiche.

![Écran de modification du contenu du message line](assets/line-message5.png)

Une diffusion LINE peut contenir jusqu&#39;à cinq messages. Cliquez sur **[!UICONTROL Ajouter un message]** pour ajouter un autre message à la diffusion ou sur **[!UICONTROL Supprimer le message]** pour en supprimer un.

Vous pouvez utiliser, le cas échéant, l’éditeur de personnalisation pour insérer du contenu dynamique. [En savoir plus](../personalization/personalize.md).

Chaque message utilise l’un des types suivants.

>[!NOTE]
>
>Seules les URL d’image et de vidéo sont prises en charge. Le chargement d’un fichier local n’est pas disponible, ce qui correspond au comportement de la console cliente.

### Message texte {#text-message}

Un message texte est un message simple envoyé sous forme de texte. Il vous suffit de saisir le message dans le champ associé et d’utiliser les champs de personnalisation, si nécessaire.

![Texte de modification du contenu du message linéaire](assets/line-message6.png)

### Message image {#image-message}

Un message image vous permet d’envoyer une image, éventuellement divisée en zones cliquables, chacune d’elles étant liée à une URL différente.

![Modifier l&#39;image du contenu du message line](assets/line-message7.png)

* **[!UICONTROL Image personnalisée]** : définissez l’image dynamiquement par destinataire.
* **[!UICONTROL URL de l’image]** : indiquez l’URL de votre image. La taille recommandée est de 1 040 x 1 040 px. Activez **[!UICONTROL Définir des images par taille d’écran d’appareil]** afin de fournir différentes résolutions d’image optimisées pour différentes tailles d’écran.
* **[!UICONTROL Texte secondaire]** : texte secondaire obligatoire, affiché si l’image ne peut pas être chargée.
* **[!UICONTROL Liens]** : choisissez une disposition pour diviser votre image en une ou plusieurs zones cliquables, puis attribuez une URL à chaque zone.

### Message vidéo {#video-message}

Un message vidéo permet d’envoyer une vidéo à vos destinataires.

![Vidéo de modification du contenu du message en ligne](assets/line-message8.png)

* **[!UICONTROL URL de la vidéo]** : URL de votre vidéo. Seul le format MP4 est pris en charge.
* **[!UICONTROL URL de l&#39;image d&#39;aperçu]** : URL d&#39;une image affichée avant la lecture de la vidéo.

## Planifier et envoyer {#schedule-send}

1. Après avoir défini le contenu, cliquez sur **Enregistrer**, puis sur l’icône Précédent pour revenir à l’écran de configuration de la diffusion.

1. Activer **[!UICONTROL Activer la planification]** pour envoyer à une date et une heure spécifiques. [En savoir plus](../msg/create-deliveries.md#gs-schedule).

   ![Planning des messages LINE](assets/line-message9.png)

1. Une fois votre contenu prêt, cliquez sur **[!UICONTROL Vérifier et envoyer]**. Le tableau de bord de la diffusion s’ouvre alors.

   ![Tableau de bord des messages LINE](assets/line-message10.png)

1. Cliquez sur **[!UICONTROL Préparer]**, puis confirmez. En cas d&#39;erreur, corrigez-la et cliquez de nouveau sur **[!UICONTROL Préparer]**.

1. Cliquez Sur **[!UICONTROL Envoyer]**. Vous pouvez ensuite suivre les résultats des **[!UICONTROL rapports]** et **[!UICONTROL journaux]** points d’entrée de la diffusion.
