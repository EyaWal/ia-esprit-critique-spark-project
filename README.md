# IA et esprit critique des lycéens : un pipeline PySpark, MLlib et MLflow

> **In English.** A PySpark pipeline on a public survey of 51,352 Vietnamese high school students, from an Excel file to tracked MLlib models.
> It asks whether AI use habits, learning strategies and AI literacy are *associated* with critical thinking, measured by an 8-item test.
> The best model (GBT) reaches a test AUC of 0.792; AI literacy and metacognition are more strongly associated with the score than how often students use AI.

Projet individuel réalisé dans le cadre d'un cours de big data (Spark).

**Technologies :** PySpark, Spark MLlib, MLflow, pandas, scikit-learn, RAPIDS (GPU).

## Question et résultat principal

**Question :** les habitudes d'usage de l'IA, les stratégies d'apprentissage et la compétence en IA sont-elles associées au niveau d'esprit critique de lycéens ?

Il s'agit d'une enquête ponctuelle : les résultats décrivent des **associations**, pas des causes.

**Résultat :** un modèle GBT distingue les élèves à esprit critique élevé avec une **AUC de 0,792** sur le jeu de test, contre 0,5 pour le hasard. Son accuracy est de 0,719, contre 0,609 pour un modèle qui prédit toujours la classe majoritaire. La littératie en IA (corrélation de Spearman 0,353) et la métacognition (0,304) sont plus liées au score que la fréquence d'usage de l'IA (0,142).

![Courbes ROC et matrice de confusion du GBT](reports/figures/roc_matrice_confusion.png)

![Corrélation de chaque indice avec le score d'esprit critique](reports/figures/indices_correlation.png)

## Chaîne de traitement

![Chaîne de traitement](reports/figures/chaine_traitement.png)

- **Ingestion et qualité :** Excel converti en Parquet (13,59 Mo, puis 1,39 Mo) ; aucune valeur manquante ni hors échelle.
- **Intégration :** les codes de réponse sont décodés par jointure broadcast avec les feuilles `Codebook` et `Value Group`.
- **Cible :** nombre de bonnes réponses à 8 scénarios (0 à 8) ; classe 1 si le score atteint la médiane (5), soit 60,9 % des élèves. La clé de correction a été déduite par raisonnement, puis confirmée à l'identique par l'article des auteurs. Le seuil est un choix de ce projet.
- **Modèles :** 12 indices par bloc de questions (alpha de Cronbach), pipeline MLlib (imputation, one-hot, assemblage), découpage 80/20 à graine fixe, classes pondérées. Les scénarios sont exclus des variables explicatives.

## Modèles

| Modèle | Variables | AUC test |
|---|---|---|
| Baseline (classe majoritaire) | - | 0,500 |
| Régression logistique | 67 | 0,783 |
| Random Forest | 67 | 0,769 |
| **GBT** | 67 | **0,792** |
| Régression logistique | 24 | 0,762 |
| GBT | 24 | 0,776 |

Le jeu réduit (12 indices, 6 questions ordinales et 6 variables nominales : 5 de profil et la situation d'usage) ne coûte que 0,016 d'AUC au GBT. Les chiffres viennent de la dernière exécution complète du notebook ; deux exécutions séparées ont donné les mêmes AUC au millième près. Les 6 runs sont suivis dans MLflow :

![Runs MLflow triés par AUC](reports/figures/mlflow_runs.png)

**Spark face aux outils sur une seule machine.** À cette taille, Spark est plus lent :
- lecture et agrégation du fichier Parquet : pandas 0,10 s, Spark 0,28 s ;
- entraînement d'une régression logistique sur le jeu réduit : scikit-learn 2,51 s, MLlib 3,70 s. Les deux régressions n'utilisent pas le même découpage train/test : seul l'ordre de grandeur est comparable.

Spark est ici un choix d'apprentissage ; son intérêt viendrait avec un plus gros volume ou un cluster. Un test RAPIDS sur GPU montre un gain qui grandit avec le volume : la corrélation de Pearson est 9,5 fois plus rapide qu'avec pandas sur les données réelles, et 63 fois plus rapide sur un million de lignes dupliquées.

## Ce que suggèrent les résultats

Ces verdicts sont des **interprétations** des sorties du notebook, pas des tests statistiques formels.

| Hypothèse | Lecture |
|---|---|
| H1. Plus d'usage de l'IA, moins d'esprit critique | Non soutenue : le lien est faible et positif. |
| H2. La manière d'utiliser l'IA compte plus que la quantité | Plutôt soutenue, mais Q9 (évaluer les réponses de l'IA) recoupe la cible. |
| H3. La compétence en IA et les enseignants jouent un rôle | Partielle : la littératie en IA est le bloc le plus informatif (AUC 0,719 seul) ; aucun effet modérateur testé. |
| H4. Il existe des profils d'élèves distincts | Faible : 2 groupes peu nets (KMeans, silhouette 0,345), plutôt un gradient d'engagement. |
| H5. Le contexte compte autant que le comportement | Non soutenue : profil et conditions de l'école sont moins informatifs (AUC seul : profil 0,629, conditions de l'école 0,575, contre 0,719 pour la littératie en IA). |

## Limites

1. Enquête ponctuelle : associations, pas de causalité.
2. Échantillon : 8 provinces choisies par les auteurs, participation volontaire en ligne et réponses auto-déclarées de lycéens vietnamiens. L'échantillon est grand mais pas représentatif, et les résultats ne se généralisent pas automatiquement à d'autres pays.
3. Le bloc Q9 mesure l'esprit critique de façon auto-déclarée : il recoupe en partie la cible.
4. Un seul découpage train/test et des hyperparamètres fixés à la main, sans validation croisée.

## Lancer le projet

**Méthode recommandée : Google Colab.** C'est le seul lancement testé.
1. Télécharger le fichier de données en suivant [data/README.md](data/README.md) et le renommer `Data.xlsx`.
2. Ouvrir `notebooks/ia_esprit_critique_spark.ipynb` dans Colab (Fichier, Ouvrir un notebook, onglet GitHub).
3. Facultatif : choisir un environnement GPU T4 pour la partie RAPIDS. Sans GPU, cette partie est ignorée.
4. Lancer « Tout exécuter ». Le notebook installe ses dépendances, puis demande de téléverser `Data.xlsx`.

**En local : non testé.** Les étapes suivantes devraient fonctionner, mais elles n'ont pas été vérifiées.
1. Installer Java 17 ou plus, puis les dépendances : `pip install -r requirements.txt` (versions relevées sous Python 3.13).
2. Placer `Data.xlsx` dans `notebooks/`, à côté du notebook.
3. Ouvrir le notebook dans Jupyter ou VS Code et tout exécuter.

## Données

Dao, Chinh ; Nguyen, Thi Thu (2026), "A Large-Scale Survey Dataset on Artificial Intelligence (AI) Use, Cognitive Factors, and Critical Thinking among Vietnamese High School Students", Mendeley Data, v1, DOI [10.17632/fvpwyxbrb2.1](https://doi.org/10.17632/fvpwyxbrb2.1). Licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Article des auteurs : Nguyen, Thu Thi et al. (2026), SSRN 7237371 (preprint, non relu par des pairs).

## Usage de l'IA

Une partie du code et de la documentation a été écrite avec l'aide d'un assistant d'IA. Les chiffres proviennent de l'exécution du notebook.
