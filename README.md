# Segmentation des Clients avec RFM et K-Means

## 📌 Description du Projet

Ce projet de Data Mining a pour objectif de segmenter les clients d’un commerce en ligne à l’aide de la méthode **RFM (Recency, Frequency, Monetary)** combinée à l’algorithme de clustering **K-Means**.

L’analyse permet d’identifier différents profils de clients selon leurs comportements d’achat afin d’améliorer les stratégies marketing et la fidélisation.

---

# 📂 Structure du Projet

```text
TPDATAMININGL2_RFM/
│
├── data/
│   ├── raw/
│   │    └── online_retail.csv
│   │
│   └── processed/
│        └── cleaned_online_retail.csv
│
├── notebook/
│    └── clustering_rfm.ipynb
│
├── requirements.txt
│
└── README.md
```

---

# 📊 Dataset Utilisé

Le dataset utilisé est le **Online Retail Dataset** provenant du dépôt UCI/Kaggle.

Il contient les transactions d’un commerce en ligne :

- identifiant des clients ;
- dates des achats ;
- quantités ;
- prix ;
- pays ;
- factures.

---

# 🎯 Objectifs du Projet

Les principales étapes réalisées sont :

- acquisition et chargement des données ;
- nettoyage des données ;
- suppression des valeurs incohérentes ;
- création de la variable `MontantTotal` ;
- transformation des données en modèle RFM ;
- normalisation des données ;
- application de K-Means ;
- analyse des clusters clients.

---

# 🛠️ Technologies Utilisées

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

# 📈 Méthodologie

## 1️⃣ Nettoyage des Données

- suppression des valeurs manquantes ;
- suppression des quantités négatives ;
- suppression des prix invalides.

---

## 2️⃣ Construction du Modèle RFM

Les variables RFM utilisées :

| Variable | Description |
|---|---|
| Recency | nombre de jours depuis le dernier achat |
| Frequency | fréquence des achats |
| Monetary | montant total dépensé |

---

## 3️⃣ Normalisation

Les données ont été standardisées avec :

```python
StandardScaler()
```

---

## 4️⃣ Clustering K-Means

L’algorithme K-Means a été utilisé pour segmenter les clients.

Le nombre optimal de clusters a été déterminé grâce à :

- la méthode du coude (Elbow Method) ;
- le score de silhouette.

---

# 📊 Résultats

Le modèle a permis d’identifier plusieurs groupes de clients :

- clients fidèles ;
- clients premium ;
- clients occasionnels ;
- clients inactifs ou à risque.

---

# 🚀 Exécution du Projet

## Installation des dépendances

```bash
pip install -r requirements.txt
```

---

## Lancement du Notebook

```bash
jupyter notebook
```

ou :

```bash
code .
```

---

# 📌 Auteur

Projet réalisé dans le cadre du module de Data Mining.

---

# ✅ Conclusion

La combinaison du modèle RFM et de l’algorithme K-Means constitue une méthode efficace pour analyser le comportement des clients et améliorer la prise de décision marketing.