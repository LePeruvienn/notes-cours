# Test structure du logiciel

## Selection / coverage

Le **coverage criteria** ou "*critère de couverture*", est le pourcentage du total du code du logiciel parcouru par les tests.

Il faut que ne tests parcours tout le plus de parcours possible de notre logiciel pour assurer une bonne fiabilité.

## Test structurel

**Code Smells**, des mauvais pratique qui montre qui peuvent rendre le code mauvais :
- God class : classe qui fait tout
- On ignore les valeurs retourners
- Variable définit quo'on utilise plus

Esuite ça rend souvent le code moins maintenable.

## Graphe de flot de donnée / data flow graph (DFG)

- Une variable est définie dans une instruction si la valeur de la variable est modifé (affcetaion, décalration, read)

- Une variable est dite utilisé ou référencer si la valeur de la variable est utilisée

- Si la variable utilisée est utilisé dans le mrédicat d'ne instruction if-ten(else)

```c
while (i < n) // in
{
    s = s + i;
    i = i = 1;
}

foo(s);
```
