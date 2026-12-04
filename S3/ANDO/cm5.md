# Analyse en composante principales (ACP)

Analyse multivariée des variables quantitatives


## Analuse des données

### Objectif et méthodes

Le but est de synthéstiser et de structurer les informations extraites des données.

Il ya généralement plusieurs méthodes

**Classification** (Clustering) :
- Résumer les individus
- $n$ individus $\rightarrow K$ groupes
- Regrouper les individus présentant des caractéristiques similaire

**Méthodes factorielles** :
- Réduire les dimensions
- $p$ variables $\rightarrow q$ composante
- Résumer les variables initialise par un nombre réduire de composante

Principales méthodes factorielles :
- **ACP** : variables quantiatives (seulement!!!)
- **AFC** : Deux variable qualitatives
- **ACM** : Plusieurs variables qualitatives

### Problèmes

Imaginons qu'on as un jeux de données quantiatifs avec beaucoup de variables et beaucoup de données.

**Ça devient alors très difficile de visualiser les données avec des avec toutes les variables !** dimension trop grande (trop de variables).

> **Le but est alors de réduire les dimension de ces données** !

### L'idée géométrique

**Choisir une bonne projection** :  \
L'idée est de faire une régrésionn linéaire pour avoir une fonction affinne qui suis un peu près la tendance de la courbe.


**Produit saclaire** (*dot product*) :
$$
\langle x, y \rangle = x^Ty = \sum x_i y_j
$$

**Norme** :
$$
|| x || = \sqrt{x^Tx}
$$

**Distance** :
$$
d(x,y) = || x - y ||
$$

**Déterminé l'angle** :
$$
cos(\theta) = \frac{x^T y}{||x|| \times ||y||}
$$

## Projection orthogonal

Pour un axe dirgé par un vecteur unitaire $u$ :

On as

$$
c = x \ , \ h = cu \ , \ x = h + (x - h)
$$

Ce qui nous donne

$$
u^T (x - h) = 0
$$

Et par pythagore : $||x||^2 = ||h||^2 + ||x - h||^2$

- $||h_i||^2$ : par conservé par la projection
- $||z_i - h_i||^2$ : erreur quadratique de projection

> Le score $c$ est un scalaire, la projection $h$ est un vecteur.

### Exemple

Projeter $x = (3,4)^T$ sur $u = (1, 1)^T / \sqrt{2}$.

> alculer le score et l'érreur quadratique.

On as alors :

$$
u = \frac{1}{\sqrt{2}} \times 
\begin{pmatrix} 1 \\ 1 \end{pmatrix}
$$

Le score c'est $c$ : 

$$
c = x^T \cdot u =
(3, 4) \times \frac{1}{\sqrt{2}}
\begin{pmatrix} 1 \\ 1 \end{pmatrix} \\
= \frac{1}{\sqrt{2}}(3 \times 1 + 4 \times 1) =
\frac{7}{\sqrt{2}}
$$

Après ensuite on clacul $h$ pour avoir l'érreur quadratique

$$
h = c \cdot u = (\frac{7}{2}, \frac{7}{2})
$$

Et 

$$
|| x - h ||^2 = 0.5
$$

*J'ai pas eu le temps de noté tout dsl*

### Structure matriciel d'un tableau de données


On observe $n$ individus avec $p$ variables quantitatives.

**C'est comme si en fait on avais une matrice de taille $n \times p$ !**

Avec une valeur des données qui est la valeur $x_{ij}$ de la matrice.

En fait on as 

$$
X =  (x_{i,j} \in R^{n \times p

})
$$

Avec $X$ le jeu de donnée.

#### Deux espace de représetantion

**Espace des individus** :
- $x_i = (x_{i1}, \dot x_{ip})^T \in R^p$
- Une ligne du tableau rerpésente un indiviud décrit par $p$ variables.

**Espace des variables** :
- $x^{(j)} = (x_{1j}, \dot x_{nj})^T \in R^n$
- Une collone du tableau représetnte toute les valeurs qu'ont les individu pour une variable.

### Centrer les données

Le barycenre est $g = (\bar x_1, \dots , \bar x_p)$ avec $\bar x_j = \frac{1}{n} \sum_i x_{ij}$

On appellle $\tilde X$ nos donées centralisé

$$
\tilde X = X - 1_ng^T
$$

> Le centrage translate vers l'origine sans modifer les distance entre les individus

### Réduire : supprimer l'effet des unités

