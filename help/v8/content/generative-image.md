---
audience: end-user
title: Contenu génératif
description: Découvrir comment générer des images à l’aide de l’IA
exl-id: 9de12187-c437-467b-974a-1e165adc5fe1
TQID: 'https://experienceleague.adobe.com/kMFMddQ-ZYGJIZ7-0BfrUMQzJ701fQlpehO15llbJAw'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '1294'
ht-degree: 93%
---
# Générer des images {#generative-image}

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment configurer la génération d’images par l’IA pour les e-mails et les landing pages dans Adobe Campaign Web, examiner les variations et l’alignement des marques et générer des images pour les notifications push afin de produire des visuels sur la marque qui résonnent avec votre audience.

>[!ENDSHADEBOX]

>[!IMPORTANT]
>
>Avant de commencer à utiliser cette fonctionnalité, lisez la section sur les [Mécanismes de sécurisation et limitations](generative-gs.md#generative-guardrails) connexes.
></br>
>
>Vous devez accepter les termes d’un [contrat d’utilisation](https://www.adobe.com/fr/legal/licenses-terms/adobe-dx-gen-ai-user-guidelines.html){target="_blank"} avant de pouvoir utiliser l’IA pour générer du contenu dans Adobe Campaign Web. Pour plus d’informations, contactez votre personne représentante Adobe.

Utilisez l’IA dans Adobe Campaign Web pour créer un contenu visuel attrayant qui améliore vos messages dans les e-mails, les pages de destination et les notifications push. L’IA vous aide à générer et à optimiser des images, afin de garantir que votre contenu soit visuellement attrayant et en accord avec votre marque.

>[!IMPORTANT]
>
>Les liens vers les images générées par l’IA sont temporaires et ne peuvent pas être utilisés pour diffuser des images à vos destinataires. Lorsque vous enregistrez votre diffusion, les images générées sont enregistrées dans votre instance Campaign et les liens sont remplacés. Enregistrez votre diffusion avant de l’envoyer.

## Pour les e-mails et les pages de destination {#email-web-channels}

Utilisez l’IA pour générer des expériences visuelles complètes pour vos diffusions par e-mail et vos pages de destination. Cette fonctionnalité vous permet de produire des images attrayantes et conformes à votre marque qui trouvent écho auprès de votre audience sur l’ensemble des points de contact numériques.

### Accéder et configurer {#access-configure}

Pour commencer à générer des images avec l’IA, configurez d’abord votre diffusion et ouvrez l’éditeur de contenu. Suivez les étapes ci-dessous pour préparer votre espace de travail et accéder au panneau Générer du contenu.

1. Créez et configurez votre diffusion :

   * **E-mail** : après avoir créé et configuré votre diffusion par e-mail, cliquez sur **[!UICONTROL Modifier le contenu]**. [En savoir plus](../email/create-email-content.md)
   * **Page de destination** : après avoir créé et configuré votre page de destination, cliquez sur **[!UICONTROL Modifier le contenu]**. [En savoir plus](../landing-pages/create-lp.md)

1. Sélectionnez la ressource à modifier et accédez au menu **[!UICONTROL Générer du contenu]**.

   ![Capture d’écran montrant la sélection du composant de texte dans Adobe Campaign Web](assets/image-genai-1.png){zoomable="yes"}

### Générer une image {#generate-content}

Découvrez comment créer des prompts efficaces et configurer les paramètres d’image pour générer des images visuellement attrayantes avec l’IA. Personnalisez des paramètres tels que le rapport L/H, l’intensité visuelle et l’éclairage pour créer des images conformes à votre marque et à vos objectifs de campagne.

1. Activez l’option **[!UICONTROL Style de référence]** pour utiliser l’IA afin de personnaliser le nouveau contenu en fonction du contenu sélectionné.

1. Sélectionnez votre **[!UICONTROL marque]** pour vous assurer que le contenu généré par l’IA correspond aux spécifications de votre marque. [En savoir plus](brands.md) sur les marques.

1. Ajustez le contenu en décrivant ce que vous souhaitez générer dans le champ **[!UICONTROL Prompt]**.

   Si vous avez besoin d’aide pour concevoir votre prompt, accédez à la **[!UICONTROL Bibliothèque de prompts]** qui vous met à disposition un large éventail d’idées de prompts pour améliorer vos diffusions. [En savoir plus sur les bonnes pratiques relatives aux prompts](ai-assistant-prompting-guide.md).

   ![Capture d’écran montrant la bibliothèque de prompts pour la génération d’images dans Adobe Campaign Web](assets/image-genai-2.png){zoomable="yes"}

1. Adaptez votre prompt à l’aide de l’option **[!UICONTROL Paramètres d’image]** :

   * **[!UICONTROL Modèle génératif]** : faites votre choix parmi le **[!UICONTROL modèle Adobe]** prêt à l’emploi, le **[!UICONTROL modèle de partenaire]** pour les fonctionnalités spécialisées ou les **[!UICONTROL modèles personnalisés]** formés sur les ressources de votre marque. [En savoir plus](generative-models.md)
   * **[!UICONTROL Format]** : déterminez la largeur et la hauteur de la ressource. Choisissez parmi les formats courants tels que 16:9, 4:3, 3:2 ou 1:1, ou saisissez une taille personnalisée.
   * **[!UICONTROL Type de contenu]** : cette propriété classe la nature de l’élément visuel, en faisant la distinction entre les différentes formes de représentation visuelle, telles que les photos, les graphiques ou les illustrations.
   * **[!UICONTROL Intensité visuelle]** : vous pouvez contrôler l’impact de l’image en ajustant son intensité. Un réglage inférieur (2) crée un aspect plus doux, tandis qu’un réglage supérieur (10) rend l’image plus vivante.
   * **[!UICONTROL Couleur et ton]** : ajustez l’aspect général des couleurs et l’ambiance ou l’atmosphère véhiculée.
   * **[!UICONTROL Éclairage]** : modifiez l’éclairage de l’image pour façonner son atmosphère et mettre en évidence des éléments spécifiques.
   * **[!UICONTROL Composition]** : organisez les éléments dans le cadre de l’image.

     ![Capture d’écran montrant les options de paramètres d’image dans Adobe Campaign Web](assets/image-genai-4.png){zoomable="yes"}

1. Dans le menu **[!UICONTROL Contenu de référence]**, cliquez sur **[!UICONTROL Charger un fichier]** pour ajouter toute ressource de marque incluant du contenu pouvant fournir du contexte supplémentaire à l’IA ou sélectionnez-en une chargée précédemment.

   Les fichiers précédemment chargés sont disponibles dans la liste déroulante **[!UICONTROL Contenu de référence chargé]**. Activez simplement les ressources que vous souhaitez inclure dans votre génération.

1. Quand la configuration de votre prompt vous satisfait, cliquez sur **[!UICONTROL Générer]**.

### Affiner et finaliser {#refine-finalize}

Après avoir généré des variations d’image, vous pouvez examiner les résultats, vérifier l’alignement sur la marque et sélectionner la meilleure option pour votre contenu.

1. Parcourez les **[!UICONTROL variations]** générées.

1. Cliquez sur l’icône de pourcentage pour afficher votre **[!UICONTROL score d’alignement sur la marque]** et identifier les alignements incorrects avec votre marque.

   En savoir plus sur le [score d’alignement sur la marque](../content/brands-score.md).

   ![](assets/image-genai-3.png){zoomable="yes"}

1. Cliquez sur **[!UICONTROL Aperçu]** pour afficher une version en plein écran de la variation sélectionnée ou sur **[!UICONTROL Appliquer]** pour remplacer votre contenu actuel.

1. Choisissez **[!UICONTROL Générer des résultats similaires]** si vous souhaitez afficher des images associées à cette variante.

1. Ouvrez l’onglet **[!UICONTROL Alignement sur la marque]** pour voir comment votre contenu s’aligne sur vos [directives de marque](../content/brands.md).

1. Cliquez sur **[!UICONTROL Sélectionner]** une fois que vous avez trouvé le contenu approprié.

1. Après avoir défini le contenu de votre message, cliquez sur le bouton **[!UICONTROL Simuler le contenu]** pour contrôler le rendu et vérifier les paramètres de personnalisation avec les profils de test. [En savoir plus](../preview-test/preview-content.md)

1. Examinez et activez votre contenu :
   * **E-mail** : lorsque vous avez défini le contenu, l’audience et le planning, vous pouvez préparer votre diffusion par e-mail. [En savoir plus](../monitor/prepare-send.md)
   * **Page de destination** : une fois votre page de destination prête, vous pouvez la publier afin de pouvoir l’utiliser dans un message. [En savoir plus](../landing-pages/create-lp.md)

## Pour les canaux mobiles {#mobile-channels}

Utilisez l’IA pour générer des images attrayantes pour les notifications push, afin de créer des communications mobiles visuellement attrayantes qui captent l’attention et trouvent écho auprès de votre audience.

### Accéder et configurer {#mobile-access-configure}

Pour commencer à générer des images pour les notifications push avec l’IA, configurez d’abord votre diffusion et ouvrez l’outil Générer du contenu.

1. Après avoir créé et configuré votre diffusion de notifications push, cliquez sur **[!UICONTROL Modifier le contenu]**. [En savoir plus](../push/create-push.md)

1. Accédez au menu **[!UICONTROL Afficher Générer du contenu]**.

   ![Copie d’écran affichant le menu Afficher Générer du contenu](assets/push-img-1.png){zoomable="yes"}

### Générer une image {#mobile-generate-content}

Après avoir accédé à Générer du contenu, vous pouvez ajuster les paramètres de génération afin de créer des images qui correspondent à votre marque et répondent aux objectifs de vos notifications push. Configurez les paramètres de prompt et d’image pour générer des visuels optimisés pour les affichages mobiles.

1. Sélectionnez votre **[!UICONTROL marque]** pour vous assurer que le contenu généré par l’IA correspond aux spécifications de votre marque. [En savoir plus](brands.md) sur les marques.

1. Ajustez le contenu en décrivant ce que vous souhaitez générer dans le champ **[!UICONTROL Prompt]**.

   Si vous avez besoin d’aide pour concevoir votre prompt, accédez à la **[!UICONTROL Bibliothèque de prompts]** qui vous met à disposition un large éventail d’idées de prompts pour améliorer vos campagnes. [En savoir plus sur les bonnes pratiques relatives aux prompts](ai-assistant-prompting-guide.md)

   ![Générer du contenu avec le champ et les options de prompt](assets/push-img-2.png){zoomable="yes"}

1. Sélectionnez **[!UICONTROL Image]** pour générer uniquement des ressources.

1. Choisissez vos **[!UICONTROL Paramètres d’image]** :

   * **[!UICONTROL Modèle génératif]** : faites votre choix parmi le **[!UICONTROL modèle Adobe]** prêt à l’emploi, le **[!UICONTROL modèle de partenaire]** pour les fonctionnalités spécialisées ou les **[!UICONTROL modèles personnalisés]** formés sur les ressources de votre marque. [En savoir plus](generative-models.md)
   * **[!UICONTROL Type de contenu]** : cette propriété classe la nature de l’élément visuel, en faisant la distinction entre les différentes formes de représentation visuelle, telles que les photos, les graphiques ou les illustrations.
   * **[!UICONTROL Intensité visuelle]** : vous pouvez contrôler l’impact de l’image en ajustant son intensité. Un paramètre inférieur (2) crée un aspect plus doux et modéré, tandis qu’un paramètre supérieur (10) rend l’image plus vivante et visuellement plus puissante.
   * **[!UICONTROL Éclairage]** : réglez l’éclairage de l’image afin de façonner son atmosphère et de mettre en évidence des éléments spécifiques.
   * **[!UICONTROL Composition]** : organisez les éléments dans le cadre de l’image.

     ![Capture d’écran affichant les options des paramètres d’image](assets/push-img-3.png){zoomable="yes"}

1. Dans le menu **[!UICONTROL Contenu de référence]**, cliquez sur **[!UICONTROL Charger un fichier]** pour ajouter toute ressource de marque incluant du contenu pouvant fournir du contexte supplémentaire à l’IA ou sélectionnez-en une chargée précédemment.

   Les fichiers précédemment chargés sont disponibles dans la liste déroulante **[!UICONTROL Contenu de référence chargé]**. Activez simplement les ressources que vous souhaitez inclure dans votre génération.

1. Lorsque votre prompt est prêt, cliquez sur **[!UICONTROL Générer]**.

### Affiner et finaliser {#mobile-refine-finalize}

Après avoir généré des variations d’images pour vos messages mobiles, vous pouvez affiner les résultats pour vous assurer qu’ils répondent exactement à vos besoins.

1. Après la génération, parcourez les **[!UICONTROL variations]**.

1. Cliquez sur l’icône de pourcentage pour afficher votre **[!UICONTROL score d’alignement sur la marque]** et identifier les alignements incorrects avec votre marque.

   En savoir plus sur le [score d’alignement sur la marque](../content/brands-score.md).

   ![](assets/push-img-4.png){zoomable="yes"}

1. Cliquez sur **[!UICONTROL Aperçu]** pour parcourir les **[!UICONTROL variations]**.

1. Ouvrez l’onglet **[!UICONTROL Alignement sur la marque]** pour voir comment votre contenu s’aligne sur vos [directives de marque](brands.md).

1. Cliquez sur **[!UICONTROL Sélectionner]** une fois que vous avez trouvé le contenu approprié.

Une fois que vous avez défini votre contenu, votre audience et votre planning, préparez votre diffusion via notification push. [En savoir plus](../monitor/prepare-send.md)
