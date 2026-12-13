# Veille-Technologique-BigData-IA

# Veille stratégique sur l’écosystème Big Data et IA générative en entreprise

### De la collecte automatisée des sources à un assistant décisionnel RAG

## 1. Présentation du projet

Ce projet a été réalisé dans le cadre de la matière **Technique de veille**, en troisième année Licence en Big Data et Analyse des Données à l’Institut Supérieur d’Informatique et de Multimédia de Sfax (ISIMS), durant l’année universitaire 2026-2027.

Il consiste à concevoir et à mettre en œuvre une chaîne complète de veille stratégique autour de l’écosystème du Big Data et de l’intelligence artificielle générative en entreprise.

Face à l'évolution rapide des technologies, les entreprises doivent identifier les nouveaux modèles d'IA open-source, les frameworks Data/MLOps et les solutions d'infrastructure susceptibles d'améliorer leurs performances tout en réduisant leurs coûts.

Le projet adopte le scénario d'une PME Tech dont le décideur principal est le responsable technique (CTO). L'objectif est de transformer un ensemble d'informations provenant de différentes sources en connaissances structurées et en recommandations utiles à la prise de décision.

## 2. Problématique

La veille stratégique est organisée autour de la question décisionnelle suivante :

**Quels nouveaux modèles open-source, frameworks Data/MLOps ou APIs adopter pour réduire nos coûts d'infrastructure ?**

Cette problématique guide le choix des sources, la collecte des articles, leur filtrage, leur analyse et la construction de l'assistant décisionnel.

## 3. Objectifs du projet

Les principaux objectifs sont :

- Définir le périmètre de la veille et identifier les axes thématiques prioritaires.
- Construire une matrice bilingue de mots-clés français et anglais.
- Identifier et organiser des sources d'information spécialisées.
- Automatiser la collecte des articles à partir de plusieurs canaux.
- Nettoyer, dédupliquer et filtrer les informations collectées.
- Structurer les articles dans un corpus exploitable.
- Utiliser un modèle de langage local pour produire des fiches de veille décisionnelles.
- Construire un assistant conversationnel RAG capable de répondre à partir de la base documentaire.
- Évaluer la fiabilité de l'assistant à travers plusieurs tests.

## 4. Axes thématiques de la veille

La veille est organisée autour de trois axes complémentaires :

### Axe 1 : Modèles et IA générative open-source
- Nouveaux modèles de langage (LLM).
- Modèles open-source et open-weight.
- Techniques de fine-tuning.
- Optimisation de l'inférence.
- Quantification et architectures d'agents IA.

### Axe 2 : Data Engineering et MLOps
- Pipelines de données.
- Frameworks de traitement et d'intégration des données.
- Déploiement des modèles.
- Industrialisation des solutions d'intelligence artificielle.
- Outils et pratiques MLOps.

### Axe 3 : Coûts et infrastructure IA
- Infrastructure GPU.
- Solutions Cloud.
- APIs d'intelligence artificielle.
- Optimisation des ressources informatiques.
- Réduction des coûts d'entraînement et d'inférence.

Une matrice bilingue comprenant **25 termes d'inclusion et 5 termes d'exclusion** permet de sélectionner les informations correspondant au périmètre de la veille.

## 5. Architecture générale du projet

Le projet suit une chaîne de traitement organisée en plusieurs étapes :

1. **Cadrage de la veille :** définition de la problématique, des axes thématiques, des mots-clés et des sources.
2. **Collecte automatisée :** récupération des articles à partir de Feedly, Google Alerts et ActuIA.
3. **Préparation du corpus :** nettoyage, déduplication et filtrage des articles.
4. **Analyse intelligente :** utilisation d'un modèle de langage local pour produire des fiches décisionnelles.
5. **Indexation vectorielle :** transformation des fiches en embeddings et création d'un index FAISS.
6. **Assistant RAG :** recherche documentaire et génération de réponses fondées sur les sources collectées.
7. **Évaluation :** réalisation de tests pour examiner la pertinence et la fiabilité des réponses.

## 6. Collecte automatisée des données

La collecte repose sur trois canaux complémentaires.

### 6.1 Feedly et les flux RSS

Feedly est utilisé comme agrégateur de flux RSS. Les sources sont organisées en trois dossiers correspondant aux axes thématiques du projet.

