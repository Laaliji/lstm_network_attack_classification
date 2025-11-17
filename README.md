# Classification d'Attaques Réseau avec LSTM

## Description

Ce projet implémente un système de classification d'attaques réseau utilisant un réseau de neurones LSTM (Long Short-Term Memory). Il s'agit d'un livrable pour un examen de Data Mining qui analyse et classifie différents types d'attaques réseau à partir du dataset NF-UQ-NIDS-V2.

**Auteur:** Zakariae LAALIJI

## Objectif

Le projet vise à détecter et classifier automatiquement différents types d'attaques réseau en analysant les caractéristiques des flux réseau. Chaque connexion réseau est décrite par plusieurs features et étiquetée selon qu'elle soit bénigne ou corresponde à un type d'attaque spécifique.

## Dataset

- **Source:** NF-UQ-NIDS-V2 (version sans exploit)
- **Format:** Excel (.xlsx)
- **Contenu:** Flux réseau avec 43 caractéristiques
- **Labels:**
  - `Label`: Binaire (0=bénin, 1=attaque)
  - `Attack`: Type d'attaque spécifique (ransomware, reconnaissance, etc.)

## Structure du Projet

```
├── data/
│   └── datasetwithoutexploit.xlsx    # Dataset principal
├── notebook/
│   └── LSTM_Network_Attack_Classification.ipynb    # Notebook d'analyse et modélisation
└── README.md                         # Documentation du projet
```

## Méthodologie

### 1. Analyse Exploratoire des Données

- Chargement et exploration du dataset
- Analyse statistique descriptive
- Visualisation de la distribution des classes
- Identification des patterns dans les données

### 2. Prétraitement des Données

- Normalisation des features numériques
- Encodage des variables catégorielles
- Gestion des valeurs manquantes
- Division train/test

### 3. Modélisation LSTM

- Architecture de réseau LSTM pour la classification séquentielle
- Optimisation des hyperparamètres
- Techniques de régularisation (Dropout)
- Early Stopping pour éviter le surapprentissage

### 4. Évaluation

- Métriques de performance (accuracy, precision, recall, F1-score)
- Matrice de confusion
- Courbes ROC et AUC
- Analyse des résultats par type d'attaque

## Technologies Utilisées

- **Python 3.x**
- **TensorFlow/Keras** - Pour l'implémentation du modèle LSTM
- **Pandas** - Manipulation des données
- **NumPy** - Calculs numériques
- **Scikit-learn** - Prétraitement et métriques d'évaluation
- **Matplotlib/Seaborn** - Visualisation des données
- **Google Colab** - Environnement de développement

## Prérequis

```bash
pip install pandas numpy matplotlib seaborn scikit-learn tensorflow
```

## Utilisation

1. **Cloner le repository**

```bash
git clone https://github.com/Laaliji/lstm_network_attack_classification.git
cd lstm-network-attack-classification
```

2. **Ouvrir le notebook**

```bash
jupyter notebook notebook/LSTM_Network_Attack_Classification.ipynb
```

3. **Exécuter les cellules séquentiellement**
   - Charger les données depuis `data/datasetwithoutexploit.xlsx`
   - Suivre les étapes d'analyse et de modélisation
   - Évaluer les performances du modèle

## Résultats Attendus

Le modèle LSTM permet de:

- Classifier efficacement les flux réseau normaux vs malveillants
- Identifier les types spécifiques d'attaques (ransomware, reconnaissance, etc.)
- Fournir des métriques de performance détaillées
- Analyser les patterns temporels dans les données de trafic réseau

## Types d'Attaques Détectées

- **Ransomware** - Logiciels malveillants de chiffrement
- **Reconnaissance** - Activités de reconnaissance réseau
- **Autres types** - Selon la distribution dans le dataset

## Contributions

Ce projet fait partie d'un travail académique. Les contributions sont les bienvenues pour:

- Améliorer l'architecture du modèle
- Optimiser les performances
- Ajouter de nouvelles métriques d'évaluation
- Étendre l'analyse exploratoire

## Licence

Projet académique - Usage éducatif uniquement

_Note: Ce projet utilise Google Colab pour l'exécution. Assurez-vous d'avoir accès aux ressources GPU pour un entraînement optimal du modèle LSTM._
