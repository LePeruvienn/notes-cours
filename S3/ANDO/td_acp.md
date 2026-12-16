# TD ACP

## Exercice 1

On considère dans l’espace $\mathbb{R^4}$ muni de la métrique euclidienne usuelle les six points suivants :

Soit X la matrice de taille 6 × 4 dont les lignes contiennent les composantes de ces 6 points de R4.

$$
X_1 = \begin{pmatrix} 1 \\ 1 \\ 1 \\ 1 \end{pmatrix} ; \ 
X_2 = \begin{pmatrix} 1 \\ 1 \\ 0 \\ 0 \end{pmatrix} ; \ 
X_3 = \begin{pmatrix} 0 \\ 0 \\ -1 \\ -1 \end{pmatrix} ; \ 
X_4 = \begin{pmatrix} -1 \\ -1 \\ -1 \\ -1 \end{pmatrix} ; \
X_5 = \begin{pmatrix} -1 \\ -1 \\ 0 \\ 0 \end{pmatrix} ; \ 
X_6 = \begin{pmatrix} 0 \\ 0 \\ 1 \\ 1 \end{pmatrix}
$$

Soit $X$ la matrice de taille $6 × 4$ dont les lignes contiennent les composantes de ces 6 points de $\mathbb{R^4}$.

$$
X = \begin{pmatrix}
1 & 1 & 1 & 1 \\
1 & 1 & 0 & 0 \\
0 & 0 & -1 & -1 \\
-1 & -1 & -1 & -1 \\
-1 & -1 & 0 & 0 \\
0 & 0 & 1 & 1
\end{pmatrix}
$$

##### 1.  Déterminer le point de gravité de $X$ et la matrice de covariance $Σ$ de $X$.

Le barycentre $g$ est le vecteur : $(\bar x_1, \bar x_2, \bar x_3, \bar x_4)$

- $\bar x_1 = \frac{1}{4}(1 + 1 + 0 - 1 + 1 - 1) = 0$

- $\bar x_2 = \frac{1}{4}(1 + 1 + 0 - 1 + 1 - 1) = 0$

- $\bar x_3 = \frac{1}{4}(1 + 0 - 1 -1 + 0 + 1) = 0$

- $\bar x_4 = \frac{1}{4}(1 + 0 - 1 + -1 + 0 + 1) = 0$

Le barycentre vaut alors :

$$
g = \begin{pmatrix}
0 \\ 0 \\ 0 \\ 0
\end{pmatrix}
$$

Ensuite on veut calculer la matrice de covariance, elle se calcul comme ceci :

$$
\Sigma = \frac{1}{n} \tilde{X}^T \tilde{X}
$$

Avec $\tilde{X}$ la matrice $X$ centrée.

On centre $X$ :

$$
\tilde{X} = X - 1_4 g^T = X
$$

$X$ est déjà centrée donc on peut noté $\tilde{X} = X$.

On calcul ensuite la matrice de covariance $\Sigma$ :


$$
\Sigma = \frac{1}{6}

\begin{pmatrix}
1 & 1 & 0 & -1 & -1 & 0 \\
1 & 1 & 0 & -1 & -1 & 0 \\
1 & 0 & -1 & -1 & 0 & 1 \\
1 & 0 & -1 & -1 & 0 & 1 \\
\end{pmatrix} \times 

\begin{pmatrix}
1 & 1 & 1 & 1 \\
1 & 1 & 0 & 0 \\
0 & 0 & -1 & -1 \\
-1 & -1 & -1 & -1 \\
-1 & -1 & 0 & 0 \\
0 & 0 & 1 & 1
\end{pmatrix} = \frac{1}{6}
\begin{pmatrix}
4 & 4 & 2 & 2 \\
4 & 4 & 2 & 2 \\
2 & 2 & 4 & 4 \\
2 & 2 & 4 & 4
\end{pmatrix}
$$

##### 2. Calculer le rang de $Σ$ et en déduire que $λ = 0$ est valeur propre double de $Σ$. Donner la signification géométrique de cette valeur propre.

> **NOTE** : Le rang d'une matrice est le nombre de ligne qui ne sont pas à zéro de son inverse

On calcul le rang $\Sigma$

$$
rg 
\begin{pmatrix}
4 & 4 & 2 & 2 \\
4 & 4 & 2 & 2 \\
2 & 2 & 4 & 4 \\
2 & 2 & 4 & 4
\end{pmatrix} 