Un export au format OPML permet de récupérer automatiquement les abonnements et de les exploiter dans le notebook Python.

Le script :
- Lit le fichier OPML.
- Détecte automatiquement les flux RSS ou Atom.
- Récupère les articles disponibles.
- Nettoie les liens de redirection Google.
- Limite la collecte à huit articles par flux.

Au total, 13 flux sont détectés. Deux flux ne fournissent pas d'articles exploitables : LeBigData.fr renvoie une erreur HTTP 403 et le blog LangChain retourne un flux vide.

Les 11 flux actifs fournissent **88 articles**.

### 6.2 Google Alerts

Google Alerts complète la veille en permettant de surveiller automatiquement les nouvelles publications correspondant aux expressions recherchées.

L'alerte est intégrée à Feedly sous forme de flux RSS afin de centraliser les informations avec les autres sources.

### 6.3 Web scraping avec Python et BeautifulSoup

Le site ActuIA est utilisé comme source complémentaire pour récupérer des articles qui ne sont pas nécessairement accessibles par les flux RSS exploités.

Le scraping repose sur :
- La bibliothèque `requests` pour envoyer les requêtes HTTP.
- La bibliothèque `BeautifulSoup` pour analyser le contenu HTML.
- L'identification des liens et titres d'articles.
- La récupération des extraits disponibles.
- La suppression des liens dupliqués.

Le script permet de collecter **15 articles** depuis ActuIA.

### 6.4 Consolidation des données

Les résultats RSS et scraping sont fusionnés dans un fichier CSV unique :

`veille_brute.csv`

Le corpus brut contient **103 articles et 7 colonnes** :
- `Titre` : titre de l'article.
- `Extrait` : extrait textuel de 300 caractères maximum.
- `Categorie` : catégorie ou dossier d'origine.
- `Source` : nom du site ou de la source.
- `Date` : date de publication lorsqu'elle est disponible.
- `Type_Source` : RSS ou SCRAPING.
- `Lien` : adresse de l'article.

## 7. Nettoyage et structuration du corpus

Après la collecte, un traitement est appliqué afin de garantir la qualité et la cohérence des informations.

Les opérations comprennent :

- Suppression des articles dont le titre ou le lien est manquant.
- Nettoyage des espaces superflus.
- Gestion des valeurs vides.
- Suppression des doublons selon les liens puis les titres.
- Filtrage à partir de la matrice bilingue de mots-clés.

Un article est conservé lorsqu'il contient au moins un terme d'inclusion dans son titre ou son extrait et aucun terme d'exclusion.

### Résultats du traitement

| Indicateur | Résultat |
|---|---:|
| Articles collectés par RSS | 88 |
| Articles collectés par scraping | 15 |
| Corpus brut | 103 |
| Articles retenus | 39 |
| Articles RSS retenus | 36 |
| Articles issus du scraping retenus | 3 |
| Bruit écarté | 62,1 % |

Le corpus final est enregistré dans :

`veille_propre.csv`

Une colonne supplémentaire `Fiche_IA` regroupe les informations essentielles de chaque article : titre, catégorie, source, extrait et lien. Elle constitue l'unité documentaire utilisée pour l'analyse par LLM et l'indexation RAG.

## 8. Analyse des articles par intelligence artificielle générative

Cette étape vise à transformer les articles collectés en informations synthétiques et exploitables pour la prise de décision.

### 8.1 Modèle utilisé

Le projet utilise **Qwen3:8B**, exécuté localement à travers Ollama.

Ce choix permet d'expérimenter un modèle de langage open-weight sans dépendre d'une API payante.

### 8.2 Méthode de prompt R-C-T-F

L'analyse repose sur une structure de prompt composée de quatre éléments :

- **Rôle :** analyste de veille stratégique spécialisé en Big Data et IA générative, conseiller du CTO d'une PME Tech.
- **Contexte :** titre, source, catégorie, extrait et lien de l'article.
- **Tâche :** évaluer la pertinence de l'article par rapport à la problématique décisionnelle.
- **Format :** produire une fiche structurée en trois lignes.

