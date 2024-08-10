# Utilisation d'Animax

## Step 0: Téléchargement des dépendances et initialisation d'Animax

Avant de pouvoir utiliser Animax, il faut s'assurer que toutes les dépendances nécessaires sont installées et que le projet est initialisé sur Google Colab.

### Exécution du code d'installation

1. **Ouvrez le notebook Animax dans Google Colab :**
   - Suivez les instructions de la page [Installation](installation) pour ouvrir le notebook Animax dans Google Colab.

2. **Exécutez la première section:**
   - La première cellule du notebook installe les dépendances.
   - La deuxième et la troisième cellule servent à l'initialisation des outils de téléchargement et d'obtention des informations et épisodes de l'anime depuis son lien.
   - Exécutez chaque cellule en cliquant sur le bouton "Play" à côté de celle-ci ou en utilisant le raccourci clavier `Shift + Entrée`.

<img width="487" alt="un captur de ecran contien la section avec un fleche vers le button run de section" src="https://github.com/user-attachments/assets/58cb2b1e-d255-49b8-81f8-a204df04ad8d">


### Prochaines étapes

Une fois l'étape 0 terminée, vous pouvez passer à la section [Connexion de votre page à Animax](#connexion-de-votre-page-à-animax) sur la page Utilisation pour configurer vos informations d'identification Facebook.

## Connexion de votre page à Animax

Avant d'utiliser les fonctionnalités de téléchargement et de publication, vous devez connecter votre page Facebook à Animax. Pour ce faire, vous devez configurer les informations d'identification de votre page dans la cellule dédiée du notebook Colab.

**Cellule de configuration :**

<img width="488" alt="capture de ecran mention avec de fleche oú vous devez ajouter PAGE_ID  et ACCESS_TOKEN" src="https://github.com/user-attachments/assets/2540a01b-5f85-48dd-b43a-c429961a0277">


**Informations requises :**

* **PAGE_ID :** L'identifiant unique de votre page Facebook.
* **ACCESS_TOKEN :** Un jeton d'accès qui permet à Animax d'accéder à votre page.
* **APP_SECRET :** Le secret de l'application Facebook que vous avez créée.

**Obtenir les informations d'identification :**

Vous pouvez obtenir ces informations en suivant l'une des deux méthodes décrites sur la page [Installation](lien_vers_la_page_installation) :

* **Option 1 : Configuration simplifiée (avec Alfred Pro)**
* **Option 2 : Configuration manuelle (avec Facebook for Developers)**