\Leftrightarrow
\begin{pmatrix}
4 & 4 & 2 & 2 \\
4 & 4 & 2 & 2 \\
0 & 0 & 3 & 3 \\
0 & 0 & 3 & 3
\end{pmatrix} \\ \ \\ 

\Leftrightarrow
\begin{pmatrix}
4 & 4 & 0 & 0 \\
4 & 4 & 0 & 0 \\
0 & 0 & 3 & 3 \\
0 & 0 & 3 & 3
\end{pmatrix} \Leftrightarrow

\begin{pmatrix}
4 & 4 & 0 & 0 \\
0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 \\
0 & 0 & 3 & 3
\end{pmatrix} \\ \ \\ 

\Leftrightarrow
\begin{pmatrix}
4 & 4 & 0 & 0 \\
0 & 0 & 3 & 3 \\
0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 \\
\end{pmatrix} 
$$

On as seulement de 2 ligne indépendante donc le rang est de 2.

On remarque aussi qu'on as deux ligne à $0$, on peut en déduire qu'on aura alors deux $\lambda$ à $0$.


##### 3. Montrer que $λ = 2/3$ est valeur propre de $Σ$. En déduire la dernière valeur propre de $Σ$.


Pour vérifier que $\lambda = 2/3$ est une valeur propre il faut vérifier qui 

$$
det(\Sigma - \lambda I_4) = 0
$$

On remplace alors $\lambda = 2/3$,

On as 

$$
\Sigma - \frac{2}{3} I_4= 
\frac{1}{6}
\begin{pmatrix}
4 & 4 & 2 & 2 \\
4 & 4 & 2 & 2 \\
2 & 2 & 4 & 4 \\
2 & 2 & 4 & 4
\end{pmatrix} -
\begin{pmatrix}
-2/3 & 0 & 0 & 0 \\
0 & -2/3 & 0 & 0 \\
0 & 0 & -2/3 & 0 \\
0 & 0 & 0 & -2/3
\end{pmatrix} 

\\ \ \\

= \begin{pmatrix}
2/3 & 2/3 & 1/2 & 1/2 \\
2/3 & 2/3 & 1/2 & 1/2 \\
1/2 & 1/2 & 2/3 & 2/3 \\
1/2 & 1/2 & 2/3 & 2/3
\end{pmatrix} -
\begin{pmatrix}
-2/3 & 0 & 0 & 0 \\
0 & -2/3 & 0 & 0 \\
0 & 0 & -2/3 & 0 \\
0 & 0 & 0 & -2/3
\end{pmatrix}

\\ \ \\

= \begin{pmatrix}
0 & 2/3 & 1/3 & 1/3 \\
2/3 & 0 & 1/3 & 1/3 \\
1/3 & 1/3 & 0 & 2/3 \\
1/3 & 1/3 & 2/3 & 0
\end{pmatrix}
= \frac{1}{3} \begin{pmatrix}
0 & 2 & 1 & 1 \\
2 & 0 & 1 & 1 \\
1 & 1 & 0 & 2 \\
1 & 1 & 2 & 0
\end{pmatrix}
$$

On remarque que $\Sigma - \frac{2}{3} I_4$ à une diagonale en $0$ donc alors sont déterminant vaut $0$ !

Donc $2/3$ est bien une valeur propre de $\Sigma$.


Ensuite on veut déterminé la dernière valeurs propre de $\Sigma$,

On sait que la trace de $\Sigma$ vaut la somme des lambdas.

$$
Tr(\Sigma) = \lambda_1 + \lambda_2 + \lambda_3 + \lambda_4
$$

> **NOTE**: La trace d'une matrice est la somme de toutes sa diagonale.

On la cacul depuis $\Sigma$

$$
Tr(\Sigma) = \frac{2}{3} + \frac{2}{3} + \frac{2}{3} + \frac{2}{3} = \frac{8}{3}
$$

On en déduit alors le dernier lambdas :
- $\lambda_1 = 0$
- $\lambda_2 = 0$
- $\lambda_3 = 2/3$
- $\lambda_4 = 2$

##### 4. Déterminer des vecteurs propres orthonormés $u_1$ et $u_2$ associés aux valeurs propres de $Σ$ différentes de 0.

On sait que $(\Sigma - \lambda I_4) \times u_1 = 0$

Avec $\lambda = 2/3$, cela nous donne :

$$
\frac{1}{3} \begin{pmatrix}
0 & 2 & 1 & 1 \\
2 & 0 & 1 & 1 \\
1 & 1 & 0 & 2 \\
1 & 1 & 2 & 0
\end{pmatrix}
\times 
\begin{pmatrix}
x \\ y \\ z \\ w
\end{pmatrix}
= 0
$$

