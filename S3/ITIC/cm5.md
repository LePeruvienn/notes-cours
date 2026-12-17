# Maven et JUnit

## 1. Qu'est ce que l'automatisation

C'est le fait d'écrire des script, souvent pour effectuer des actions de manière automatique.

Par exemple ça peut être faire des script de tests lorsqu'on lance des tests de manière non automatique.


## 2. Construction de logiciel avec Maven

C'est un **build systeme** Java.

## 3. JUinit

On va utiliser la version 5 de JUinit;.

Il existe aussi pour d'autres languages (C, C++, PHP, JS)

JUinit offre :
- créer un test (assertions)
- gérer des suites de tests
- facilité leurs éxécutions, ...

**Limites**
- Création manuelle des tests
- Pas de détections des script de tests devenus sémantiquement incorrect (en gros si on modif la codebase ça s'update pas tout seul logique)
- Rejeu total, pas de minimisation des tests à rejouer

> [!NOTE]
> **Ne pas tester plusieurrs méthode dans un même test** : JUinit s'arrête à la première erreur !

**Classe de tests JUinit**

Une classe de test (avec une série de test définit classiquement
- Des méthodes annoté `@Test`
- Une méthode servant à l'initialisation des testts `@BeforeAll` (une seul fois au début de tout les test).
- Une méthode éxuter avant chaque test `@BeforeEach`
- Une méthode à exécuter à la fin de chaque test `@AfterEach`
- Une méthode à exécuter à la fin de l'exécution complète des tests `@AfterAll` (à la fin une seul fois)

**Fonction Assertions**
- `assertEquals` comparation par valeur
- `assertSame` comparation par référence
- `assertNotNull`
- `assertFail`
- `assertThrows`




