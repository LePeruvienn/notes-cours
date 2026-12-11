# Interpréter une ACP

## Combien d'axes conserver ?

Le but d'une ACP c'est toujours de diminué le nombre de degrées/d'axes d'un jeu de données.

Mais combien d'axes ont devrais conserver après la projection ?

Il ya différentes méthodes :

*Avec $\lambda_k$ la valeur propre de l'axe $k$ et avec $n$ le nombre d'invidu de notre jeu de donnée et $p$ le degré / nombre de propriété d'un individu.*

**Kaiser**
> $\lambda_k > 1$ pour une ACP sur les corrélations.
> On garde toutes les axes qui représente plus de 1 variables.

**Karlis-Saporta-Spinaki** :
> On garde tout les axes qui respecte : $\lambda_k > 1 + 2 \sqrt{(p - 1)/(n -p)}$. avec $n$ le nombre de ligne (données) et $p$ le nombre de propriété.

**Coude**
> On repère uen ruptude de pente du spectre. On trouve la valeur propre dans une coube valeur propre / nb axes, à quelle moment ça arrête de désecndre. On veut la valeur ou ça commence.

**Variance cumulée**
> Il faut que $T_q$ soit au dessus 70-80% on le garde
> $$
t_k = \frac{\lambda_k}{\sum_j \lambda_j}, \ \ 
T_q = \sum^q_{k = 1}t_k
$$

Tout ces tests sont des façon de faire on choisi en fonction de cequ'on veut et de à quoi ont as accès.


### Exercice

Pour le spectre $(2.5, 1.3, 0.6, 0.4, 0.2)$ et $n = 1$

**Kaiser** : On garde que $2,5$ et $1.3$.

**Karlis-Saporta-Spinaki** : 

**Seuil cummulé de 80%** : En gros il faut trier les valeur en décroissant, et ont additionne une par une, jusqu'a que la somme fasse 80% ou plus de la somme totale.

## Cosinus carrré : la fidélité de représentation

$$
cos^2(i,k) = \frac{c^2_{ik}}{|| z_i ||^2}, \ \
cos^2(i, \{1,2\}) = \frac{c^2_{i1} + c^2_{i2}}{||z_i||^2}
$$


- Proche de 1 : l'axe ou le plan restitue bien la position
- Proche de 0 : la position projetée est un peu informative
- Pour un indivdu au barycentre, le cosinus carré est indéfini.

**Le cosinus carré répond à la question** : Puis-je interpréter la position de cet individu ?

> Elle permet de savoir si un invidu est bien représenter par le plan de projection.

## Contribution : qui construit l'axe ?

Formule et propriété de la contribution :

$$
ctr_{ik} = \frac{c^2_{ik}}{n \lambda_k}, \ \ 
\sum_i ctr_{ik} = 1
$$

Contribution moyene : $1/n$ pour des poids égaux :
- Une forte (par rapport aux autres) contribution indique une influence sur l'axe.
- Un individue influent mérite un contrôle, par une supression automatique (On regarde la position, et regarde par rapport à d'autres axes).
- On peut comparer l'analyse avec et sans cet individu, ou leprojeter comme supplémentaire.

> [!NOTE] Contribution et qualité (positon) de représetnation réondent à deux questions différentes !


## L'aspec des variables : interpréter les axes

Pour les variables standardisées et les axes de variances positive : 

$$
r_{jk} = corr(Z_j, C_k) = \sqrt{\lambda_k}\times  u_{jk}
$$

Avec $r_{jk}$ qui sont les valeurs à $j,k$ de notre matrie corrélation $R$.

Et $u_{jk}$ la valeur dans la matrice des vecteurs propre $Q$.

Et $\lambda_k$ c'est la valeur propre.


## Cercle des corrélations : trois règles de lecture

- **Longueur** : fidélité sur le plan.
- **Direction** : signe de lisation avec l 'axe
- **Angle** : approximation de la corrélation entre deux variables bien représentées.

## Le faire en python

```py
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.datasets import load_wine
from sklearn.preprocessing import StandardScaler
from sklearn.decomposition import PCA

wine = load_wine(as_frame=True)
X = wine.data
labels = wine.target
Z = StandardScaler().fit_transform(X)
n, p = Z.shape
print(n, p)  # 178, 13
```

Merci à max le maxi goat 😎

## python variance cummulé

```py
pca = PCA().fit(Z)

C = pca.transform(Z)
Q = pca.components_.T
ratio = pca.examplained_varaince_ratio
lam = pca.examplained_variance_ * (n - 1) / n

# On print toutes les première valeurs des varianes et 
print(ratio[:4].round(3))
print(np.cumsum(ratio[:5]).round(3))
```

StandardScaler utilise $1/n$ PCA rapporte les variables avec $1/(n - 1)$
retrouve avec les formules du cours. Les ratios restents identique.

## python plan fatoriel des individus

```py
fig, ax = plt.subplots()
for g in np.unique(labels):
    mask = np.asarray(labels == g)
    ax.scatter(C[mask, 0], C[mask, 1]
               label=wine.target_names[g], alpha=.75)
    ax.hline(0, color='gray', lw=7)
    ax.vline(0, color='gray', lw=7)
    ax.set_xlabel(f"CP1 {(ratio[0]:.1%)}")
    ax.set_xlabel(f"CP2 {(ratio[1]:.1%)}")
    ax.legend(); plt.show()
```

## 

```py
L = Q * np.sqrt()
```

## La démarche ACP en sept étapes

1. Inspecter les données 
2. Centrer / réduire
3. Calculer $R$ ou $\Sigma$
4. Diagonaliser 
5. Chosir les axes (*Variance cummulative*)
6. Projeter et visualiser ($cos^2$)
7. Interpréter et nuancer

Une ACP n'est pas suelement une réduction numérique, c'est une démarche d'interprétation !