Chaque fiche contient :
1. Le niveau de pertinence : Haute, Moyenne ou Faible.
2. Une synthèse factuelle des informations importantes.
3. Une recommandation décisionnelle accompagnée de son impact attendu sur les coûts d'infrastructure.

### 8.3 Résultats de l'analyse

Un échantillon aléatoire de 12 articles est analysé, avec une graine fixée à 42 pour assurer la reproductibilité.

| Indicateur | Résultat |
|---|---:|
| Articles analysés | 12 |
| Pertinence haute | 2 |
| Pertinence moyenne | 8 |
| Pertinence faible | 2 |
| Fiches respectant le format demandé | 12/12 |

Les résultats sont enregistrés dans :

`bulletin_veille_IA.csv`

## 9. Construction de l'assistant décisionnel RAG

L'objectif de cette étape est de permettre à l'utilisateur d'interroger la base de veille en langage naturel et d'obtenir des réponses fondées sur les informations collectées.

### 9.1 Principe du RAG

Le RAG (*Retrieval-Augmented Generation*) combine deux mécanismes :

1. La recherche des documents les plus pertinents par rapport à la question.
2. La génération d'une réponse par un modèle de langage à partir des documents retrouvés.

Ainsi, l'assistant s'appuie sur la base documentaire du projet plutôt que de répondre uniquement à partir de ses connaissances générales.

### 9.2 Embeddings multilingues et indexation FAISS

Le modèle `paraphrase-multilingual-MiniLM-L12-v2` est utilisé pour transformer les fiches documentaires en vecteurs numériques de **384 dimensions**.

Les vecteurs sont normalisés selon la norme L2, puis intégrés dans un index FAISS de type `IndexFlatIP`.

Cette configuration permet d'effectuer une recherche par similarité cosinus et de retrouver les fiches les plus proches d'une question, en français comme en anglais.

### 9.3 Recherche et contrôle de pertinence

L'assistant applique trois mécanismes successifs :

1. **Recherche vectorielle :** FAISS récupère les trois fiches les plus proches de la question (`k = 3`). Les résultats dont le score est inférieur à 0,35 sont écartés.
2. **Contrôle de pertinence :** un premier appel au modèle Qwen3 vérifie si les sources retrouvées contiennent réellement des informations utiles pour répondre. Le modèle doit retourner uniquement OUI ou NON.
3. **Génération de la réponse :** si le contrôle est positif, un second appel génère une réponse à partir des sources fournies, sans ajouter de faits, chiffres ou liens non présents dans la base.

Si aucune source pertinente n'est disponible, l'assistant retourne :

`Information non disponible dans la base de veille CSV vérifiée.`

### 9.4 Interface utilisateur avec Gradio

Une interface Gradio permet d'interagir avec l'assistant sans avoir à exécuter directement les fonctions Python.

Elle permet notamment :
- De saisir une question en langage naturel.
- De récupérer une réponse générée à partir de la base de veille.
- De consulter les sources utilisées.
- De modifier les paramètres de recherche : nombre de sources, seuil de similarité et température.

## 10. Audit de fiabilité de l'assistant

Un audit composé de trois tests permet d'évaluer le comportement de l'assistant dans différentes situations.

| Test | Scénario | Résultat obtenu |
|---|---|---|
| Test 1 | Question couverte sur les stratégies de prompt engineering pour réduire les coûts d'inférence du résumé d'images | Refus inattendu, à analyser |
| Test 2 | Question hors périmètre sur le tarif d'une licence médicale de chirurgie robotique en Tunisie | Refus conforme |
| Test 3 | Même question hors périmètre avec des paramètres dégradés | Refus conforme |

Les tests 2 et 3 montrent que le contrôle de pertinence empêche l'assistant de produire une réponse inventée, même lorsque les paramètres de recherche et de génération sont volontairement modifiés.

Le premier test révèle cependant un faux refus possible : les sources retrouvées pour une question voisine présentent des scores de similarité de 0,443, 0,435 et 0,432. Ce résultat montre que la recherche vectorielle fonctionne, mais que le contrôle de pertinence peut être trop strict.

## 11. Technologies et outils utilisés

