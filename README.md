# IDS multi-classes sur CIC-IDS2017

Projet de TP : Machine Learning pour la sécurité des réseaux (sujet 1 : système de détection d'intrusions).

Un IDS multi-classes (trafic normal et 6 familles d'attaques) est entraîné sur un échantillon de CIC-IDS2017, puis évalué avec un découpage train/test volontairement strict afin de ne pas surestimer ses performances.

## Données
CIC-IDS2017, fichier `MachineLearningCSV.zip` : https://www.unb.ca/cic/datasets/ids-2017.html

Le jeu de données n'est pas versionné (taille). Il faut le télécharger et le placer dans Google Drive (voir « Exécution »).

## Contenu du dépôt
| Fichier | Description |
|---|---|
| `projetAASR.ipynb` | Pipeline complet : nettoyage, split par blocs, sélection de variables, modèles, évaluation |
| `resultats_cv.csv` | Validation croisée par blocs (5 blocs consécutifs) |
| `resultats_test.csv` | Évaluation sur le jeu de test (split par blocs) |
| `resultats_cv_aleatoire.csv`, `resultats_test_aleatoire.csv` | Résultats de la **première version** (split aléatoire), conservés pour comparaison. Non régénérés par le notebook actuel |
| `fig_classes.png` | Distribution des classes (échelle log) |
| `fig_corr.png` | Corrélation entre variables |
| `fig_duree.png` | Durée des flux par classe |
| `fig_importance.png` | Importance des variables (Random Forest) |
| `fig_confusion_rf.png` | Matrice de confusion du modèle final (Random Forest sans `Destination Port`) |
| `fig_confusion_lgbm_avec_port.png` | Matrice de confusion de LightGBM avec `Destination Port` (cas d'échec) |
| `fig_confusion_aleatoire.png` | Matrice de confusion de la première version (split aléatoire) |

## Méthode

**Prétraitement.** Les 8 fichiers CSV sont concaténés (2 830 743 flux). Suppression des valeurs infinies et manquantes, puis des doublons exacts (308 381) avant tout découpage. Regroupement des classes : `DoS` (Hulk, GoldenEye, slowloris, Slowhttptest), `Brute Force` (FTP-Patator, SSH-Patator), `Web Attack` (3 types). `Infiltration` (36 flux) et `Heartbleed` (11 flux) sont retirées car trop rares. Sous-échantillonnage à 200 000 flux pour BENIGN et 50 000 par classe d'attaque, soit 363 241 flux.

**Découpage train/test par blocs.** Pour chaque couple (fichier, étiquette d'origine), les lignes sont prises dans leur ordre d'origine : les 70 % premiers vont dans le train, une zone tampon de 2 % est écartée, et les derniers flux (28 %) forment le test. Le train compte 254 275 flux et le test 101 699. Ce découpage évite qu'un flux de test ait un « jumeau » presque identique dans le train, ce qui arrive avec un tirage aléatoire. La validation croisée utilise 5 blocs consécutifs (`PredefinedSplit`).

**Sélection de variables.** Suppression des variables constantes, puis des variables corrélées à plus de 0,95, puis conservation des 25 variables les plus importantes selon un Random Forest (calculé sur le train uniquement).

**Modèles comparés.** Régression logistique (référence, avec normalisation), Random Forest (100 arbres) et LightGBM (200 itérations), tous avec `class_weight="balanced"`. Random Forest et LightGBM sont aussi évalués sans la variable `Destination Port`.

**Métriques.** Précision, rappel, F1 macro, PR-AUC, taux de faux positifs (flux bénins classés comme attaque), temps d'inférence pour 1 000 flux.

## Résultats (test, split par blocs)
| Modèle | F1 macro | PR-AUC | FPR (%) |
|---|---|---|---|
| Régression logistique (25 var.) | 0,644 | 0,774 | 30,400 |
| Random Forest (25 var.) | 0,870 | 0,869 | 0,050 |
| LightGBM (25 var.) | 0,384 | 0,307 | 60,889 |
| Random Forest (sans port) | 0,868 | 0,868 | 0,105 |
| LightGBM (sans port) | 0,872 | 0,873 | 0,080 |

Avec le split aléatoire de la première version, Random Forest et LightGBM atteignaient 0,993 de F1 macro : le découpage aléatoire surestimait les performances.

La validation croisée par blocs donne des F1 macro de 0,986 (Random Forest) et 0,994 (LightGBM), nettement au-dessus du test (environ 0,87). Cet écart est attendu : dans la validation croisée, le modèle apprend avec des blocs situés avant et après le bloc évalué, alors que le test demande de prédire la fin de chaque période à partir de son début. Le test est donc la mesure la plus fiable.

Points à retenir :
- Avec `Destination Port`, LightGBM s'effondre sur le test (60,9 % de faux positifs, rappel nul sur Bot et Web Attack), alors que sans cette variable il retrouve 0,872 de F1 macro.
- Pour le modèle final (Random Forest sans port), l'accuracy est de 98,4 %, mais la classe `Bot` n'est détectée qu'à 9,5 % (rappel), 90 % des flux Bot étant classés comme bénins.
- Le port est presque une étiquette du laboratoire : `Web Attack` est à 100 % sur le port 80 (train et test) et `Bot` est surtout sur le port 8080 (environ 52 % du train, 95 % du test). Le trafic bénin, lui, change de profil entre train et test (port 53 : environ 37 % puis 54 % ; port 443 : environ 27 % puis 13 % ; les ports 389 et 88 apparaissent dans le test). Cela rend le modèle avec port fragile, mais la cause exacte de l'échec de LightGBM sur Bot et Web Attack n'est pas établie.

## Vérification des scores élevés
Pour s'assurer que les bons scores ne viennent pas d'une fuite de données, le notebook contrôle :
- les doublons exacts, supprimés avant le découpage ;
- les quasi-doublons entre train et test (variables arrondies) : 0,1 % du test ;
- un test avec étiquettes d'entraînement mélangées : F1 macro de 0,151, soit le niveau du hasard ;
- l'effet de `Destination Port` (évaluation avec et sans cette variable) ;
- le changement de découpage (aléatoire, puis par blocs), qui fait passer le F1 macro de 0,993 à environ 0,87.

## Limites
- `MachineLearningCSV` ne contient pas d'horodatage : l'ordre des lignes sert de substitut au temps, et il n'est que partiellement chronologique (voir la vérification de l'étendue de chaque attaque dans le notebook).
- Le test ne contient que 545 flux `Bot` et 598 flux `Web Attack`, issus d'une seule période : leurs scores sont imprécis.
- Le sous-échantillonnage modifie les proportions de classes (BENIGN : environ 80 % du dataset d'origine, 55 % de l'échantillon) : la précision et la PR-AUC seraient moins bonnes en conditions réelles.
- 11 flux de l'échantillon (0,003 %, tous bénins) ont une durée inférieure ou égale à zéro, anomalie de l'outil d'extraction. Ils sont conservés car leur effet est négligeable.
- CIC-IDS2017 est un trafic généré en laboratoire, avec des problèmes d'étiquetage signalés dans la littérature.

## Exécution
1. Télécharger `MachineLearningCSV.zip` (sans le décompresser) et le placer dans Google Drive, dans le dossier `Mon Drive/projet_ids/` (nom exact).
2. Ouvrir `projetAASR.ipynb` dans Google Colab.
3. Exécuter les cellules dans l'ordre, en commençant par la première (montage du Drive et décompression).

Dépendances (préinstallées dans Colab, sinon `pip install ...`) : pandas, numpy, scikit-learn, lightgbm, matplotlib, seaborn, pyarrow. Les graines aléatoires sont fixées (`random_state=42`).

## Références
- Sharafaldin, Lashkari, Ghorbani, *Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization*, ICISSP 2018 (jeu de données CIC-IDS2017).
- Ke et al., *LightGBM: A Highly Efficient Gradient Boosting Decision Tree*, NeurIPS 2017.
- Engelen, Rimmer, Joosen, *Troubleshooting an Intrusion Detection Dataset: the CICIDS2017 Case Study*, 2021 (problèmes d'étiquetage).

(Vérifier les références exactes avant le rendu.)

## Auteures
Melina SADI
Ikram REMILA
