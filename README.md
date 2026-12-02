<h1 align="center">Sparse PCA-L1 pour la détection d'intrusions dans les réseaux IoT</h1>

<p align="center">
  <b>Proposition de variantes sparses de l'algorithme PCA-L1 de Kwak</b><br>
  Mémoire de fin d'études · Master DevOps & Cloud Computing (MDCC)<br>
  Faculté Polydisciplinaire de Larache · Université Abdelmalek Essaâdi · 2025-2026
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/scikit--learn-1.6.1-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/XGBoost-3.2.0-337AB7" alt="XGBoost">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/Dataset-CICIoT2023-2E7D32" alt="CICIoT2023">
</p>

---

## 📌 Résumé

Les systèmes de détection d'intrusions (IDS) fondés sur le Machine Learning se heurtent à la **forte dimensionnalité** des données de trafic IoT, qui augmente la complexité de calcul et dégrade les performances des classifieurs. La PCA classique, méthode de référence, présente deux limites : elle est **sensible aux valeurs aberrantes** (norme ℓ2) et ses composantes sont **denses**, donc peu interprétables.

Ce travail propose et compare **trois variantes de Sparse PCA basées sur la norme L1**, dérivées de l'algorithme de **Kwak (2008)**, comme technique de réduction de dimension adaptée aux environnements IoT contraints en ressources.

## 🏆 Résultats clés

Configuration optimale : **Kwak Top-K (k\* = 0,07) + Random Forest**

| Indicateur | Résultat |
|---|---|
| **Accuracy** | **99,72 %** |
| **F1 macro** | **99,49 %** |
| **Sparsité** | **93,48 %** (8 features actives sur 46) |
| **Réduction de la RAM vs PCA classique** | **×632** (2,9 Mo contre 1 830 Mo) |
| **Temps de transformation** | 0,0012 s |

La supériorité du Random Forest sur les quatre autres classifieurs est **statistiquement significative** (test de Wilcoxon, p < 0,05).

## 🧪 Variantes proposées

| Variante | Principe | Paramètre optimal |
|---|---|---|
| **Soft Thresholding** | Seuillage doux des composantes pour induire la parcimonie | λ\* = 0,01 |
| **Top-K** | Conservation des K poids les plus importants, les autres sont annulés | k\* = 0,07 |
| **ADMM** | Variante de parcimonie inspirée de la méthode ADMM | λ\* = 0,01 |

Elles sont comparées à **PCA classique**, **Incremental PCA** et **Kwak L1 Standard** (six variantes au total), avec cinq classifieurs : **KNN, Random Forest, XGBoost, Decision Tree et SVM**.

## 📊 Dataset

- **CICIoT2023** (Canadian Institute for Cybersecurity, Université du Nouveau-Brunswick) : https://www.unb.ca/cic/datasets/iotdataset-2023.html
- Sous-ensemble utilisé : les **20 premiers fichiers CSV** (sur 169), soit **4 723 822 échantillons** et **46 caractéristiques**, sans valeur manquante.
- **34 classes** : 33 types d'attaques répartis en 7 catégories (DDoS, DoS, Mirai, Recon, Spoofing, Web, Brute Force) + trafic bénin (2,4 % seulement, d'où le choix du **F1 macro**).
- ⚠️ Le dataset n'est **pas inclus** dans ce dépôt (taille trop importante). Télécharge-le depuis le lien ci-dessus.

## 🔬 Méthodologie

1. **Prétraitement** : vérification de la qualité des données, encodage binaire des labels (bénin / attaque), normalisation.
2. **Protocole anti-fuite de données** : échantillonnage sans recouvrement entre entraînement et test.
3. **Grid search** des paramètres de sparsité de chaque variante (critère : F1 macro).
4. **Six expériences par classifieur** : meilleure variante PCA, nombre de composantes d, hyperparamètres du classifieur, taille d'entraînement, normalisateur (et métrique de distance pour KNN).
5. **Comparaison finale** des 5 modèles, puis **validation statistique** (test de Wilcoxon).
6. **Benchmark** du temps d'exécution et de la mémoire, **visualisation 3D** et comparaison **avec / sans réduction de dimension**.

Chaque configuration est évaluée sur **10 itérations** (seeds 100 à 109) avec partitionnement stratifié. Le jeu de test contient 5 000 échantillons bénins et 1 000 attaques.

## 📈 Résultats détaillés

### Classement final des classifieurs (Kwak Top-K, k = 0,07)

| Rang | Modèle | Scaler | d\* | F1 macro | Accuracy | Précision | Rappel |
|:---:|---|---|:---:|:---:|:---:|:---:|:---:|
| 🥇 | **Random Forest** | MinMaxScaler | 3 | **0,9949** | **0,9972** | 0,9971 | 0,9927 |
| 2 | SVM | StandardScaler | 5 | 0,9939 | 0,9966 | 0,9972 | 0,9907 |
| 3 | KNN | MinMaxScaler | 5 | 0,9936 | 0,9965 | 0,9977 | 0,9897 |
| 4 | XGBoost | MinMaxScaler | 3 | 0,9930 | 0,9962 | 0,9968 | 0,9894 |
| 5 | Decision Tree | MaxAbsScaler | 2 | 0,9884 | 0,9936 | 0,9937 | 0,9832 |

