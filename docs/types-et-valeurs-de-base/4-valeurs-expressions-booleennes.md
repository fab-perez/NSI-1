# Valeurs, opérateurs et expressions booléennes

## Valeurs booléennes

!!! abstract "Cours"

!!! abstract "Cours" 
    Un **booléen** (du nom du mathématicien britannique George Boole), est une donnée qui ne peut prendre que deux valeurs :

    - **faux**, ou **`False`** en Python, noté aussi **0**
    - **vrai**, ou **`True`** en Python, noté aussi **1**


Ces valeurs sont à la base de toute la logique informatique et du fonctionnement des circuits électroniques. Un bit est la plus petite unité d'information et peut représenter une valeur booléenne.

En Python, ces deux valeurs s'écrivent `False` et `True` (avec une majuscule et sans guillemets). Elles sont du type `bool` :

```python
>>> type(True)
<class 'bool'>
```

En logique, on notera les opérateurs en majuscules (AND, OR, etc.). En Python, ils s'écrivent obligatoirement en minuscules (`and`, `or`, etc.).



## Opérateurs booléens

### NOT

!!! abstract "Cours" 
    L'opérateur **NOT**, « non » en français, inverse une valeur booléenne. 

    Table de vérité :

    | A | NOT A |
    |---|-------|
    | 0 | 1     |
    | 1 | 0     |

En Python, NOT s'écrit en minuscule `not` :

```python
>>> not True
False
>>> not False
True

```

### AND

!!! abstract "Cours" 
    L'opérateur **AND**, « et » en français,  est vrai (égal à 1) uniquement si **toutes** les valeurs sont vraies (ou égales à 1).

    Table de vérité :

    | A | B | A AND B |
    |---|---|---------|
    | 0 | 0 | 0       |
    | 0 | 1 | 0       |
    | 1 | 0 | 0       |
    | 1 | 1 | 1       |


En Python, AND s'écrit en minuscule `and` :

```python
>>> True and True
True
>>> True and False
False
>>> False and False
False


```

### OR


!!! abstract "Cours" 
    L'opérateur **OR**, « ou » en français,  est vrai (égal à 1) si **au moins une** des valeurs est vraie (ou égales à 1).

    Table de vérité :

    | A | B | A OR B |
    |---|---|--------|
    | 0 | 0 | 0      |
    | 0 | 1 | 1      |
    | 1 | 0 | 1      |
    | 1 | 1 | 1      |

En Python, OR s'écrit en minuscule `or` :

```python
>>> True or False
True
>>> False or False
False
>>> True or True
True
```


### XOR

!!! abstract "Cours" 
    L'opérateur **XOR** (*eXclusive OR*), « OU exclusif » en français,  est vrai (égal à 1) uniquement si les deux valeurs sont **différentes**.

    Table de vérité :

    | A | B | A XOR B |
    |---|---|---------|
    | 0 | 0 | 0       |
    | 0 | 1 | 1       |
    | 1 | 0 | 1       |
    | 1 | 1 | 0       |


En Python, il n'existe pas de mot-clé xor (contrairement à and, or, not), mais on l'obtient avec l'opérateur `^` :



```python
>>> True ^ False
True
>>> True ^ True
False
```


## Expressions booléennes

!!! abstract "Cours" 
    Une **expression booléenne** est une combinaison de valeurs et d'opérateurs booléens.

Prenons l'exemple de l'expression : (A AND B) OR (NOT C).

Si A = 1, B = 0 et C = 1, alors :

- A AND B = 1 AND 0 = 0
- NOT C = NOT 1 = 0
- (A AND B) OR (NOT C) = 0 OR 0 = 0

!!! question "Exercice corrigé" 

    Que vaut l'expression NOT (A OR B) AND C si A = 0, B = 1, C = 1 ?

??? Success "Réponse"

    - A OR B = 0 OR 1 = 1
    - NOT (A OR B) = NOT 1 = 0
    - NOT (A OR B) AND C = 0 AND 1 = 0


### Table de vérité d'une expression

Pour dresser la table de vérité d'une expression, on liste toutes les combinaisons possibles des variables d'entrée et on calcule le résultat.

Prenons l'exemple de l'expression booléenne A AND (B OR C). On commence par lister toutes les combinaisons possibles de A, B et C (2³ = 8 lignes), on calcule les expressions intermédiaires (B OR C), puis le résultat final :

| A | B | C | B OR C | A AND (B OR C) |
|---|---|---|--------|----------------|
| 0 | 0 | 0 | 0      | 0              |
| 0 | 0 | 1 | 1      | 0              |
| 0 | 1 | 0 | 1      | 0              |
| 0 | 1 | 1 | 1      | 0              |
| 1 | 0 | 0 | 0      | 0              |
| 1 | 0 | 1 | 1      | 1              |
| 1 | 1 | 0 | 1      | 1              |
| 1 | 1 | 1 | 1      | 1              |



### Application : l'addition binaire

L'addition binaire utilise directement les opérateurs booléens XOR et AND. 

En effet, pour additionner deux bits A et B :

- **Somme (S)** = A XOR B
- **Retenue (C<sub>out</sub>)** = A AND B

**Table de vérité :**

| A | B | Somme (S) | Retenue (C<sub>out</sub>) |
|---|---|-----------|-------------|
| 0 | 0 | 0         | 0           |
| 0 | 1 | 1         | 0           |
| 1 | 0 | 1         | 0           |
| 1 | 1 | 0         | 1           |

On peut obtenir un additionneur complet, avec une retenue entrante (C<sub>in</sub>), en utilisant les expressions suivantes :

