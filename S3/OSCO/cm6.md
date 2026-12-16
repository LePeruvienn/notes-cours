# Optimisation Quatratique

Soit le problème d'otpilisation quatratique (POQ) suivant :

$$
{min}_{x \in R^n} \ q(x), \ \ q(x) = \frac{1}{2}<Ax, x> + <B,x>
$$

> Note: on peut écrire aussi avec $- <B, x>$, mais c'est juste pour enlever le signe souvent

- $A$ est une amtrice de taille $n \times n$  sumétrique et semi-défini positive.
- $B$ est un vecteur de $R^n$.

On peut aussi &écrire la fonction quatratique $q$ de cette façon :


$$
q(x) = \frac{1}{2} \sum^n_{i = 1} a_{i,i} x_i^2 
+ \frac{1}{2} \sum_{i \ne j} a_{i,j} x_i x_j
+ \sum^n_{i = 1} b_i x_i
$$

### Solution générale

On as $A$ qui **est symétrique et définis positive**, donc la fonction $q$ **est strictement convexe**.

En effet, la matrice héssione $\nabla^2 q$ de $q$ s'écrit :

$$
\nabla q(x) = A \succ 0
$$

- pour tout $x$ dans $R^n$

Le POQ (2) adment alors une unique solution.

Dans ce cas la donction nécessaire et sfficant d'optimisation s'écrit : $x^*$ est une solution de POQ (2) si et seulement si :

$$
q(x^*) = Ax^* - B = 0 \Leftrightarrow x^* =A^{-1} B.
$$

**INFO** : Souvent on résout le système $Ax^* = B$ en informatique car inversé une matrice coute chère !

> **RAPPEL** : POQ signifie : **P**robléme d'**O**ptimisation **Q**uadratique).


### Exemple 1 : choix doptimiat d'une gare 

On as $\psi(g_1, g_2) = \frac{1}{N} \sum (x_1 - g1)^2 + (x_2 - g_2)^2$

### Exemple 2 : régréssion linéaire

On veut par exemple vérifier si la consommation en carburant d'un véhicule sur $n$ période de donnée en un fonction linéaire des distance parcouru sur la même période.

- ON considère de trouver une mode régréssion sumple : $(y_i- ax_i - b)^2
$

$$
M(a, b) = \sum^n_{i= 1} \epsilon^2_i
= \sum^n_{i= 1}(y_i- ax_i - b)^2
$$

Ce qui revient à trouver $(\bar a, \bar b)$ tel que :

$$
M(\bar a, \bar b) = min_{(a,b) \in R^2} \ \ M(a, b)
$$


On cherche à écrire la fontion $M$ sous forme quadratique 

$$
M(a, b) = \sum^n_{i= 1}(y_i- ax_i - b)^2 \\
= \sum^n_{i= 1}(y_i^2 - 2y_i (ax_i + b) + x_i^2 a^2 + b^2 + 2 ax_i b
$$

Posons

$$
\alpha = 
\begin{pmatrix} a \\ b \end{pmatrix} \ \ 
B = 
2 \begin{pmatrix}
\sum
\end{pmatrix} \ \ 
$$

...

En gros à chaque fois on met sous forme quadratique. Puis on résout

### Exercices

#### Exemple 1.

Mettre les fonctions $q$ suivantes osus la formes quadratique

$$
q(x) = \frac{1}{2} \langle Ax,x \rangle - \langle B, x \rangle
$$

Puis montrez que le problème d'optimisation

$$
min_{x \in R^n} \ q(x)
$$

adment une unique solution et explicté cette solution.

1. $q(x) = x_1^2 - x_1 x_2 + \frac{3}{2}x_2^2 - x_1 + 2x_2$

On cacul la matrice $A$ :

$$
A = 
\begin{pmatrix}
2 & -1 \\
-1 & 0
\end{pmatrix}
$$

Puis le vecteur $B$ :

$$
B = 
\begin{pmatrix}
1 \\ -2
\end{pmatrix}
$$

Pour 

$$
q(x) = \frac{1}{2} \langle Ax,x \rangle - \langle B, x \rangle
$$

On sait que $\nabla^2 q(x) = A$

On veut prouver que la fonction admet un minium.

On calcul tout les déterminant de $A$ :
- $A^{(1)}$ = 2
- $A^{(2)}$ = 6 - 1 = 5

Ils sont tous supérieur à zéro donc $A \succ 0$.
- Donc elle est strictement convexe,
- Donc elle adment une unique solution !

On as alosr :

$\nabla q(x) = Ax^* - B \Leftrightarrow x^* = A^{-1} B$

On calcul $A^{-1}$

$$
A^{-1} = \frac{1}{det(A)} \times 
\begin{pmatrix}
3 & 1 \\
1 & 2
\end{pmatrix} 
= \frac{1}{5}
\begin{pmatrix}
3 & 1 \\
1 & 2
\end{pmatrix}
$$

> **NOTE** Avec $A$ une matrice de taille $2 \times 2$
>$$
> A = \begin{pmatrix}
> a & b \\ c & d
> \end{pmatrix}
>$$
> Son inverse vaut :
> $$
> A^{-1} = \begin{pmatrix}
> d & -c \\ -b & a
> \end{pmatrix}
> $$


Ce qui nous donne

$$
x^* = A^{-1} B = \frac{1}{5}
\begin{pmatrix}
1 \\ -3
\end{pmatrix}
$$

3. $q(x) = x_1^2 + 3x_3 - 2x_1 x_2 + 2x_2 x_3 + \frac{3}{2}x_2^2 + x_3^2 - 5x_1 + x_2$

On factorise les puissance avec $1/2$ :

$$
\frac{1}{2} (2x_1^2 + 3x_2^2 + 2x_3^2)
$$

On détermine alors notre matrice $A$ :

$$
A =
\begin{pmatrix}
2 & -2 & 0 \\
-2 & 3 & 2 \\
0 & 2 & 2
\end{pmatrix}
$$

Puis notre matrice $B$ :

$$
B =
\begin{pmatrix}
5 \\ -1 \\ -3
\end{pmatrix}
$$

Pour 

$$
q(x) = \frac{1}{2} \langle Ax,x \rangle - \langle B, x \rangle
$$

Ensuite on veut trouver le minium local, d'abord on vérifie qu'il existe bien un :

On regarde si la matrice est semi défini positive :
- $det(A^{(1)}) = 2$
- $det(A^{(2)}) = 6 - 4 = 2$
- $det(A^{(3)}) = 2 \times (6 - 4) + 2 \times (-4 - 0) = 4 - 8 = -4$

Elle est pas semi-défini-positive, donc pas de min !

## Projet

C'est de faire ça mais en code !

## Notes de bas de page

Par fois on écris $||x||_2$ au lieu de $||x||$ avec : 

$$
|| x ||_2= \sqrt{x_1^2 + x_2^2} = (x_1^2 + x_2^2)^{1/2}
$$

Car on pourrais voiloir écrire avec une autres puissance que 2.

$$
||x||_p = (x_1^p + x_2^p)^{1/p}
$$