### Validation statistique (Wilcoxon, α = 0,05)

| Comparaison | p-value | Conclusion |
|---|:---:|---|
| RF vs KNN | 0,0098 | Significatif |
| RF vs SVM | 0,0195 | Significatif |
| RF vs XGBoost | 0,0020 | Significatif |
| RF vs Decision Tree | 0,0020 | Significatif |

### Benchmark mémoire et temps (d = 3, N = 5 000)

| Variante | Temps fit (s) | Temps transform (s) | RAM pic (Mo) |
|---|:---:|:---:|:---:|
| Classical PCA | 0,0027 | 0,0136 | 1 830,188 |
| Incremental PCA | 0,1153 | 0,0014 | 1,443 |
| Kwak L1 (Standard) | 0,1065 | 0,0020 | 3,043 |
| Kwak + Soft Thresholding | 0,1316 | 0,0010 | 3,043 |
| **Kwak + Top-K** | **0,0361** | 0,0012 | 2,895 |
| Kwak + ADMM | 0,1208 | 0,0010 | 3,045 |

### Apport de la réduction de dimension (F1 macro)

| Modèle | Sans PCA | Avec Top-K | ΔF1 |
|---|:---:|:---:|:---:|
| KNN | 0,9941 | 0,9944 | +0,0003 |
| SVM | 0,9922 | 0,9942 | +0,0019 |
| **Random Forest** | 0,9927 | 0,9959 | **+0,0031** |
| XGBoost | 0,9942 | 0,9941 | −0,0001 |
| Decision Tree | 0,9929 | 0,9877 | −0,0052 |

### Les 8 features sélectionnées par Top-K

`TCP` · `ICMP` · `syn_flag_number` · `syn_count` · `rst_flag_number` · `fin_flag_number` · `UDP` · `psh_flag_number`

Ces variables décrivent le comportement réseau de bas niveau (drapeaux TCP et type de protocole), particulièrement discriminantes pour les attaques SYN flood, scan de ports et DoS. La sélection est **automatique et interprétable**.

## ⚙️ Environnement expérimental

| Élément | Détail |
|---|---|
| Processeur | Intel Core (Kaby Lake), 4 cœurs / 8 threads |
| Mémoire vive | 7,9 Go |
| GPU | Non utilisé (calcul CPU uniquement) |
| Système | Windows 10 |
| Python | 3.13.5 (Jupyter Notebook) |

Bibliothèques : `numpy 2.1.3` · `pandas 2.2.3` · `scikit-learn 1.6.1` · `xgboost 3.2.0` · `scipy 1.15.3` · `matplotlib 3.10.0`

Le pipeline s'exécute entièrement sur du matériel grand public, sans GPU.

## 📁 Contenu du dépôt

| Fichier | Description |
|---|---|
| `sparse_pca_l1_iot_intrusion_detection.ipynb` | Notebook Jupyter : prétraitement, variantes Sparse PCA-L1, grid search, classification, évaluation et visualisations |
| `.gitignore` | Fichiers ignorés par Git |

## 🚀 Installation et exécution

```bash
git clone https://github.com/MERIEM9994/sparse-pca-l1-iot-intrusion-detection.git
cd sparse-pca-l1-iot-intrusion-detection
pip install numpy pandas scikit-learn xgboost scipy matplotlib jupyter
jupyter notebook
```

1. Télécharge les fichiers CSV de CICIoT2023 et place-les dans un dossier `data/`.
2. Ouvre le notebook et ajuste le chemin des données si nécessaire.
3. Exécute les cellules dans l'ordre. Les graines aléatoires sont fixées pour garantir la reproductibilité.

## ⚠️ Limites

- Classification **binaire** (bénin vs attaque) : une extension multi-classes reste à évaluer.
- **Dataset unique** (CICIoT2023) : une validation sur NSL-KDD, UNSW-NB15 ou N-BaIoT permettrait de généraliser.
- Tailles d'entraînement limitées (jusqu'à 6 000 échantillons bénins sur 4,7 millions).
- Test de Wilcoxon conduit sur 10 itérations (effectif minimal).

## 🔭 Perspectives

- Sparse PCA-L1 **adaptative** pour des flux de données non stationnaires.
- Intégration dans un cadre d'**apprentissage fédéré** pour la détection d'intrusions distribuée.
- Détection d'attaques **zero-day** par apprentissage semi-supervisé (one-class).
- Analyse théorique de la convergence et des garanties de généralisation de Kwak Top-K.

## 📚 Référence principale

N. Kwak, « Principal Component Analysis Based on L1-Norm Maximization », *IEEE Transactions on Pattern Analysis and Machine Intelligence*, 2008.

## 👩‍💻 Auteure et encadrement

**Meriem Mahfoud**, Ingénieur Informatique Junior, diplômée du Master DevOps & Cloud Computing
Encadrant : Pr. Elkhadir Zyad · Soutenance : 11 juillet 2026

[![GitHub](https://img.shields.io/badge/GitHub-MERIEM9994-181717?logo=github)](https://github.com/MERIEM9994)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Profil-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/meriem-mahfoud-26609a327)