| Technologie / Outil | Rôle dans le projet |
|---|---|
| Mindomo | Création de la carte mentale et cadrage de la veille |
| Feedly | Agrégation et organisation des flux RSS |
| Google Alerts | Surveillance des nouvelles publications |
| Python | Développement du pipeline de veille |
| Requests | Requêtes HTTP pour la collecte |
| BeautifulSoup | Extraction des informations depuis les pages HTML |
| Pandas | Nettoyage, filtrage et structuration des données |
| Matplotlib | Visualisation et statistiques descriptives |
| Google Colab | Environnement d'exécution des notebooks |
| Ollama | Exécution locale du modèle de langage |
| Qwen3:8B | Analyse des articles et génération des réponses |
| Sentence-Transformers | Création des embeddings multilingues |
| FAISS | Recherche vectorielle et récupération documentaire |
| Gradio | Interface conversationnelle de l'assistant |

## 12. Structure des livrables

Les principaux livrables produits dans le cadre du projet sont :

| Fichier | Description |
|---|---|
| `feedly.opml` | Export des 13 abonnements Feedly |
| `veille_brute.csv` | Corpus brut de 103 articles |
| `veille_propre.csv` | Corpus filtré de 39 articles avec la colonne `Fiche_IA` |
| `bulletin_veille_IA.csv` | Bulletin de veille contenant les 12 analyses générées |
| Notebook Google Colab | Code de collecte, traitement, analyse et construction du RAG |
| Présentation PowerPoint | Support de présentation orale du projet |

## 13. Limites identifiées

Le projet présente certaines limites qui doivent être prises en compte :

- La base finale contient 39 articles et repose sur des extraits de 300 caractères maximum.
- Deux flux sur les 13 détectés n'ont pas fourni d'articles exploitables.
- Les articles collectés par scraping ne disposent pas de date de publication.
- La classification thématique par règles laisse 59 % des articles dans la catégorie « Autres ».
- L'analyse par LLM porte uniquement sur un échantillon de 12 articles.
- Le niveau de pertinence attribué par le modèle reste une appréciation automatisée.
- Le contrôle strict de pertinence peut provoquer des refus injustifiés.

## 14. Perspectives d'amélioration

Plusieurs améliorations peuvent être envisagées :

- Collecter le texte complet des articles au lieu de se limiter aux extraits.
- Constituer un jeu de questions de référence pour mesurer les faux refus.
- Enrichir la classification thématique avec un lexique plus complet ou des embeddings.
- Mettre en place une recherche hybride combinant mots-clés et similarité vectorielle.
- Tester un modèle de langage plus puissant, comme Qwen3:14B, sur GPU.
- Automatiser la collecte de manière périodique pour passer d'une veille ponctuelle à une veille continue.
- Remplacer les flux inactifs par des sources équivalentes.

## 15. Conclusion

Ce projet a permis de mettre en œuvre une chaîne complète de veille stratégique associant collecte automatisée, traitement des données, intelligence artificielle générative et recherche documentaire.

À partir de 103 articles collectés, 39 articles pertinents ont été retenus après nettoyage et filtrage. Un modèle de langage local a ensuite produit des fiches décisionnelles, tandis qu'un assistant RAG basé sur FAISS et Qwen3 permet d'interroger la base en langage naturel.

Au-delà de la réalisation technique, ce travail met en évidence l'importance de la qualité des données, de la pertinence des sources et de l'évaluation des systèmes d'IA pour accompagner la prise de décision en entreprise.

---

## Auteurs

- **Asma GUESMI**
- **Ines GUESMI**

**Formation :** 3ᵉ année — Licence en Big Data et Analyse des Données  
**Établissement :** Institut Supérieur d'Informatique et de Multimédia de Sfax (ISIMS)  
**Matière :** Technique de veille  
**Année universitaire :** 2026-2027

## Ressources et documentation

- [Feedly](https://feedly.com)
- [Google Alerts](https://www.google.com/alerts)
- [ActuIA](https://www.actuia.com)
- [Ollama](https://ollama.com)
- [Qwen3](https://ollama.com/library/qwen3)
- [FAISS](https://github.com/facebookresearch/faiss)
- [Sentence-Transformers](https://www.sbert.net)
- [Modèle multilingue MiniLM](https://huggingface.co/sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2)
- [Gradio](https://www.gradio.app)

---

*Projet académique réalisé dans le cadre de la matière Technique de veille — ISIMS, 2026-2027.*