_Visitez [Facebook for Developers](https://developers.facebook.com/) pour plus d'informations._

**Une fois que vous avez obtenu ces informations, remplacez les valeurs par défaut dans la cellule de configuration et exécutez-la.**

## Option 1 : Configuration simplifiée (avec Alfred Pro)

Cette option est la plus simple et la plus rapide pour obtenir vos informations d'identification Facebook. Elle nécessite l'utilisation d'Alfred Pro, un outil qui simplifie la gestion des pages Facebook.

1. **Ajouter Alfred Pro comme administrateur de votre page Facebook :**
   - Accédez à votre page Facebook et rendez-vous dans les paramètres.
   - Dans la section "Rôles de la Page", ajoutez Alfred Pro ([lien vers le profil Facebook d'Alfred Pro](https://www.facebook.com/pro.alfred.fb)) comme administrateur.

2. **Exécuter l'interface graphique `Get Access Token GUI` :**
   - Dans le notebook Animax, exécutez la cellule qui contient l'interface graphique `Get Access Token GUI` et ouvrez le lien de l'interface dans un nouvel onglet.
   <img width="587" alt="Capture d'écran 2024-08-10 044924" src="https://github.com/user-attachments/assets/f6331797-0c20-4817-bf37-8bce22dda3f1">

3. **Vérification de la page :**
   - L'interface graphique vous guidera à travers les étapes nécessaires pour obtenir votre jeton d'accès et l'ID de votre page.
     - Vous devez copier le message:


     <img width="770" alt="Capture d'écran 2024-08-10 045108" src="https://github.com/user-attachments/assets/4d6c235d-2c7f-4134-bef2-a2d405b0f6c1">


     - Postez le message dans votre page sans le modifier:


     <img width="721" alt="Capture d'écran 2024-08-10 045607" src="https://github.com/user-attachments/assets/3d742d05-2a0a-4bac-9f04-4261076746bf">


     - Cliquez sur "Vérifier". Il ne vous reste plus qu'à obtenir l'ID de la page et le jeton d'accès dans cette étape:


     <img width="850" alt="Capture d'écran 2024-08-10 045942" src="https://github.com/user-attachments/assets/ca56bef7-7a61-4510-b386-70f9538f9e1a">

## Option 2 : Configuration manuelle (avec Facebook for Developers)

_Visitez [Facebook for Developers](https://developers.facebook.com/) pour plus d'informations._

 **Saisir les informations d'identification :**
   - Une fois que vous avez obtenu vos informations d'identification, copiez-les dans la cellule de configuration (voir la section "Connexion de votre page à Animax").

 **Exécuter la cellule de configuration :**
   - Exécutez la cellule de configuration pour connecter votre page Facebook à Animax.

## Animax - FB Downloader : Télécharger des épisodes d'anime

Le module `Animax - FB Downloader` vous permet de télécharger facilement des épisodes d'anime depuis Animedar. Suivez ces étapes :

1. **URL de l'anime :**
   - Copiez l'URL de la page de l'anime sur Animedar (ex: `https://www.animedar.xyz/anime/one-piece/`) et collez-la dans le champ "URL de l'anime".

2. **Fetch :**
   - Cliquez sur le bouton "Fetch" pour récupérer les informations sur l'anime et ses épisodes.

3. **Sélection des épisodes :**
   - Cochez les cases correspondant aux épisodes que vous souhaitez télécharger. 

<img width="781" alt="Capture d'écran 2024-08-10 050318" src="https://github.com/user-attachments/assets/bec45db7-6ff0-44e0-b3df-206bed9ebac9">

4. **Choix de la qualité :**
   - Sélectionnez la qualité vidéo souhaitée (SD, HD, FHD) dans le menu déroulant "Qualité".

5. **Démarrage du téléchargement :**
   - Cliquez sur le bouton "Télécharger" pour lancer le téléchargement des épisodes sélectionnés.

6. **Suivi de la progression :**
   - La progression du téléchargement sera affichée dans la zone de texte "Output".

![Capture d’écran_10-8-2024_5737_7ba7859864d3b2aa29 gradio live](https://github.com/user-attachments/assets/05794346-74d2-4a39-b68d-b2ed68cc6eac)

## Animax - FB Uploader : Publier des épisodes sur Facebook

Le module `Animax - FB Uploader` vous permet de publier les épisodes téléchargés sur votre page Facebook. Suivez ces étapes :

1. **Sélection des épisodes :**
   - Cochez les cases correspondant aux épisodes que vous souhaitez publier.

2. **Titre et description :**
   - Personnalisez le titre et la description de la vidéo dans les champs "Titre de la vidéo" et "Description de la vidéo". Vous pouvez utiliser des placeholders pour insérer dynamiquement des informations sur l'épisode (voir le guide des placeholders dans l'interface).

3. **Téléverser :**
   - Cliquez sur le bouton "Téléverser" pour publier les épisodes sélectionnés sur votre page Facebook.
![Capture d’écran_10-8-2024_51044_7586b9574caea1ec89 gradio live](https://github.com/user-attachments/assets/f9f276a9-5ef1-49d2-906a-1b3d5c0c422b)

4. **Suivi de la progression :**
   - La progression du téléversement sera affichée dans la zone de texte "Statut du téléchargement".

## Guide des Placeholders

Les placeholders suivants peuvent être utilisés dans le titre et la description des vidéos :

| Placeholder | Description |
|---|---|
| `#Episode` | Numéro de l'épisode |
| `#Anime` | Nom de l'anime |
| `#Image` | Lien de l'image de couverture |
| `#حالة` | Statut |
| `#الاستوديو` | Studio |
| `#تم_الإصدار` | Année de sortie |
| `#المدة` | Durée |
| `#الموسم` | Saison |
| `#النوع` | Type |
| `#الرقابة` | Classification |
| `#المخرج` | Réalisateur |
| `#نشر_بواسطة` | Publié par |
| `#تم_الإصدار_في` | Date de sortie |
| `#تحديث_في` | Date de mise à jour |
| `#صنف` | Genres |
| `#quality` | Qualité |

## Exemple d'utilisation

**Titre :** `- 🎬 #Anime - #Episode`

**Description :**
```
- 🎬 #Anime - #Episode
- 🌟 الحالة: #حالة
- 🏢 الاستوديو: #الاستوديو
- 📅 تاريخ الإصدار: #تم_الإصدار
- ⏱️ المدة: #المدة
- 🔢 الموسم: #الموسم
- 📺 النوع: #النوع
- 🔞 التصنيف العمري: #الرقابة
- 🎭 المخرج: #المخرج
- 👤 نشر بواسطة: #نشر_بواسطة
- 📆 تم الإصدار في: #تم_الإصدار_في
- 🔄 آخر تحديث: #تحديث_في
- 🎭 التصنيف: #صنف
- 🖥️ جودة: #quality

#ep_name

لمشاهدة جميع حلقات الأنمي:
https://www.facebook.com/profile.php?id=61559275076350

تابعونا على:
Facebook: https://www.facebook.com/pro.alfred.fb/
Telegram: https://t.me/Animax_By_Alfred
```

## Remarques

* Assurez-vous d'avoir correctement configuré les informations d'identification de votre page Facebook avant d'utiliser `Animax - FB Uploader`.
* La vitesse de téléchargement et de publication peut varier en fonction de votre connexion Internet.

N'hésitez pas à nous contacter si vous avez des questions ou rencontrez des problèmes lors de l'utilisation d'Animax.
