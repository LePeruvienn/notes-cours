## Rentabilité

### 0) Le Flux Net de Trésorerie

FNT c'est le **F**lux de **N**ette de **T**résorerrie.

Il représente l'argent qui reste en trésorerie à la fin de l'année.

> [!NOTE] L'année 0 est tojour sconsidérer avec un chiffre d'affaire de zéro car on viens d'investir l'argent.

**Le FNT actualisé** :
C'est le FNT mais moins les intérêt des emprunt et l'inflation actuelle.

Pour le calculer souvent on fait avec $F_i$ le FNT à l'année $i$, et $A_i$ le FNT acutalisé à l'année $i$.

$$
A_{i} = F_i \times (1 + ta)^{-i}
$$

$t$a est le taux d'actualisation donnée par la banque (généralement donnée dans le sujet du TD).


### 1) La Valeur actuelle nette (VAN)

La VAN est la somme des FNTS actualisés.

Un projet est positif si sa VAN est positive.

Le **VAN** c'est la somme de tout les FNT actualisé.

### 2) Délai de récupération du délai investi (DRCI)



### 3) L'indice de profitabilité (IP)

C'est ce que rapporte 1€ investi. Il doit être superieur à 1 pour qu'un projet soit rentable.

Calcul :
> IP = (VAN / Coût de l'investissement) + 1

*ou*

> IP Somme des FNT actualisés (sans le cout de l'invetissement) / Cout de l'investissement

*Les deux formules sont équivalente*

Projet est rentable si `IP > 1`.

### 4) Le taux de rentabiité interne (TRI) ou (TIR)

C'est le taux d'actualisation $i$, qui est le résultat de l'équation :

$$
F_0(1+i)^{0} + F_1(1 + i)^{-1} + F_2(1+i)^{-2} + \dots
+ F_n(1+i)^{-n} = 0
$$

Pour la résolution de l'équation, on précède par tâtonnement afin d'obtenir deux VAN (une positive, une autre négative).

CE qui correspond à deux taux d'actualisation ui encadrent celui qui annule la VAN qu'on recherche.

On peut ensuite faire une interpolation linéaire pour toruver le taux d'actualisation recherché.

En fait le but est de trouver le pourcentage maximum de taux d'acutalisé qu'on doit avoir pour être rentable.

Pour résumer :
- On possède notre FNT, le FNT acutalisé est X% du FNT.
- Le but est de trouver quelle est le X% qui nous met en déficit.
- De cette façon on peut déterminé le taux d'intérêt maximal qu'on peut prendre.



