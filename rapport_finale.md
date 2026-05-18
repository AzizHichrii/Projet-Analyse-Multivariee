# Rapport d'Analyse Multivariée
## Étude des Ménages en Tunisie

---

## Table des Matières
1. [Introduction](#introduction)
2. [Préparation et Description des Données](#données)
3. [Analyses Exploratoires](#exploratoire)
4. [Analyses de Régression](#régression)
5. [Modèles Non-Linéaires](#nonlineaire)
6. [Analyse en Composantes Principales](#acp)
7. [Analyse Factorielle des Correspondances](#afc)
8. [Conclusions](#conclusions)

---

## Introduction {#introduction}

Ce rapport présente une analyse multivariée complète des données relatives aux ménages tunisiens. L'objectif est d'explorer les relations entre les variables économiques et sociales, d'identifier les structures principales dans les données, et de développer des modèles prédictifs.

**Techniques d'analyse appliquées :**
- Analyse descriptive et exploratoire
- Régression linéaire simple et multiple
- Régression logistique
- Modèles non-linéaires
- Analyse en Composantes Principales (ACP)
- Analyse Factorielle des Correspondances (AFC)

---

## Préparation et Description des Données {#données}

### Chargement et Nettoyage

Les données ont été importées et pré-traitées comme suit :

**Traitement des valeurs manquantes :** Les valeurs manquantes dans les variables `epargne_mensuelle`, `depenses_sante` et `montant_credit` ont été remplacées par leurs médianes respectives.

**Factorisation des variables catégoriques :**
- `categorie_cse` : Les trois niveaux (Modeste, Intermédiaire, Aisé)
- `region` : Différentes régions tunisiennes
- `acces_internet` : Codée en facteur binaire (Non/Oui)

**Création de variables dérivées :**
- `non_modeste` : Variable binaire indiquant si le ménage n'appartient pas à la catégorie modeste
- Variables log-transformées pour les modèles non-linéaires
- Variables polynomiales pour les modèles quadratiques

### Variables Numériques Analysées

| Variable | Description |
|----------|-------------|
| `revenu_mensuel` | Revenu mensuel du ménage (DT) |
| `depenses_alim` | Dépenses alimentaires (DT) |
| `depenses_logement` | Dépenses de logement (DT) |
| `epargne_mensuelle` | Épargne mensuelle (DT) |
| `annees_education` | Années d'éducation du chef de ménage |
| `age_chef` | Âge du chef de ménage |
| `taille_menage` | Nombre de personnes dans le ménage |
| `conso_electricite` | Consommation électrique (kWh/mois) |
| `depenses_sante` | Dépenses de santé (DT) |
| `montant_credit` | Montant du crédit (DT) |

---

## Analyses Exploratoires {#exploratoire}

### Distribution du Revenu par Catégorie Socio-Économique

![Distribution du Revenu par Catégorie](dist_revenu.png)

La distribution du revenu mensuel montre une variation significative selon la catégorie socio-économique. Les ménages aisés présentent généralement des revenus plus élevés et plus concentrés, tandis que les ménages modestes ont une distribution plus dispersée.

### Matrice de Corrélation

![Matrice de Corrélation](corrplot.png)

La matrice de corrélation révèle les relations linéaires entre les variables numériques. On observe notamment :
- Une forte corrélation positive entre le revenu et les dépenses alimentaires
- Des corrélations modérées entre l'épargne et le revenu
- Des dépendances structurelles entre la taille du ménage et les dépenses

### Revenu par Région

![Revenu par Région](boxplot_region.png)

L'analyse régionale montre des variations importantes dans les niveaux de revenu selon les régions tunisiennes. Les régions côtières et proches des centres urbains tendent à avoir des revenus plus élevés.

---

## Analyses de Régression {#régression}

### Régression Simple : Dépenses Alimentaires ~ Revenu

![Régression Simple](reg_simple.png)

**Modèle :**
```
Dépenses Alimentaires = β₀ + β₁ × Revenu Mensuel + ε
```

**Résultats clés :**
- Coefficient de détermination : **R² = 0.9346**
- Cette relation très forte indique que le revenu explique plus de 93% de la variance des dépenses alimentaires
- La droite de régression est bien ajustée aux données observées

### Régression Multiple : Épargne Mensuelle

Un modèle complet a été développé pour prédire l'épargne mensuelle :

```
Épargne = β₀ + β₁×Revenu + β₂×Éducation + β₃×Âge + β₄×Taille + β₅×Électricité + β₆×Logement + ε
```

**Sélection du modèle :** Une procédure stepwise bidirectionnelle a été appliquée pour sélectionner les variables pertinentes.

**Résultats :**
- **R² ajusté = 0.765**
- Le modèle retenu explique environ 76.5% de la variance de l'épargne
- Les variables significatives ont été conservées selon le critère AIC

### Diagnostic des Résidus

![Diagnostic des Résidus](residus.png)

Les quatre graphiques de diagnostic montrent :
1. **Résidus vs Valeurs Ajustées** : Homoscédasticité approximativement respectée
2. **QQ-Plot** : Distribution approximativement normale
3. **Racine des Résidus Standardisés** : Absence de patterns évidents
4. **Résidus vs Levier** : Pas de points influents extrêmes

![QQ-Plot des Résidus](qqplot_residus.png)

Le QQ-Plot des résidus standardisés confirme une distribution approximativement normale, validant ainsi l'hypothèse fondamentale du modèle linéaire.

### Régression Logistique : Probabilité d'Être Non-Modeste

**Modèle :**
```
log(P(Non-Modeste) / (1 - P(Non-Modeste))) = β₀ + β₁×Revenu + β₂×Éducation + β₃×Taille
```

Prédicteurs : Revenu mensuel, Années d'éducation, Taille du ménage

La probabilité d'appartenir à une catégorie non-modeste augmente significativement avec le revenu et l'éducation.

---

## Modèles Non-Linéaires {#nonlineaire}

### Transformation Logarithmique

Un modèle log-log a été testé :
```
log(Épargne) = α + β × log(Revenu) + ε
```

Cette transformation permet d'interpréter β comme l'élasticité : une augmentation de 1% du revenu entraîne une augmentation de β% de l'épargne.

### Modèle Quadratique : Dépenses de Santé

![Modèle Quadratique](modele_nl.png)

**Modèle :**
```
Dépenses Santé = β₀ + β₁×Électricité + β₂×Électricité² + ε
```

Ce modèle capture la relation non-linéaire entre la consommation électrique et les dépenses de santé, suggérant un effet d'inflexion qui pourrait refléter des changements dans les habitudes de consommation énergétique.

---

## Analyse en Composantes Principales (ACP) {#acp}

L'ACP a été appliquée sur les 10 variables numériques standardisées pour identifier les structures principales et réduire la dimensionnalité.

### Scree Plot

![Scree Plot - ACP](scree_acp.png)

**Inertie expliquée :**
- **Dimension 1 (PC1) : 67.1%** des informations totales
- Les deux premières dimensions expliquent plus de 90% de la variance

### Cercle des Corrélations

![Cercle des Corrélations](cercle_cor.png)

Le cercle des corrélations montre les projections des variables sur les deux premiers axes principaux :
- Variables proches du centre : contributions faibles
- Variables en périphérie : contributions importantes aux axes principaux
- Variables proches les unes des autres : fortement corrélées
- Variables opposées : négativement corrélées

### Biplot ACP - Individus et Catégories

![Biplot ACP](biplot_acp.png)

Le biplot montre :
- La projection simultanée des variables (flèches) et des individus (points)
- Une séparation claire entre les trois catégories socio-économiques
- Les ellipses de confiance (90%) délimitent les régions principales pour chaque catégorie
- Les ménages aisés se distinguent fortement sur l'axe 1 (revenu et consommation)

### Contributions aux Dimensions

![Contributions Dimension 1](contrib_dim1.png)

Le graphique des contributions montre que :
- Le **revenu mensuel** est la variable contribuant le plus à la dimension 1
- Les **dépenses** (logement, alimentation) contribuent également significativement
- L'**épargne** explique une part importante de la variabilité

---

## Analyse Factorielle des Correspondances (AFC) {#afc}

L'AFC a été utilisée pour analyser les associations entre variables catégoriques.

### AFC 1 : Catégorie Socio-Économique × Région

![Biplot AFC - CSE × Région](biplot_afc.png)

Ce biplot AFC montre la distribution des catégories socio-économiques selon les régions. Les points-lignes et points-colonnes proches indiquent des associations fortes.

### AFC 2 : Catégorie Socio-Économique × Satisfaction

![Biplot AFC - CSE × Satisfaction](biplot_afc2.png)

**Tableau de contingence :**

|  | Très Insatisfait | Insatisfait | Neutre | Satisfait | Très Satisfait |
|---|:---:|:---:|:---:|:---:|:---:|
| **Modeste** | 43 | 43 | 28 | 0 | 0 |
| **Intermédiaire** | 0 | 25 | 53 | 32 | 0 |
| **Aisé** | 0 | 0 | 9 | 30 | 37 |

**Interprétation :**
- Les ménages modestes sont concentrés sur les niveaux d'insatisfaction
- Les ménages intermédiaires sont répartis entre neutre et satisfait
- Les ménages aisés se concentrent sur satisfait et très satisfait

**Valeurs propres AFC :**
- Dimension 1 : 73.54% de l'inertie
- Dimension 2 : 26.46% de l'inertie

Cette structure très claire indique une association très forte entre la catégorie socio-économique et le niveau de satisfaction.

---

## Résultats Synthétiques

### Indicateurs Clés

| Indicateur | Valeur |
|-----------|--------|
| R² Régression Simple | 0.9346 |
| R² Ajusté Régression Multiple | 0.765 |
| Inertie ACP (Dim 1) | 67.1% |
| Inertie AFC (Dim 1) | 73.54% |

---

## Conclusions {#conclusions}

### Principaux Résultats :

1. **Relation Revenu-Dépenses** : Une association très forte (R² = 0.9346) a été démontrée entre le revenu et les dépenses alimentaires, suggérant une dépendance structurelle.

2. **Épargne et Facteurs Socio-Démographiques** : Le modèle de régression multiple explique 76.5% de la variance de l'épargne, avec le revenu comme prédicteur dominant.

3. **Structure Multidimensionnelle** : L'ACP révèle que les données sont essentiellement unidimensionnelles selon un axe revenu/consommation (67.1% de variance sur PC1).

4. **Satisfaction Socio-Économique** : L'AFC montre une association très forte entre la catégorie socio-économique et le niveau de satisfaction, validant la définition de ces catégories.

5. **Non-Linéarités** : Des relations non-linéaires ont été identifiées, notamment dans l'interaction entre consommation électrique et dépenses de santé.

### Recommandations :

- Utiliser le modèle de régression simple pour la prédiction des dépenses alimentaires
- Considérer les segmentations par catégorie socio-économique dans les analyses futures
- Explorer davantage les déterminants régionaux des revenus
- Approfondir l'étude des relations non-linéaires

---

**Analyse réalisée avec R et RMarkdown**
