# Utilisation d'Animax

## Step 0: Téléchargement des dépendances et initialisation d'Animax

Avant de pouvoir utiliser Animax, il faut s'assurer que toutes les dépendances nécessaires sont installées et que le projet est initialisé sur Google Colab.

### Exécution du code d'installation

1. **Ouvrez le notebook Animax dans Google Colab :**
   - Suivez les instructions de la page [Installation](lien_vers_la_page_installation) pour ouvrir le notebook Animax dans Google Colab.

2. **Exécutez la première section:**
   - La première cellule du notebook install les dépendances:
   - la deuseme et la  troisiem cellule sert a initialisation  de tools de download et autre de obtention de info et ep de anime depuis son lien.

   - Exécutez cette section en tout au chaque cellule en seul en cliquant sur les bouton "Play" à côté de celle-ci ou en utilisant le raccourci clavier `Shift + Entrée`.
< image represent un captur de ecran contien la section avec un fleche vers le button run de section>

3. **Vérification de l'installation :**
   - Le code installera les dépendances nécessaires (gradio, mega.py, youtube-dl) en utilisant `pip`.
   - Une fois l'installation terminée, un message "✅ Toutes les requirements ont été installées avec succès." s'affichera.

### Prochaines étapes

Une fois l'étape 0 terminée, vous pouvez passer à la section [Connexion de votre page à Animax](lien_vers_la_section_connexion) sur la page Utilisation pour configurer vos informations d'identification Facebook.

## Connexion de votre page à Animax

Avant d'utiliser les fonctionnalités de téléchargement et de publication, vous devez connecter votre page Facebook à Animax. Pour ce faire, vous devez configurer les informations d'identification de votre page dans la cellule dédiée du notebook Colab.

**Cellule de configuration :**

< capture de ecran mention avec de fleche oú vous devez ajouter PAGE_ID  et ACCESS_TOKEN >


**Informations requises :**

* **PAGE_ID :** L'identifiant unique de votre page Facebook.
* **ACCESS_TOKEN :** Un jeton d'accès qui permet à Animax d'accéder à votre page.
* **APP_SECRET :** Le secret de l'application Facebook que vous avez créée.

**Obtenir les informations d'identification :**

Vous pouvez obtenir ces informations en suivant l'une des deux méthodes décrites sur la page [Installation](lien_vers_la_page_installation) :

* **Option 1 : Configuration simplifiée (avec Alfred Pro)**
* **Option 2 : Configuration manuelle (avec Facebook for Developers)**

**Une fois que vous avez obtenu ces informations, remplacez les valeurs par défaut dans la cellule de configuration et exécutez-la.**

## Animax - FB Downloader : Télécharger des épisodes d'anime

Le module `Animax - FB Downloader` vous permet de télécharger facilement des épisodes d'anime depuis Animedar. Suivez ces étapes :

1. **URL de l'anime :**
   - Copiez l'URL de la page de l'anime sur Animedar (ex: `https://www.animedar.xyz/anime/shingeki-no-kyojin-the-final-season-kanketsu-hen/`) et collez-la dans le champ "URL de l'anime".

2. **Fetch :**
   - Cliquez sur le bouton "Fetch" pour récupérer les informations sur l'anime et ses épisodes.

3. **Sélection des épisodes :**
   - Cochez les cases correspondant aux épisodes que vous souhaitez télécharger. 

4. **Choix de la qualité :**
   - Sélectionnez la qualité vidéo souhaitée (SD, HD, FHD) dans le menu déroulant "Qualité".

5. **Démarrage du téléchargement :**
   - Cliquez sur le bouton "Start Download" pour lancer le téléchargement des épisodes sélectionnés.

6. **Suivi de la progression :**
   - La progression du téléchargement sera affichée dans la zone de texte "Output".

## Animax - FB Uploader : Publier des épisodes sur Facebook

Le module `Animax - FB Uploader` vous permet de publier les épisodes téléchargés sur votre page Facebook. Suivez ces étapes :

1. **Sélection des épisodes :**
   - Cochez les cases correspondant aux épisodes que vous souhaitez publier.

2. **Titre et description :**
   - Personnalisez le titre et la description de la vidéo dans les champs "Titre de la vidéo" et "Description de la vidéo". Vous pouvez utiliser des placeholders pour insérer dynamiquement des informations sur l'épisode (voir le guide des placeholders dans l'interface).

3. **Téléverser :**
   - Cliquez sur le bouton "Téléverser" pour publier les épisodes sélectionnés sur votre page Facebook.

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

