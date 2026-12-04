# TD Mystère

## Exercice 6.

#### A) Déterminer les points critique de  $f(x, y) = x\times y \times e^{-\pi (x^2 + y^2)}$


On veut déterminé d'abord sont vecteur gradient $\nabla f(x,y)$.

$$
\nabla f(x,y) = 
\begin{pmatrix}
\frac{\partial f(x,y)}{\partial x} \\
\frac{\partial f(x,y)}{\partial y} \\
\end{pmatrix}

=

\begin{pmatrix}

y \times e^{-\pi x^2 - \pi y^2} 
-2 \pi x^2y \times e^{-\pi x^2 - \pi y^2}  \\

x \times e^{-\pi x^2 - \pi y^2}
-2 \pi xy^2 \times e^{-\pi x^2 - \pi y^2}
\end{pmatrix}

\\
\nabla f(x,y) = 

\begin{pmatrix}
e^{-\pi x^2 - \pi y^2} \times (x - 2 \pi x^2 y) \\
e^{-\pi x^2 - \pi y^2} \times (x - 2 \pi x y^2)
\end{pmatrix}
$$

Ensuite on faut trouver une solution ou $\nabla f(x,y) = 0$

$$
\nabla f(x,y) = 

\begin{pmatrix}
e^{-\pi x^2 - \pi y^2} \times (x - 2 \pi x^2 y) = 0\\
e^{-\pi x^2 - \pi y^2} \times (x - 2 \pi x y^2) = 0
\end{pmatrix}
$$

On peut séparer l'équation en :
- $e^{-\pi x^2 - \pi y^2} = 0$ ou
- $(x - 2 \pi x y^2)$ et $(x - 2 \pi x^2 y) = 0$

Il faut trouver du coup les points critique comme ça, puis il faut 

Puis ensuite on peut continuer en calculant la matrice héssienne

$$
\nabla^2 f(x,y) = 
\begin{pmatrix}
\frac{\partial^2 f(x,y)}{\partial^2 xx} &
\frac{\partial^2 f(x,y)}{\partial^2 xy} \\

\frac{\partial^2 f(x,y)}{\partial^2 yx} &
\frac{\partial^2 f(x,y)}{\partial^2 yy} \\
\end{pmatrix} =

\\
\begin{pmatrix}
-\pi 2x \times e^{(-\pi x^2 - \pi y^2)} \times (x - 2 \pi x^2y)  + &
\end{pmatrix}
$$

Pasons $A = \nabla^2 f(x,y)$ :

- $A^{(1)} = 2 + e^{x+y} \ , \ det(A^{[1]} > 0)$
- $A^{(2)} = (2+e^{x+y})^2 - e^{2(x+y)} \ , \ det(A^{[2]} > 0)$

On as alosr $A = A^{(2)} > 0$ donc f est convexe ! 


