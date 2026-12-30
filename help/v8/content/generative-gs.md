---
audience: end-user
title: Commencer avec la fonctionnalité de génération de contenu
description: Commencer avec la fonctionnalité de génération de contenu
exl-id: 0d00cb47-e740-407c-ac42-824f2fee44a6
TQID: 'https://experienceleague.adobe.com/jpw4u-Vy7M2Q9qRyQ2J3rJ-Mr8UKLUpxhw39tglbbNc'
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
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '968'
ht-degree: 91%
---
# Utiliser la fonctionnalité de génération de contenu {#generative-gs}

>[!CONTEXTUALHELP]
>id="acw_generation_settings"
>title="Générer du contenu"
>abstract="Après avoir conçu et personnalisé votre diffusion, utilisez l’IA pour améliorer votre contenu. Cette fonctionnalité simplifie le processus de personnalisation et d’amélioration du contenu en vous permettant d’affiner le contenu à travers la description de ce que vous souhaitez générer."

>[!CONTEXTUALHELP]
>id="acw_generation_context"
>title="Définir le contexte avec la fonctionnalité Générer du contenu dans Campaign"
>abstract="Pour utiliser le contenu sélectionné comme entrée pour la génération de contenu, activez le bouton (bascule) **Améliorer avec le contenu actuel**. Vous pouvez également charger vos ressources de marque pour les utiliser comme source. Si vous n’utilisez pas le contenu sélectionné, le chargement et la sélection de ressources de marque sont obligatoires."

>[!CONTEXTUALHELP]
>id="acw_emagica_generate"
>title="Conditions de l’IA générative d’Adobe"
>abstract="L’accès à cette fonctionnalité est soumis à votre acceptation des directives d’utilisation de l’IA générative d’Adobe Experience Cloud. Vérifiez la précision des résultats de cette fonctionnalité et assurez-vous qu’ils sont adaptés à votre cas d’utilisation."
>additional-url="https://www.adobe.com/fr/legal/licenses-terms/adobe-gen-ai-user-guidelines.html" text="Directives à l’intention des utilisateurs de l’IA générative Adobe"

>[!BEGINSHADEBOX]

**Sur cette page :** Découvrez comment configurer les autorisations nécessaires pour accéder à Generate Content in Adobe Campaign Web, appliquer ses mécanismes de sécurisation et ses limitations, et utiliser ses fonctionnalités, afin de produire rapidement du contenu percutant dans plusieurs langues.

>[!ENDSHADEBOX]

