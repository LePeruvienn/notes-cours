# 

## Vecteurs propres et valeurs propres

### Direction et importances

la disgalisatio de la matrice de corréaltion $R$ fournit des couples $(\lambda_k, u_k)$

$R U_k = \lambda_k$


Le vecteur popre répond à la question : dans quelle direction projeter ?

La valeur propre répond ç la question : combien d'inertie cette direction conserve-t-elle ?

> **REMARQUE** Les vecteurs propres sont des vecteurs unitaires, car on as déjà centrée et réduit. La longueur ne donne pas d'importance.


#### Exercice

Pour

$$
R = \begin{pmatrix}
1 & 0.6 \\
0.6 & 1
\end{pmatrix}
$$

1. Résoudre $det(R - \lambda I)$ = 0

$$
B = R - \lambda I = 
\begin{pmatrix}
1 - \lambda & 0.6 \\
0.6 & 1 - \lambda
\end{pmatrix}
$$

Ensuite on calcul de déterminant

$$
det(B) = (1 - \lambda)^2 - 0.6^2 \\
= 1 - 2\lambda + \lambda^2 - 0.36 \\
= \lambda^2 + 2\lambda - 0.64
$$

Ensuite on résoud l'éaquation du second degré :

$$
\Delta = b^2 - 4ac = 4 - 4 \times 1\times -0,64 = 1,44
$$

On calcul les deux solution

$$
\lambda_1 = \frac{- b - \sqrt{\Delta}}{2a} = 0,4 \\
\lambda_2 = \frac{- b + \sqrt{\Delta}}{2a} = 1,6
$$

2. Trouver lesdeux vecteurs propres unitaires

Il faut faire : *arthur le gros raciste*

$$
(R - \lambda I) \times u = 0 
$$

Ce qui donne

$$
\begin{pmatrix}
1 - \lambda & 0.6 \\
0.6 & 1 - \lambda
\end{pmatrix} \times 
\begin{pmatrix}
x \\ y
\end{pmatrix} = 0
$$

Avec $\lambda_1 = 0,4$


$$
\begin{pmatrix}
-0.6 & 0.6 \\
0.6 & -0.6
\end{pmatrix} \times 
\begin{pmatrix}
x \\ y
\end{pmatrix} = 0
$$

On résout alors le système


$$
\begin{equation}
\begin{cases}
- 0.6x + 0.6y  = 0 \\
0.6x - 0.6y  = 0 \\
\end{cases}
\end{equation} \
\Leftrightarrow

\begin{equation}
\begin{cases}
- x + y  = 0 \\
x - y  = 0 \\
\end{cases}
\end{equation} \ 
\Leftrightarrow \ x = y
$$

Donc $u = \begin{pmatrix} x \\ x \end{pmatrix}$

Comme les valeurs doivent etre un vecteur unitaire, il faut que $||u|| = 1$.

Donc il faut que $x^2 + y^2 = 1$

$$
\begin{equation}
\begin{cases}
x = y \\
x^2 + y^2 = 1
\end{cases}
\end{equation} \ 
\Leftrightarrow \
\begin{equation}
\begin{cases}
x = y \\
2x^2 = y
\end{cases}
\end{equation} \ 
\Leftrightarrow \
\begin{equation}
\begin{cases}
x = y \\
x = \pm \frac{1}{\sqrt{2}}
\end{cases}
\end{equation} \ 
$$

On peut alors en déduire les deux vecteurs propres :

Par rapport à $\lambda = 1.6$

$$
u_1 = 
\begin{pmatrix}
\frac{1}{\sqrt{2}} \\
\frac{1}{\sqrt{2}} \\
\end{pmatrix}
$$

Par rapport à $\lambda = 0.4$

$$
u_2 = 
\begin{pmatrix}
\frac{1}{\sqrt{2}} \\
-\frac{1}{\sqrt{2}} \\
\end{pmatrix}
$$

Ensuite on peut calculer l'intertie total

### Décomposition de l'intertie

L'ACP contruit $p$ axes orthogonaux associées aux valerus propres $\lambda_1 \geq \lambda_2 \geq \dots \lambda_i$.

On peut calculer l'intertie total $I_g = \sum \lambda_i$, qui permet d'nsuite calculer le poid de chaque axes avec $\lambda / I_g$.

### Les nouveaux scores

En fait la maintenant on veut créer un noveau repère par rapport aux axes qui sont ici nos vecteurs propres (ici $u_1$ et $u_2$)

On peut consituer une matrice $Q$ qui coprend tout nos vecteurs propres.

$$
Q = [ u_1, u_1, \dots , u_i ]
$$

On as aussi notre matrice $Z$ qui est comme expliqué précedamment, la matrice qui représente tout notre jeu de données centrée et réduit.

Avec $C = ZQ$ qui est notre matrice score

Et $\Lambda = \frac{1}{n} C^TC$ qui est notre matrice diagonales des lambdas


On peut calculer $R$ notre matrice de corrélation :

$$
R = Q \Lambda Q^T
$$

Ensuite dans la matrice $C$ on as pour chaque **ligne** les coordonées de nos point par rapport à nos axes des vecteurs propres $u_i$.


```py
lam, Q = np.linalg.eigh(R) # 
order = np.argsort(lam[::-1])
lam, Q = lamdas[order], Q[:, order]
C = Z @ Q

ratio = lam / lam.sum()

print(lam.round(3))
print(ratio.round(3))
print(C.round(3))

assert np.allclose(C.T @ C / n, np.diag(lam))
```

### En patrique : reconstruire avec un seul axe

```python
Q1 = Q[:, :1]
Z_rec = C[:, :1]@ Q1.T
X_rec = Z_rec * s + X.mean(axis=0)
loss = np.sum((Z - Z_rec)**2) / n
print(loss) # 0.4
print(X_rec.round(2))
```

$$
Z_{(k)} = C
$$

## Questions

1. Pourquoi centrer avant de calculer une ACP ?

Afin de rapporcher toutes les valeurs du barycentre.

2. Quel est l'interêt de réduire les variables ?

On veut mettre toutes les valeurs de notre jeu de données à la même echelle !

3. Que représente une valeur propres ?

Elle représetnte l'inertie conservé après la projection.

4. Si les valeurs poreps sont $1.6$ et $0.4$, quelle inertie reste inexpliquée après la projection sur le premier axes?

La valeur la plus petite est la valeur inexpliqué. Ici elle représnte $20%$ des valeurs.