On résout alors le système

$$
\begin{cases}
\frac{1}{3}(2y + z + w) = 0 \\
\frac{1}{3}(2x + z + w) = 0 \\
\frac{1}{3}(x + y + 2w) = 0 \\
\frac{1}{3}(x + y + 2z) = 0
\end{cases}
\Leftrightarrow
\begin{cases}
2y + z + w = 0 \\
2x + z + w = 0 \\
x + y + 2w = 0 \\
x + y + 2z = 0
\end{cases}

\\ \ \\ 

\Leftrightarrow
\begin{cases}
2y + z + w = 0 \\
2x + z + w = 0 \\
x + y + 2w = 0 \\
x + y + 2z = 0
\end{cases}
\Leftrightarrow
\begin{cases}
y = -\frac{1}{2}(z + w) \\
x = -\frac{1}{2}(z + w) \Leftrightarrow x= y \\
w = -\frac{1}{2}(x + y) \\
z = -\frac{1}{2}(x + y) \Leftrightarrow w = z
\end{cases}
$$

On en déduit que 

$$
\begin{cases}
y = -z \\
x = -z \\
z = -x \\
w = -x \\
\end{cases}
\Leftrightarrow
\begin{cases}
y = -z \\
x = -z \\
z = z \\
w = z \\
\end{cases}
$$

On as alors $u_1$

$$
u_1 =
\begin{pmatrix}
-1 \\ -1 \\ 1 \\ 1
\end{pmatrix}
$$

On enchaine avec $u_2$ avec $\lambda = 2$

On calcul 

$$
\Sigma - \lambda I_4 = 
\frac{1}{3} \begin{pmatrix}
4 & 4 & 2 & 2 \\
4 & 4 & 2 & 2 \\
2 & 2 & 4 & 4 \\
2 & 2 & 4 & 4
\end{pmatrix} -
\begin{pmatrix}
2 & 0 & 0 & 0 \\
0 & 2 & 0 & 0 \\
0 & 0 & 2 & 0 \\
0 & 0 & 0 & 2
\end{pmatrix} 

\\ \ \\ 

\Leftrightarrow
\frac{1}{6} \begin{pmatrix}
4 & 4 & 2 & 2 \\
4 & 4 & 2 & 2 \\
2 & 2 & 4 & 4 \\
2 & 2 & 4 & 4
\end{pmatrix} -
\frac{1}{6} \begin{pmatrix}
12 & 0 & 0 & 0 \\
0 & 12 & 0 & 0 \\
0 & 0 & 12 & 0 \\
0 & 0 & 0 & 12
\end{pmatrix} =

\frac{1}{6} \begin{pmatrix}
-8 & 4 & 2 & 2 \\
4 & -8 & 2 & 2 \\
2 & 2 & -8 & 4 \\
2 & 2 & 4 & -8
\end{pmatrix}

\\ \ \\

\Leftrightarrow
\frac{1}{3} \begin{pmatrix}
-4 & 2 & 1 & 1 \\
2 & -4 & 1 & 1 \\
1 & 1 & -4 & 2 \\
1 & 1 & 2 & -4
\end{pmatrix}
$$

On veut alors ensuite résoudre le système avec $\lambda = 2$ :

$$
\frac{1}{3} \begin{pmatrix}
-4 & 2 & 1 & 1 \\
2 & -4 & 1 & 1 \\
1 & 1 & -4 & 2 \\
1 & 1 & 2 & -4
\end{pmatrix}
\times 
\begin{pmatrix}
x \\ y \\ z \\ w
\end{pmatrix}
= 0
$$

On pose ce système :

$$
\begin{cases}
\frac{1}{3}(-4x + 2y + 1z + 1w) = 0 \\
\frac{1}{3}(2x -4y + 1z + 1w) = 0 \\
\frac{1}{3}(1x + 1y - 4z + 2w) = 0 \\
\frac{1}{3}(1x + 1y + 2z - 4w) = 0
\end{cases}
\Leftrightarrow
\begin{cases}
-4x + 2y + z + w = 0 \\
2x -4y + z + w = 0 \\
x + y -4z + 2w = 0 \\
x + y + 2z - 4w = 0
\end{cases}

\\ \ \\

\begin{cases}
4x = 2y + z + w \\
4y = 2x + z + w \\
4z = x + y + 2w \\
4w = x + y + 2z \\
\end{cases}
\Leftrightarrow \dots
$$
