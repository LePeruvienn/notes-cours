# TD6

## Exercice 1.


$$
f(x_1, x_2, x_3) = \frac{1}{2}x^2 - x_1 x_2 
+ x^2_2 + x_2 x_3 + x^2_3 - x_1 - 2x_2 - x_2
$$

On sait que la forme quatratique peut s'écrire

$$
f(x) = \frac{1}{2} \langle Ax, x \rangle + \langle B, x \rangle
$$

Ou aussi avec ... $- \langle B, x \rangle$

> **RAPPEL** : $\langle A, B \rangle$ est une **multiplication matriciel** ou ici aussi un **produit matrice-vecteur ou vecteur-vecteur**.


Avec $A$ une matrice symétrique et $B$ un vectuer de $R^n$

Ensuite on veut constuire notre matrice $A$, pour cela on fait :
- On met dans la diagonale, dans l'odre tout les coéffcient carré  (on oublie pas de factorisé par $1/2$ !)
- Pour ceux qui se multiplie entre eux, on peut leurs coéfficient irectement
- Pour le reste on les mettera dans la matrice $B$.

Pour cette exmemple on as :

$$
f(x_1, x_2, x_3) = \frac{1}{2}x^2 - x_1 x_2 
+ x^2_2 + x_2 x_3 + x^2_3 - x_1 - 2x_2 - x_3
$$

On commence par la matrice $A$ :

On factorise les carré par $1/2$, ce qui nous donne :

$$
\frac{1}{2} (x_1^2 + 2x_2^2 + 2x_3^2)
$$

Ensuite on place les milleu dans leurs diagonale:
- à $A_{1,1}$ on place alors le coéfficient de $x_1^2$ qui est $1$.
- à $A_{2,2}$ on place alors le coéfficient de $x_2^2$ qui est $2$.
- à $A_{3,3}$ on place alors le coéfficient de $x_3^2$ qui est $2$.

Ensuite on place les autres éléments, pour toutes valeurs qui se multiplie entre elle ($x_i \times x_j$ avec $i \ne j$), on place leurs coéfficient au coordonnée $i,j$ et $j,i$.

On applique alors ça à notre fonction :
- En $A_{1,2}$ et $A_{2,1}$ le coéfficient de $-x_1 x_2$ qui est $-1$
- En $A_{2,3}$ et $A_{3,2}$ le coéfficient de $x_2 x_3$ qui est $1$
- Pour le reste si on met à $0$.

Résultat de notre matrice $A$ :

$$
A = 
\begin{pmatrix}
1 & -1 & 0 \\
-1 & 2 & 1 \\
0 & 1 & 2
\end{pmatrix}
$$

Ensuite on veut construire notre vecteur $B$, qui est juste un vecteur qui représente les coéfficent de $x_1$, $x_2$ et $x_3$ :

$$
B = 
\begin{pmatrix}
x_1 \\ x_2 \\ x_3
\end{pmatrix}
$$

Dans notre cas ça on as :

$$
B = 
\begin{pmatrix}
-1 \\ -2 \\ -1
\end{pmatrix}
$$

Souvent on va sortir le $-1$ et écrire :

$$
B = \begin{pmatrix}
1 \\ 2 \\ 1
\end{pmatrix}
$$

Comme ça on écrit à la fin

$$
f(x) = \frac{1}{2} \langle Ax, x \rangle - \langle B, x \rangle
$$

Ici on sort le $-$ !

On peut écrire alors finalement :

$$
f(x) = \frac{1}{2}
\langle
\begin{pmatrix}
1 & -1 & 0 \\
-1 & 2 & 1 \\
0 & 1 & 2
\end{pmatrix}
,
\begin{pmatrix}
x_1 \\ x_2 \\ x_3
\end{pmatrix}
\rangle
- \langle
\begin{pmatrix}
1 \\ 2 \\ 1
\end{pmatrix},
\begin{pmatrix}
x_1 \\ x_2 \\ x_3
\end{pmatrix}
\rangle
$$

qui est équivalent à : 


$$
f(x) = \frac{1}{2} \langle Ax, x \rangle - \langle B, x \rangle
$$