- **Somme (S)** = A XOR B XOR C<sub>in</sub>
- **Retenue (C<sub>out</sub>)** = (A AND B) OR (C<sub>in</sub> AND (A XOR B))

Par exemple, calculons avec la retenue l'addition: 1 + 1 + 1 (A = B = C<sub>in</sub> = 1) :

- S = 1 XOR 1 XOR 1 = 0 XOR 1 = 1
- C<sub>out</sub> = (1 AND 1) OR (1 AND 0) = 1 OR 0 = 1
- Résultat : 11 en binaire (3 en décimal) 


### Lois de Morgan

Augustus De Morgan (1806-1871) est un mathématicien britannique, contemporain de George Boole. Ses deux lois relient les opérateurs et, ou et non. Elles permettent de transformer ou de simplifier une expression booléenne.

!!! abstract "Cours" 
    Loi 1 : la négation d'un ET est le OU des négations : 	NOT (A AND B) est équivalent à (NOT A) OR (NOT B)

    Loi 2 : la négation d'un OU est le ET des négations : 	NOT (A OR B) est équivalent à  (NOT A) AND (NOT B)

Autrement dit, quand on « fait entrer » le `not` dans la parenthèse, on inverse chaque terme et on change l'opérateur.

Exemples : 

- Loi 1 : Il fallait apprendre la leçon (A) ET faire les exercices (B) pour aujourd'hui, mais Bob ne l'a pas fait (NOT (A AND B)) <-> Bob n'a pas appris la leçon (NOT A) OU Bob n'a pas fait ses exercices (NOT B). 

Il faut avoir un billet (A) ET un passeport (B) pour prendre l'avion (A AND B) ->  si on n'a pas de billet (NOT A) OU pas de passeport (NOT B), alors on ne peut pas prendre l'avion (NOT (A AND B)).

- Loi 2 : Il fallait faire l'exercice 1 (A) OU faire l'exercice 2 (B) pour aujourd'hui, mais Bob ne l'a pas fait (NOT (A OR B))  <-> Bob n'a pas fait l'exercice 1  (NOT A) ET Bob n'a pas fait l'exercice 2 (NOT B). 

On peut facilement démontrer ces deux lois par les tables de vérité :

Loi 1 :

| A	| B	| A AND B	| NOT (A AND B)	| NOT A	| NOT B	|(NOT A) OR (NOT B)|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|0 |0  |0  |1  |1  |1  |1  |
|0 |1  |0  |1  |1  |0  |1  |
|1 |0  |0  |1  |0  |1  |1  |
|1 |1  |1  |0  |0  |0  |0  |


Loi 2 :

| A	| B	| A OR B	| NOT (A OR B)	| NOT A	| NOT B	| (NOT A) AND (NOT B)|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|0 |0  |0  |1  |1  |1  |1  |
|0 |1  |1  |0  |1  |0  |0  |
|1 |0  |1  |0  |0  |1  |0  |
|1 |1  |1  |0  |0  |0  |0  |







### Priorités et caractère séquentiel des opérateurs

!!! abstract "Cours" 
    En Python, les opérateurs logiques `not`, `and` et `or` s'exécutent par ordre de priorité :

    1. `not`
    2. `and`
    3. `or`

Cela signifie que :

- `not` s’applique avant `and`, et
- `and` s’évalue avant `or`.

Exemple :
``` py
>>> True or False and False
True
```
Ici, Python calcule d’abord `False and False`, c'est `False`, puis `True or False`, c'est donc `True`.

Pour éviter les erreurs et améliorer la lisibilité du code on utilise des parenthèses : `True or (False and False)`.


!!! question "Exercice corrigé" 
    En Python, que renvoie l'expression suivante ?
    ``` py
    >>> not True or False
    ```

??? Success "Réponse"
    `not True` est `False`, puis `False or False` renvoie `False`
    donc `not True or False` est `False`






!!! abstract "Cours" 

    En Python, les opérateurs `and` et `or` ont un **comportement séquentiel** : ils évaluent les expressions de gauche à droite et **s'arrêtent** dès que le résultat est déterminé. L'évaluation est dite « paresseuse » (*lazy evaluation*).

Prenons l'exemple de ce programme :

```python
x = 0
if x != 0 and 10/x > 2:  
    print("Condition vraie")
```

Si Python évaluait `10/x`, cela provoquerait une division par zéro. Mais comme `x != 0` est faux, l'expression `10/x > 2` n'est jamais évaluée et le programme ne lève pas d'erreur.

De la même façon, voyons le programme suivant :

```python
age = 25
if age > 18 or verifier_base_donnees():   # fonction fictive verifier_base_donnees
    print("Accès autorisé")
```

Si la première condition est `True`, la seconde n'est pas évaluée et la fonction `verifier_base_donnees()` n'est pas appelée.

L'évaluation paresseuse est particulièrement utile pour optimiser les performances d'un programme et éviter certaines erreurs (division par zéro, accès à des valeurs non définies).

Prenons un exemple qui montre l'importance de l'ordre des conditions :

```python

def fonction_lente():
    print("Fonction appelée")
    return True

# Version 1 : fonction appelée
resultat = fonction_lente() and True

# Version 2 : fonction appelée
resultat = True and fonction_lente()

# Version 3 : fonction NON appelée
resultat = False and fonction_lente()
```

À noter : l'évaluation séquentielle des opérations booléennes en programmation est une différence importante avec les circuits électroniques étudiés dans le chapitre « Transistors et circuits logiques » dans lesquels toutes les entrées sont évaluées simultanément.