On peut réduire toutes nos valeurs pour réduire l'effet des unité 

*Par exemple des valeurs très grande avec en milimètre et d'autres plus petite en tonne.*

$$
z_{ij} = \frac{x_{ij} - \bar x_j}{s_j}
$$

Avec $s_j$ l'écart type de la colonne $j$.

**ACP centrée** (*on fait que centrée par réduire*) :  \
Covariane: utile si les echelles sont comparable et les variances ont un sens.

**ACP centrée-réduite** (*on centre et on réduit*) :  \
Corréaltion : utile lorsque les unités ou les amplitudes différent.

> **REMARQUE**: Une variable constante $(s_j = 0)$ doit $etre eclue des variables actives avant la réduction. Convesion en cours: division par $n$.


## Covaraince et corrélation

Calcul la matrice de corrélation

$$
\Sigma = \frac{1}{n} \tilde X^T \tilde X
$$

Ce qui nous donne

$$
\Sigma = 
\begin{pmatrix}
Var(X^{(1)}) & \dots & \dots  \\
\dots & Cov(X_i, X_j) & \dots \\
\dots & \dots & Var(X^p) \\
\end{pmatrix}
$$

En fait pour toutes les lignes $i,j$ On va calculer la covariance donc on fait faire pour toutes les valeurs : $Cov(X_i, X_j)$

Mais lorsque qu'on fait la convariance de la même varaible ça nous donne en fait la variance de celle ci :

Avec $i = j$

$$
Cov(X_i, X_j) = Var(X_i) = Var(X_j) 
$$

**CAR $i = j$ !!!**


### Exercice

Avec 

| Individus | $X_1$ | $X_2$ |
| --------- | ----- | ----- |
|    A      |   1   |   2   |
|    B      |   2   |   1   |
|    C      |   3   |   4   |
|    D      |   4   |   4   |


1. Calculer les deux variances avec le diviseur $n$.

$$
S^2_1 = Var(X_1) = (\frac{1}{n} \sum x_i^2) - \bar x^2 = 1.25
$$

Même chose pour $X_2$ (ils ont les même valeurs)

$$
S^2_2 = Var(X_2) = 1.25
$$

2. Calculer la covariance entre les variables

$$
Cov(X_1, X_2) = (\frac{1}{n} \sum x_i y_i) - \bar x \bar y = 0.75
$$

3. Construire $\Sigma$ puis $R$

$$
\Sigma = 
\begin{pmatrix}
1.25 & 0.75 \\
0.75 & 1.25
\end{pmatrix}
$$

et

$$
R = 
\begin{pmatrix}
1 & 0.6 \\
0.6 & 1
\end{pmatrix}
$$

Avec

$$
R_{i,j} = 
\frac{Cov(X_i, X_j)}
{S_1 \times S_2}
$$

> $S_x$ c'est l'écartype de $x$

### Vérifier la préparation des données en Python

```python
import numpy as np

# On veut mettre les données sous forme de matrice!
X = np.array([ [1, 2], [2, 1], [3, 4], [4, 3]])

n, p = X.shape

Xc = X - X.mean(axis=0) # On centralise X
s = X.std(axis=0, ddof=0) # std c'est l'écart-type !
Z = Xc / s # Ici on réduit notre tableau centré

Sigma = Xc.T @ Xc / n # @ c'est une multiplication entre matrices
R = Z.T @ Z / n 

# Affichage des données
print(Sigma.round(2))
print(R.round(2))
```

> **REMARQUE** : `axis=0` signifie un calcul de conlonne par colonne. `ddof=0` conserve la convention (diviser par `n`!)


### Comprendre la notion d'inertie

L'intertie mesure la **dispersion global des individus** autour du carycentre $g$ du nuage.

> Plus les individus sont dispersés autour du barycentre, plus 'lintertie est grande. Si tout les individus sont identitique, l'inertie est nulle.

**Calcul de l'inertie totale** :

$$
I_g = \frac{1}{n} \sum^n_{i = 1} || x_i - g ||^2
$$

- $n$ : nombre d'invidus
- $g$ : barycentre du nuage
- $|| x_i - g ||^2$ : distance au carré

On peut aussi la calculer avec $I_g = tr(\Sigma)$
> $tr(A)$ c'est la somme de toutes les valeurs de la diagonale de la matrice $A$.

L'inertie totale génraélise la notion de variance à un ensemble de variance quantiatives.


