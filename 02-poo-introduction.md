[← Chapitre précédent](01-concepts-et-principes-de-programmation.md) · [Sommaire](Readme.md) · [Chapitre suivant →](03-poo-concepts-avances.md)

# 02 - Programmation orientée objet : les briques de base

## 0. Introduction

Une classe, un constructeur, des méthodes : trois mots suffisent à écrire votre
premier objet. Ce chapitre pose ces briques une par une, puis on les empile dans
un exercice de onze étapes. Les notions de la seconde moitié de l'exercice
(héritage, encapsulation, abstraction) sont détaillées au chapitre suivant :
faites les étapes 1 à 6 aujourd'hui, reprenez les étapes 7 à 11 après le
chapitre 03.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

Au programme :

- [I. De quoi parle-t-on ?](#02-i-de-quoi-parle-t-on)
- [II. Créer une classe](#02-ii-créer-une-classe)
- [III. Le constructeur](#02-iii-le-constructeur)
- [IV. Les méthodes](#02-iv-les-méthodes)
- [V. Les attributs de classe](#02-v-les-attributs-de-classe)
- [VI. Les méthodes statiques](#02-vi-les-méthodes-statiques)
- [VII. Les méthodes de classe](#02-vii-les-méthodes-de-classe)
- [VIII. Les méthodes magiques](#02-viii-les-méthodes-magiques)
- [IX. Mettre tout ça en pratique](#02-ix-mettre-tout-ça-en-pratique)

<a id="02-i-de-quoi-parle-t-on"></a>

## I. De quoi parle-t-on ?

La **POO** (programmation orientée objet) est un **paradigme** de programmation
consistant en une **abstraction** des éléments de notre programme en **objets**,
possédant des **propriétés** et des fonctions (appelées **méthodes** dans un contexte
POO).

Pour cela, nous créons des **classes**, qui serviront de **modèle** pour nos objets
qui, une fois **instanciés**, vont partager des propriétés et méthodes en commun.

Un objet est donc une **instance** d'une classe : la classe décrit, l'objet existe.

<a id="02-ii-créer-une-classe"></a>

## II. Créer une classe

Nous allons d'abord créer une classe simple, avec des propriétés prédéfinies, et
sans méthode.

```python
class User:
    nom = "Lama"
    prenom = "Serges"

print(User.prenom)  # L'opérateur . est l'opérateur d'appartenance
```

Le code ci-dessus affiche `Serges`. Remarquez qu'aucun objet n'a encore été créé :
`nom` et `prenom` appartiennent ici à la **classe** elle-même.

<a id="02-iii-le-constructeur"></a>

## III. Le constructeur

Le constructeur est la **méthode** qui sera **systématiquement appelée** lorsqu'on
**instanciera** une classe, c'est-à-dire qu'on créera un objet à partir d'une classe.
La classe sert ici de **patron** : elle propose un **squelette** qui sera **commun à
tous les objets issus de cette classe**.

```python
class User:
    def __init__(self, nom: str, prenom: str) -> None:
        self.nom = nom
        self.prenom = prenom

user1 = User("Lama", "Serges")   # Appel de la méthode __init__
user2 = User("Robin", "Hotton")  # Appel de la méthode __init__

print(user1.nom)   # Lama
print(user2.nom)   # Robin
```

> **`__init__(self, propriete_1, propriete_2, ...) ->`** La méthode constructeur qui
> est appelée à chaque fois qu'on instancie la classe.

> **`self ->`** Défini dans la classe, mais représente l'objet en cours lorsqu'on
> appelle le constructeur.

Le constructeur permet de mettre en paramètre la **valeur des propriétés** que prendra
l'objet, permettant ainsi de construire **une multitude d'objets** avec des propriétés
différentes, mais suivant un même patron, car tous sont des instances de la même classe.

<a id="02-iv-les-méthodes"></a>

## IV. Les méthodes

Les **méthodes** sont des fonctions définies dans la classe, et qui seront partagées
par tous les objets issus de cette classe.

```python
class User:
    def __init__(self, nom: str, prenom: str) -> None:
        self.nom = nom
        self.prenom = prenom

    # Méthode appelable depuis tous les objets
    def initiales(self) -> str:
        return f"{self.nom[0].upper()}.{self.prenom[0].upper()}."

user1 = User("Doe", "john")
user2 = User("Hotton", "Robin")

print(user1.initiales())  # D.J.
print(user2.initiales())  # H.R.
```

`initiales` **retourne** une chaîne : elle se compose. On peut l'insérer dans une f-string,
la concaténer, la tester, la réutiliser plus loin sans rien réimprimer. Une méthode qui se
contente d'imprimer ne rend rien (`None`) : elle ne peut entrer dans aucune expression, et
son résultat n'existe plus une fois la ligne passée. C'est exactement pour cela que
`__str__` existe (section VIII) : décrire l'objet une fois, et laisser Python décider où
et quand l'afficher.

<a id="02-v-les-attributs-de-classe"></a>

## V. Les attributs de classe

Les attributs et les méthodes d'une classe sont partagés entre tous les objets-instances
de cette classe. Quand une valeur appartient à la classe et non à ses objets, on parle
d'un **attribut de classe**, que d'autres langages appellent statique.

Par exemple, grâce à un attribut de classe, on va pouvoir compter le nombre
d'instances d'une classe.

```python
class User:
    nombre_instance = 0  # Attribut de classe

    def __init__(self, nom: str, prenom: str) -> None:
        User.nombre_instance += 1  # nombre_instance appartient à User, pas à self
        self.nom = nom
        self.prenom = prenom

    def initiales(self) -> str:
        return f"{self.nom[0].upper()}.{self.prenom[0].upper()}."

user1 = User("Doe", "john")        # User.nombre_instance += 1
user2 = User("Hotton", "Robin")    # User.nombre_instance += 1

print(User.nombre_instance)  # 2
```

Le point à retenir tient en une ligne : on incrémente `User.nombre_instance`, et non
`self.nombre_instance`. Écrire `self.nombre_instance += 1` créerait une propriété
d'instance propre à chaque objet, et le compteur ne dépasserait jamais 1.

<a id="02-vi-les-méthodes-statiques"></a>

## VI. Les méthodes statiques

Tout comme les attributs de classe, **les méthodes peuvent être statiques** grâce au
décorateur `@staticmethod`.

```python
class User:
    nombre_instance = 0

    def __init__(self, nom: str, prenom: str) -> None:
        User.nombre_instance += 1
        self.nom = nom
        self.prenom = prenom

    def initiales(self) -> str:
        return f"{self.nom[0].upper()}.{self.prenom[0].upper()}."

    # Méthode de classe (statique), self n'est pas en paramètre
    # cls représente la classe (nom libre mais cls est une convention)
    @staticmethod
    def get_instance_count() -> None:
        print(f"Le nombre d'instance est {User.nombre_instance}")

john = User("Doe", "john")
print(john.initiales())    # D.J. : méthode d'objet appelée depuis l'objet
User.get_instance_count()  # On appelle la méthode statique depuis la classe

robin = User("Hotton", "Robin")
print(robin.initiales())   # H.R.
User.get_instance_count()
```

Une méthode statique ne reçoit **ni `self`, ni `cls`** : elle n'a accès qu'à ce qu'on
lui passe, ou aux propriétés de la classe citées explicitement. On l'appelle depuis la
classe, comme une fonction rangée dans le namespace de la classe.

<a id="02-vii-les-méthodes-de-classe"></a>

## VII. Les méthodes de classe

Les méthodes de classe ou `@classmethod`, bien qu'ayant des propriétés similaires aux
méthodes statiques, ont un fonctionnement différent et ne sont pas utilisées de la
même manière.

En général, nous utiliserons des `@staticmethod` pour la **gestion des propriétés
statiques** de la classe, et nous utiliserons les `@classmethod` pour créer des
« usines » d'objets, ou **factories**.

```python
class User:
    nombre_instance = 0

    def __init__(self, nom: str, prenom: str) -> None:
        User.nombre_instance += 1
        self.nom = nom
        self.prenom = prenom

    def initiales(self) -> str:
        return f"{self.nom[0].upper()}.{self.prenom[0].upper()}."

    @staticmethod
    def get_instance_count() -> None:
        print(f"Le nombre d'instance est {User.nombre_instance}")

    # Contrairement à une méthode statique, la classe doit être en paramètre
    @classmethod
    def from_ligne(cls, ligne: str) -> "User":
        nom, prenom = ligne.split(";")
        return cls(nom, prenom)

zidane = User.from_ligne("Zidane;Zinédine")
zidane2 = User("Zidane", "Zinédine")

print(zidane.__dict__)   # {'nom': 'Zidane', 'prenom': 'Zinédine'}
print(zidane2.__dict__)  # {'nom': 'Zidane', 'prenom': 'Zinédine'}
```

`cls` est la classe sur laquelle on appelle la méthode — jamais un objet. C'est ce qui
permet à une factory de créer une instance sans que l'appelant ait à connaître le nom
exact de la classe, et de le réutiliser tel quel depuis une classe fille.

Prendre la ligne `"Zidane;Zinédine"` et la découper pour construire un `User` : voilà
ce qu'une factory apporte. La règle de construction n'existe qu'à un endroit, et le
jour où le format change, aucun appelant ne bouge. C'est une **factory**, et
**Factory Method est un patron de conception** : le cours le nomme ici, et le
chapitre 06 ne le réenseignera pas.

<a id="02-viii-les-méthodes-magiques"></a>

## VIII. Les méthodes magiques

Les méthodes magiques sont implémentées directement dans Python et sont accessibles
depuis n'importe quelle classe. Il en existe une pléthore et nous allons en voir
quelques-unes ici. La liste complète est regroupée dans le
[glossaire du cours](A-Glossaire-et-ressources.md).

### A. `__str__` — décrire un objet

> **`__str__(self) ->`** Régit le comportement de n'importe quel objet lorsqu'il sera
> print, ou converti en chaîne de caractères.

```python
class User:
    def __init__(self, nom: str, prenom: str) -> None:
        self.nom = nom
        self.prenom = prenom

    def __str__(self) -> str:
        return f"Utilisateur {self.nom.upper()} {self.prenom.capitalize()}"

johnny = User("Halliday", "johnny")
print(johnny)  # Utilisateur HALLIDAY Johnny
```

### B. `__eq__` — comparer deux objets

> **`__eq__(self, other) ->`** Régit le comportement à adopter lorsqu'on essaye de
> vérifier si un objet de la classe est égal (`==`) à un autre objet de cette même
> classe.

```python
class Youtuber:
    def __init__(self, nom_de_chaine: str, nb_abonnes: int) -> None:
        self.nom_de_chaine = nom_de_chaine
        self.nb_abonnes = nb_abonnes

    # 2 youtubeurs ayant le même nombre d'abonnés sont considérés comme égaux
    def __eq__(self, other: "Youtuber") -> bool:
        return self.nb_abonnes == other.nb_abonnes

squeezie = Youtuber("Squeezie", 10000000)
zerator = Youtuber("Zerator", 10_000_000)
tuor = Youtuber("TheTuor59", 2)

print(squeezie == zerator)  # True : 10 000 000 abonnés chacun
print(zerator == tuor)      # False : 10 000 000 contre 2
```

Sans `__eq__`, Python compare l'**identité** des objets : deux instances construites
avec les mêmes valeurs seraient jugées différentes. `__eq__` remplace cette comparaison
par la règle que vous choisissez — ici, le nombre d'abonnés, et non le nom de chaîne.

<a id="02-ix-mettre-tout-ça-en-pratique"></a>

## IX. Mettre tout ça en pratique

Nous avons vu huit briques : classe, constructeur, méthodes, attribut de classe,
méthode statique, méthode de classe, `__str__`, `__eq__`. L'exercice qui suit les
assemble toutes, plus quatre notions du chapitre suivant.

## Exercices

### Exercice 1 — La classe Animal, pas à pas

**Objectif.** Créer une classe `Animal` en Python et explorer divers concepts de la
programmation orientée objet.

![Aperçu du résultat attendu à la fin des onze étapes](assets/animal-etape-11.png)

**Les onze étapes.**

**Étape 1 — Création de la classe**

- Créez une classe `Animal`.

![Étape 1](assets/animal-etape-01.png)

**Étape 2 — Le constructeur**

- Ajoutez un constructeur (`__init__`) à la classe `Animal`. Le constructeur doit
  prendre deux attributs : `nom` et `age`.

![Étape 2](assets/animal-etape-02.png)

**Étape 3 — Méthode**

- Ajoutez une méthode appelée `crier` à la classe `Animal`. Cette méthode peut rester
  vide pour le moment.

![Étape 3](assets/animal-etape-03.png)

**Étape 4 — Attribut de classe**

- Ajoutez un attribut de classe `population` à la classe `Animal`. Cet attribut
  doit être initialisée à zéro.

![Étape 4](assets/animal-etape-04.png)

**Étape 5 — Méthode statique**

- Ajoutez une méthode statique appelée `nombre_animaux` à la classe `Animal`. Cette
  méthode doit renvoyer le nombre total d'animaux créés.

![Étape 5](assets/animal-etape-05.png)

**Étape 6 — Méthode magique**

- Ajoutez la méthode magique `__str__` à la classe `Animal`. Cette méthode doit
  renvoyer une chaîne de caractères décrivant l'animal, par exemple
  `Nom (Âge ans)`.

![Étape 6](assets/animal-etape-06.png)

**Étape 7 — Héritage** *(notions vues au chapitre 03)*

- Créez une sous-classe `Chien` de la classe `Animal`. La sous-classe doit hériter de
  la classe `Animal`.

![Étape 7](assets/animal-etape-07.png)

**Étape 8 — Encapsulation** *(notions vues au chapitre 03)*

- Dans la classe `Animal`, modifiez un attribut en protected (commençant par `_`) pour
  le nom (`_nom`) et l'âge (`_age`).

Les attributs protected ne doivent pas être accessibles directement en dehors de la
classe, mais sont accessibles aux enfants de la classe. Implémentez donc des
getters/setters.

![Étape 8](assets/animal-etape-08.png)

**Étape 9 — Surcharge** *(notions vues au chapitre 03)*

- Dans la classe `Chien`, surchargez la méthode `crier`. La méthode `crier` de la
  classe `Chien` doit renvoyer `Woof!`.

![Étape 9](assets/animal-etape-09.png)

**Étape 10 — Abstraction** *(notions vues au chapitre 03)*

- La classe `Animal` doit être abstraite, car la méthode `crier` est définie avec
  `pass`. Ajoutez les éléments pour le permettre.

Maintenant, les sous-classes doivent la redéfinir pour devenir des classes concrètes.

![Étape 10](assets/animal-etape-10.png)

**Étape 11 — Méthode de classe** *(notions vues au chapitre 03)*

- Ajoutez une méthode de classe appelée `from_factory` à la classe `Chien`, qui ne
  crée l'objet que si le nom a une longueur supérieure ou égale à 3 et si l'âge est
  supérieur à 0.

![Étape 11](assets/animal-etape-11.png)

**Un `main.py` pour vérifier.** Créez un troisième fichier qui importe vos classes,
instancie un `Chien`, affiche son nom, son âge, son cri, le nombre total d'animaux,
puis teste votre `from_factory` avec un nom valide et avec un nom trop court.

**Points de contrôle.** Avant d'ouvrir la correction, vérifiez ces quatre points :

- `population` est un attribut de classe, pas d'instance.
- `nombre_animaux` est une méthode `@staticmethod` qui renvoie un entier.
- `print(mon_animal)` affiche la description de l'animal.
- Le constructeur prend deux paramètres et la classe expose une méthode `crier`.

<details>
<summary>Voir une correction possible</summary>

**Un chemin possible, pas le seul.** La correction est découpée en trois fichiers :
`animal.py`, `chien.py`, `main.py`.

`animal.py` — la classe de base, abstraite, avec ses getters/setters :

```python
from abc import ABC, abstractmethod  # Abstract Base Class


class Animal(ABC):

    population: int = 0  # attribut de classe

    def __init__(self, nom: str, age: int) -> None:
        self.nom = nom      # appel du setter
        self.age = age
        Animal.population += 1  # le compteur appartient à Animal

    # GETTERS / SETTERS

    @property
    def nom(self) -> str:
        return self._nom

    @nom.setter
    def nom(self, nom: str) -> None:
        self._nom = nom

    @property
    def age(self) -> int:
        return self._age

    @age.setter
    def age(self, age: int) -> None:
        self._age = age

    # MÉTHODES

    @abstractmethod
    def crier(self) -> str:
        pass

    @staticmethod
    def nombre_animaux() -> int:
        return Animal.population

    # MÉTHODES MAGIQUES

    def __str__(self) -> str:
        return f"Animal[nom:{self.nom}, age:{self.age} ans]"
```

`chien.py` — la classe concrète, avec sa factory :

```python
from animal import Animal


class Chien(Animal):

    def __init__(self, nom: str, age: int) -> None:
        super().__init__(nom, age)

    def crier(self) -> str:
        return "Woof!"

    @classmethod
    def from_factory(cls, nom: str, age: int) -> "Chien" | None:
        if len(nom) >= 3:
            return cls(nom, age)
        else:
            return None
```

`main.py` — de quoi vérifier que tout fonctionne :

```python
from chien import Chien

chien = Chien("Skadi", 5)
print("nom:", chien.nom)
print("age:", chien.age)
print("crier:", chien.crier())
print("total:", Chien.nombre_animaux())

rex = Chien.from_factory("Rex", 3)
print("print:", rex)  # Animal[nom:Rex, age:3 ans] car __str__ n'est pas redéfini dans Chien
print("total:", Chien.nombre_animaux())

invalide = Chien.from_factory("R", 3)
print("print:", invalide)
```

**Ce que cette correction ne fait pas, et que l'énoncé demandait.** Deux écarts
assumés, à corriger de votre côté :

- l'âge n'est pas validé : la factory teste la longueur du nom, pas `age > 0`.
  Ajoutez la condition, ou — mieux — déplacez la validation dans le setter `age`
  (chapitre 03) pour qu'elle s'applique aussi à `Chien("Rex", -2)` ;
- `from_factory` retourne `None` en cas de refus. Lever une exception est plus
  robuste : l'appelant ne peut pas oublier de tester la valeur de retour (chapitre 05).

**Points à retenir.**

- Le compteur s'incrémente sur la classe (`Animal.population`), jamais sur `self`.
- Une méthode abstraite n'interdit l'instanciation que si la classe hérite de **ABC** (Abstract Base Classes).
- `__str__` définie sur la classe mère sert aussi aux enfants, sauf redéfinition.
- Une factory (`@classmethod`) est le point d'entrée naturel des règles de création.

</details>

---

[← Chapitre précédent](01-concepts-et-principes-de-programmation.md) · [Sommaire](Readme.md) · [Chapitre suivant →](03-poo-concepts-avances.md)
