# Données

Le fichier de données n'est pas inclus dans ce dépôt. Il faut le télécharger depuis sa source.

## Source et citation

Dao, Chinh ; Nguyen, Thi Thu (2026), "A Large-Scale Survey Dataset on Artificial Intelligence (AI) Use, Cognitive Factors, and Critical Thinking among Vietnamese High School Students", Mendeley Data, v1, DOI [10.17632/fvpwyxbrb2.1](https://doi.org/10.17632/fvpwyxbrb2.1).

Contenu : 51 352 lycéens vietnamiens (classes 10 à 12), une ligne par élève, 75 variables, aucune valeur manquante.

Article des auteurs, qui décrit la collecte et la clé de correction : Nguyen, Thu Thi et al. (2026), SSRN 7237371. C'est un preprint, non relu par des pairs.

## Licence

Le jeu de données est publié sous licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (métadonnées DataCite du DOI). Il peut être réutilisé et modifié à condition de citer la source ci-dessus.

## Téléchargement

1. Ouvrir le lien DOI ci-dessus et télécharger le jeu de données.
2. Le fichier utile s'appelle `1. Data.xlsx`. Le second fichier, `2. Questionnaire.docx` (questionnaire complet), n'est pas nécessaire pour exécuter le code.
3. Renommer `1. Data.xlsx` en `Data.xlsx`, le nom attendu par le code.
4. Sous Google Colab (méthode recommandée), le notebook demande de téléverser `Data.xlsx` au lancement.
   En local (non testé), placer `Data.xlsx` dans `notebooks/`, à côté du notebook.

Les fichiers `.xlsx` sont exclus du dépôt par le `.gitignore`.

## Structure du fichier

`Data.xlsx` contient trois feuilles :

| Feuille | Contenu |
|---|---|
| `Data` | Réponses codées en nombres, une ligne par élève |
| `Codebook` | Texte de chaque question, type d'échelle, groupe de valeurs |
| `Value Group` | Correspondance entre code et libellé (82 lignes) |

## Modifications apportées dans ce projet

Le fichier d'origine n'est pas modifié. Le notebook en dérive les éléments suivants, recalculés à chaque exécution :

- **Noms de colonnes :** les codes sont normalisés (`A6.1` devient `a6_1`) pour relier les trois feuilles.
- **Décodage :** les réponses codées sont traduites en libellés lisibles par jointure avec `Codebook` et `Value Group`. Ces libellés servent à l'exploration ; les modèles utilisent les codes numériques.
- **Score d'esprit critique :** `ct_score` = nombre de bonnes réponses aux 8 scénarios `s1` à `s8` (0 à 8), avec la clé publiée par les auteurs (B, D, B, C, B, C, C, C).
- **Classe à prédire :** `label = 1` si `ct_score >= 5` (la médiane). Ce seuil est un choix de ce projet, pas des auteurs.
- **Indices :** 12 indices, chacun la moyenne des questions d'un même bloc (par exemple la littératie en IA, bloc Q10).