>[!INFO]
>
>Plongez dans une expérience pratique avec la [prévisualisation de notre fonctionnalité en direct](https://experienceleague.adobe.com/fr/apps/journey-optimizer/ai-assistant-content-accelerator), conçue pour explorer ses capacités en avant-première et comprendre pleinement ses possibilités.

À mesure que le secteur du marketing devient plus compétitif, les marques cherchent des moyens efficaces de générer rapidement du contenu percutant. L’option Générer du contenu dans Adobe Campaign Web, optimisée par Microsoft Azure OpenAI et Adobe Firefly, est la fonctionnalité de génération de contenu IA d’Adobe qui révolutionne la manière dont les spécialistes du marketing créent du contenu professionnel et cohérent pour les marques, sur des canaux tels que les e-mails, les SMS et les notifications push. Grâce à des modèles avancés de GenAI et à une compréhension approfondie des directives de la marque, l’option Générer du contenu génère automatiquement du contenu personnalisé, attrayant et efficace en fonction de l’objectif marketing, avec un contenu optimisé pour les styles, les mises en page et le ton de la marque, et bien plus encore.

L’option Générer du contenu prend en charge la génération **dans plusieurs langues**, ce qui vous permet d’atteindre et d’impliquer diverses audiences internationales. L’outil de génération de contenu est disponible dans les langues suivantes :

<table style="table-layout:fixed; margin-top: 0px; margin-bottom: 0px;">
  <tbody>
    <tr style="border: 0;background-color: #FFFFFF;">
      <td>
        <ul>
          <li>Chinois (Hong Kong)</li>
          <li>Chinois (simplifié)</li>
          <li>Chinois (Taïwan)</li>
          <li>Néerlandais</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Français</li>
          <li>Allemand</li>
          <li>Italien</li>
          <li>Japonais</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Norvégien</li>
          <li>Portugais</li>
          <li>Espagnol</li>
          <li>Suédois</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

L’option Générer du contenu simplifie la création et l’exécution de campagnes marketing sur différents canaux, tels que les e-mails, les SMS et les notifications push, afin de gagner du temps, d’améliorer l’efficacité et d’obtenir de meilleurs résultats.

>[!IMPORTANT]
>
>* Avant de commencer à utiliser cette fonctionnalité, lisez la section connexe sur les [Mécanismes de sécurisation et limitations](#generative-guardrails).
>
>* Vous devez accepter les termes d’un [contrat d’utilisation](https://www.adobe.com/fr/legal/licenses-terms/adobe-dx-gen-ai-user-guidelines.html) avant de pouvoir utiliser l’IA pour générer du contenu dans Adobe Campaign Web. Pour plus d’informations, contactez votre personne représentante Adobe.

## Accéder à la fonctionnalité de génération de contenu {#generative-access}

L’option Générer du contenu pour les e-mails, les notifications push, les pages de destination et les SMS est désormais disponible en disponibilité générale (GA) pour l’ensemble des utilisateurs et des utilisatrices. Les autorisations et les étapes requises pour accorder l’accès aux utilisateurs et utilisatrices sont détaillées ci-dessous.

+++ En savoir plus sur l’attribution des autorisations liées à la génération de contenu

1. **Accédez à [Admin Console](https://adminconsole.adobe.com/)**, au menu **Produits**, puis sélectionnez **Adobe Campaign Managed Cloud**.

1. Accédez à l’instance pour laquelle vous souhaitez accorder des autorisations, puis cliquez sur **Nouveau profil** pour créer un profil de produit avec le nom de profil de produit spécifique suivant :

   `Campaign - <instance-name> - AIAssistant`

1. Configurez le profil de produit avec les autorisations requises pour l’accès à la fonctionnalité de génération de contenu.

1. **Ajoutez des personnes ou des groupes d’utilisateurs et d’utilisatrices**. Choisissez l’une des options suivantes :
   * **Ajouter des personnes individuelles** : ajoutez les personnes requises directement à ce profil de produit.
   * **Ajouter des groupes d’utilisateurs et d’utilisatrices** : créez un groupe d’utilisateurs et d’utilisatrices, ajoutez des personnes à ce groupe, puis ajoutez le groupe au profil de produit.

Découvrez comment définir des autorisations dans Campaign dans [cette section](../get-started/permissions.md).

+++

## Mécanismes de sécurisation et limitations {#generative-guardrails}

Vous trouverez ci-dessous des instructions générales concernant l’utilisation de l’IA pour générer du contenu dans Adobe Campaign Web pour la génération d’e-mails :

* La qualité du contenu généré est fortement influencée par le prompt ou l’objectif marketing que vous définissez. Utilisez un prompt bien défini pour que le modèle GenAI soit interprété avec précision.
* Chargez des ressources de marque pour garantir un contenu précis et intégré à la marque. Autrement, le contenu est basé sur des informations disponibles au public. Le contenu chargé peut se présenter dans les formats suivants : fichiers PDF, JPEG, PNG ou ZIP (avec les formats de fichiers pris en charge).
* La taille maximale pour les ressources de marque chargées est de 50 Mo. Des fichiers plus volumineux ou de nombreuses images peuvent augmenter le temps de traitement.
* Utilisez des [modèles d’e-mail intégrés](../content/create-email-templates.md), des modèles spécifiques à la marque ou des modèles personnalisés pour créer le contenu de votre e-mail à l’aide de l’IA. Il est recommandé d’utiliser des modèles d’e-mail contenant jusqu’à 8 à 10 images.
* Signalez les sorties problématiques à l’aide des icônes de pouces vers le haut, vers le bas ou d’indicateurs lors de la sélection de variantes.
* Votre utilisation de la fonctionnalité Générer du contenu est soumise aux instructions d’utilisation de l’IA générative d’Adobe Experience Cloud. [En savoir plus](https://www.adobe.com/fr/legal/licenses-terms/adobe-dx-gen-ai-user-guidelines.html).
* Dans le cadre de l’engagement d’Adobe à la transparence dans l’utilisation d’outils d’IA générative dans la création de médias, Adobe applique Content Credentials (informations de traçabilité du contenu) lorsque le contenu ou un projet qui inclut une ressource générée par un Firefly est téléchargé ou exporté. [En savoir plus](https://helpx.adobe.com/fr/firefly/using/content-credentials.html).

Les limitations suivantes s’appliquent à la fonctionnalité Générer du contenu dans Adobe Campaign Web :

* La fonctionnalité de génération de contenu dans Adobe Campaign Web est actuellement prise en charge uniquement en anglais. Les entrées non anglaises peuvent produire des résultats incohérents ou erronés. Les questions portant sur des réponses non anglaises ne seront pas traitées ni améliorées pour le moment.
* Uniquement disponible pour les canaux e-mail, push et SMS.
* Le contenu de GenAI peut ne pas toujours être précis. Partagez vos commentaires afin que l’équipe d’ingénierie puisse affiner les modèles.
* Vous pouvez charger plusieurs ressources de marque, mais vous ne pouvez en exploiter qu’une seule pour une génération spécifique.
* Les liens vers les images générées par l’IA sont temporaires et ne peuvent pas être utilisés pour diffuser des images à vos destinataires. Lorsque vous enregistrez votre diffusion, les images générées sont enregistrées dans votre instance Campaign et les liens sont remplacés. Enregistrez votre diffusion avant de l’envoyer.

## Fonctionnalités de génération de contenu {#generative-features}

<table style="table-layout:fixed"><tr style="border: 0;">
<td>
<a href="generative-full-content.md">
<img alt="[Génération de contenu complet avec l’option Générer du contenu]" src="assets/do-not-localize/text-genai.jpeg">
</a>
<div>
<a href="generative-full-content.md"><strong>Génération de contenu complet avec l’option Générer du contenu</strong></a>
</div>
<p>
</td>
<td>
<a href="generative-text.md">
<img alt="[Génération de contenu textuel avec l’option Générer du contenu]" src="assets/do-not-localize/image-genai.jpeg">
</a>
<div><a href="generative-text.md"><strong>Génération de texte avec l’option Générer du contenu</strong>
</div>
<p>
</td>
<td>
<a href="generative-image.md">
<img alt="[Génération d’images avec l’option Générer du contenu]" src="assets/do-not-localize/email-genai.jpeg">
</a>
<div>
<a href="generative-image.md"><strong>Génération d’images avec l’option Générer du contenu</strong></a>
</div>
<p></td>
</tr></table>