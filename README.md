#  Détection Multimodale de Pathologies Thoraciques (MIMIC-CXR)

Ce projet implémente deux architectures d’apprentissage profond pour la **classification multi-label de pathologies thoraciques** à partir de données **multimodales** :  
- **Radiographies thoraciques (images)**  
- **Rapports cliniques associés (texte)**  

L’originalité de l’approche repose sur la **fusion image–texte**, permettant d’améliorer la précision diagnostique par rapport aux méthodes unimodales.

---

## 📌 Aperçu du Projet

Le projet compare deux stratégies d’intégration multimodale pour prédire **5 classes cliniques** :

- *No Finding*
- *Cardiomegaly*
- *Lung Lesion*
- *Pleural Effusion*
- *Support Devices*

### 🔹 Méthodes étudiées
- **Baseline** : ResNet-18 + Bio_ClinicalBERT (Fusion statique)
- **Modèle avancé** : ConvNeXt-Tiny + BioBERT + Cross-Attention (Fusion dynamique)

---

## 🏗️ Architectures des Modèles

### 1️⃣ ResNet-18 Multimodal (Late Fusion)
Le modèle extrait :
- des **caractéristiques visuelles** à l’aide d’un **ResNet-18**
- des **caractéristiques textuelles** à l’aide de **Bio_ClinicalBERT**

Les deux représentations sont **concaténées** avant d’être transmises à un classifieur **MLP** pour la prédiction finale.

---

### 2️⃣ ConvNeXt-Tiny avec Cross-Attention (Fusion guidée par le texte)
Cette architecture introduit un mécanisme de **Cross-Attention**, où le texte clinique guide l’analyse visuelle.

- ConvNeXt-Tiny exploite des noyaux de convolution **7×7**, améliorant la capture des détails spatiaux
- L’attention permet de focaliser l’analyse sur les régions pertinentes de l’image, en fonction du contexte clinique

---

## 📊 Résultats et Comparaison

| Métrique | ResNet-18 (Baseline) | ConvNeXt-Tiny (Avancé) |
|--------|---------------------|----------------------|
| F1-score (Micro) | 0.9177 | **0.92+** |
| Type de fusion | Concaténation (statique) | Cross-Attention (dynamique) |
| Backbone vision | ResNet-18 | ConvNeXt-Tiny |
| Backbone texte | Bio_ClinicalBERT | BioBERT |

### 🔎 Analyse des performances
- **ResNet-18** :  
  - Très robuste sur les classes fréquentes (ex. *Support Devices*)
- **ConvNeXt-Tiny** :  
  - Meilleure détection des lésions subtiles (ex. nodules pulmonaires)
  - Sensibilité clinique accrue grâce à l’attention guidée par le texte

---
### Analyse Qualitative

Le projet inclut une étude de cas clinique portant sur l’asymétrie hilaire.
Alors que le modèle ResNet-18 peut ignorer un nodule discret, le modèle ConvNeXt-Tiny exploite le rapport clinique pour orienter son attention vers la région suspecte, améliorant ainsi la sensibilité diagnostique.

###✍️ Auteurs

Hasna Boucetta Nora
Département des Systèmes d’Information et de l’Ingénierie Big Data
ENSA
