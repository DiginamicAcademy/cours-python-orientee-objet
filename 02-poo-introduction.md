[← Chapitre précédent](01-concepts-et-principes-de-programmation.md) · [Sommaire](Readme.md) · [Chapitre suivant →](03-poo-concepts-avances.md)

# 02 - Programmation orientée objet : les briques de base

> Une classe, un constructeur, des méthodes : trois mots suffisent à écrire votre
> premier objet. Ce chapitre pose ces briques une par une, puis on les empile dans
> un atelier de onze étapes. Les notions de la seconde moitié de l'atelier
> (héritage, encapsulation, abstraction) sont détaillées au chapitre suivant :
> faites les étapes 1 à 6 aujourd'hui, reprenez les étapes 7 à 11 après le
> chapitre 03.

**Durée** ≈ 95 min (lecture ≈ 35 min + atelier 50 min + réflexion) · **Prérequis** : [chapitre 01 — concepts et principes](01-concepts-et-principes-de-programmation.md)

---

## Objectifs

À l'issue de ce chapitre, vous serez capable de :

- **Écrire** une classe Python avec un constructeur `__init__` et des méthodes.
- **Distinguer** une propriété d'instance, une propriété statique et un attribut de classe.
- **Choisir** entre méthode d'instance, méthode statique (`@staticmethod`) et méthode de classe (`@classmethod`).
- **Personnaliser** l'affichage et la comparaison d'un objet avec les méthodes magiques `__str__` et `__eq__`.

---

## I. De quoi parle-t-on ?

La **POO** (programmation orientée objet) est un **paradigme** de programmation
consistant en une **abstraction** des éléments de notre programme en **objets**,
possédant des **propriétés** et des fonctions (appelées **méthodes** dans un contexte
POO).

Pour cela, nous créons des **classes**, qui serviront de **modèle** pour nos objets
qui, une fois **instanciés**, vont partager des propriétés et méthodes en commun.

Un objet est donc une **instance** d'une classe : la classe décrit, l'objet existe.

---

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

---

## III. Le constructeur

Le constructeur est la **méthode** qui sera **systématiquement appelée** lorsqu'on
**instanciera** une classe, c'est-à-dire qu'on créera un objet à partir d'une classe.
La classe sert ici de **patron** : elle propose un **squelette** qui sera **commun à
tous les objets issus de cette classe**.

```python
class User:
    def __init__(self, nom: str, prenom: str):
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

---

## IV. Les méthodes

Les **méthodes** sont des fonctions définies dans la classe, et qui seront partagées
par tous les objets issus de cette classe.

```python
class User:
    def __init__(self, nom: str, prenom: str):
        self.nom = nom
        self.prenom = prenom

    # Méthode appelable depuis tous les objets
    def get_full_name(self):
        print(f"Utilisateur {self.nom.upper()} {self.prenom.capitalize()}")

user1 = User("Doe", "john")
user2 = User("Hotton", "Robin")

user1.get_full_name()  # Utilisateur DOE John
user2.get_full_name()  # Utilisateur HOTTON Robin
```

Une méthode qui ne retourne rien (comme ici) s'appelle directement, sans `print()`
autour : écrire `print(user1.get_full_name())` afficherait le message puis `None`
sur une seconde ligne, `print` affichant la valeur retournée par la méthode.

---

## V. Les propriétés statiques

Les propriétés et méthodes d'une classe sont partagées entre tous les objets-instances
de cette classe. Quand nous avons besoin de **propriétés de la classe, et non des
objets** issus de cette classe, on utilise des propriétés **statiques**.

Par exemple, grâce à une propriété statique, on va pouvoir compter le nombre
d'instances d'une classe.

```python
class User:
    nombre_instance = 0  # Propriété statique de la classe

    def __init__(self, nom: str, prenom: str):
        User.nombre_instance += 1  # nombre_instance appartient à User, pas à self
        self.nom = nom
        self.prenom = prenom

    def get_full_name(self):
        print(f"Utilisateur {self.nom.upper()} {self.prenom.capitalize()}")

user1 = User("Doe", "john")        # User.nombre_instance += 1
user2 = User("Hotton", "Robin")    # User.nombre_instance += 1

print(User.nombre_instance)  # 2
```

Le point à retenir tient en une ligne : on incrémente `User.nombre_instance`, et non
`self.nombre_instance`. Écrire `self.nombre_instance += 1` créerait une propriété
d'instance propre à chaque objet, et le compteur ne dépasserait jamais 1.

---

## VI. Les méthodes statiques

Tout comme les propriétés, **les méthodes peuvent être statiques** grâce au
décorateur `@staticmethod`.

```python
class User:
    nombre_instance = 0

    def __init__(self, nom: str, prenom: str):
        User.nombre_instance += 1
        self.nom = nom
        self.prenom = prenom

    def get_full_name(self) -> None:
        print(f"{self.nom.upper()} {self.prenom.capitalize()}")

    # Méthode de classe (statique), self n'est pas en paramètre
    # cls représente la classe (nom libre mais cls est une convention)
    @staticmethod
    def get_instance_count():
        print(f"Le nombre d'instance est {User.nombre_instance}")

john = User("Doe", "john")
john.get_full_name()       # On appelle la méthode d'objet depuis l'objet
User.get_instance_count()  # On appelle la méthode statique depuis la classe

robin = User("Hotton", "Robin")
robin.get_full_name()
User.get_instance_count()
```

Une méthode statique ne reçoit **ni `self`, ni `cls`** : elle n'a accès qu'à ce qu'on
lui passe, ou aux propriétés de la classe citées explicitement. On l'appelle depuis la
classe, comme une fonction rangée dans le namespace de la classe.

---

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

    def __init__(self, nom: str, prenom: str):
        User.nombre_instance += 1
        self.nom = nom
        self.prenom = prenom

    def get_full_name(self):
        print(f"{self.nom.upper()} {self.prenom.capitalize()}")

    @staticmethod
    def get_instance_count():
        print(f"Le nombre d'instance est {User.nombre_instance}")

    # Contrairement à une méthode statique, la classe doit être en paramètre
    @classmethod
    def create_zizou(cls):
        return cls("Zidane", "Zinédine")

zizou = User.create_zizou()
zizou2 = User("Zidane", "Zinédine")

print(zizou.__dict__)   # {'nom': 'Zidane', 'prenom': 'Zinédine'}
print(zizou2.__dict__)  # {'nom': 'Zidane', 'prenom': 'Zinédine'}
```

`cls` est la classe sur laquelle on appelle la méthode — jamais un objet. C'est ce qui
permet à une factory de créer une instance sans que l'appelant ait à connaître le nom
exact de la classe, et de le réutiliser tel quel depuis une classe fille.

---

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
    def __init__(self, nom: str, prenom: str):
        self.nom = nom
        self.prenom = prenom

    def __str__(self):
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
    def __init__(self, nom_de_chaine: str, nb_abonnes: int):
        self.nom_de_chaine = nom_de_chaine
        self.nb_abonnes = nb_abonnes

    # 2 youtubeurs ayant le même nombre d'abonnés sont considérés comme égaux
    def __eq__(self, other):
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

---

## IX. Mettre tout ça en pratique

Nous avons vu huit briques : classe, constructeur, méthodes, propriété statique,
méthode statique, méthode de classe, `__str__`, `__eq__`. L'exercice qui suit les
assemble toutes, plus quatre notions du chapitre suivant.

### Exercice 1 — La classe Animal, pas à pas (50 min)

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

**Étape 4 — Propriété statique**

- Ajoutez une propriété statique `population` à la classe `Animal`. Cette propriété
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

**Avant d'ouvrir la correction**, vérifiez que :

- [ ] Ma classe `Animal` possède bien un constructeur à deux paramètres et une méthode `crier`.
- [ ] `population` est incrémentée dans le constructeur **au niveau de la classe**, pas de `self`.
- [ ] `nombre_animaux` est décorée `@staticmethod` et renvoie un entier.
- [ ] `print(mon_animal)` affiche la description demandée grâce à `__str__`.
- [ ] `Chien` hérite de `Animal` et redéfinit `crier` sans réécrire le reste.
- [ ] `_nom` et `_age` ne sont pas atteignables directement depuis l'extérieur, mais passent par des getters/setters.
- [ ] `Animal(...)` lève une erreur tant que `crier` n'est pas implémentée dans une classe fille.
- [ ] `from_factory` refuse un nom de moins de 3 caractères et un âge négatif ou nul.

<details>
<summary>Voir une correction possible</summary>

**Un chemin possible, pas le seul.** La correction est découpée en trois fichiers :
`animal.py`, `chien.py`, `main.py`.

`animal.py` — la classe de base, abstraite, avec ses getters/setters :

```python
from abc import ABC, abstractmethod  # Abstract Base Class


class Animal(ABC):

    population: int = 0  # propriété de classe

    def __init__(self, nom: str, age: int) -> None:
        self.nom = nom      # appel du setter
        self.age = age
        Animal.population += 1  # le compteur appartient à Animal

    # GETTERS / SETTERS

    @property
    def nom(self) -> str:
        return self._nom

    @nom.setter
    def nom(self, nom) -> None:
        self._nom = nom

    @property
    def age(self) -> str:
        return self._age

    @age.setter
    def age(self, age) -> None:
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
    def from_factory(cls, nom: str, age: int) -> "Chien":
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

## Points clés

- Une **classe** est un patron, un **objet** en est une instance ; `self` désigne
  l'objet en cours dans une méthode d'instance.
- `__init__` est appelé à chaque instanciation : c'est là que vivent les propriétés
  d'instance, et les règles de création.
- Une **propriété statique** appartient à la classe (`User.nombre_instance`), pas à
  `self` : c'est ce qui permet de compter les instances.
- `@staticmethod` range une fonction dans la classe ; `@classmethod` reçoit `cls` et
  sert de **factory**.
- `__str__` décide de l'affichage, `__eq__` décide de la comparaison ; sans eux, Python
  affiche l'identité et compare l'identité.

---

## 🧠 Vérifiez vos acquis

*Formatif, jamais noté. Répondez sans relire le chapitre. Les réponses se déplient juste après le séparateur : ce qui compte est de repérer où vous vacillez, pas de faire 5 sur 5.*

**1.** Que se passe-t-il si on écrit `self.nombre_instance += 1` dans le constructeur, là où le chapitre écrit `User.nombre_instance += 1` ?

- A. Rien de visible : Python remonte à la classe quand l'attribut n'existe pas sur l'instance
- B. Chaque objet crée sa propre propriété `nombre_instance` à 1, et le compteur de la classe ne bouge plus
- C. Une `AttributeError` est levée, car la propriété statique n'a pas été déclarée sur l'objet
- D. La classe entière est recréée à chaque instanciation, ce qui réinitialise le compteur

**2.** Pourquoi une méthode de classe (`@classmethod`) convient-elle mieux qu'une méthode statique pour servir de factory ?

- A. Parce qu'elle reçoit `cls` et peut créer l'instance sans connaître le nom littéral de la classe
- B. Parce qu'elle est plus rapide : elle évite la création de l'objet `self` à chaque appel
- C. Parce qu'une méthode statique ne peut pas du tout retourner un objet de sa classe
- D. Parce qu'elle est automatiquement appelée par Python lorsqu'on instancie la classe

**3.** Une classe `Compte` ne définit ni `__str__` ni `__repr__`. Que affiche `print(mon_compte)` ?

- A. La liste des attributs d'instance, sous la forme d'un dictionnaire
- B. Le nom de la classe suivi de l'emplacement mémoire de l'objet, du type `<__main__.Compte object at 0x...>`
- C. Une `TypeError`, car Python exige une méthode d'affichage pour toute classe
- D. La chaîne vide, tant qu'aucune méthode magique n'a été implémentée

**4.** Deux instances `Youtuber("A", 100)` et `Youtuber("B", 100)` sont créées avec le `__eq__` du chapitre. Que renvoie `a == b` ?

- A. False, car les noms de chaîne diffèrent et l'identité des objets aussi
- B. True, car `__eq__` ne compare que `nb_abonnes`, et il est identique ici
- C. True, car deux objets créés dans le même module sont toujours égaux
- D. False, car Python compare d'abord l'identité quel que soit le `__eq__` défini

**5.** *Question ouverte (3-4 lignes).* Pour un jeu, vous voulez un compteur global du nombre de joueurs créés, une fonction utilitaire qui formate un pseudo sans toucher à un objet, et une entrée `Joueur.from_pseudo("...")` qui crée le joueur. Répartissez ces trois éléments entre propriété d'instance, propriété statique, méthode d'instance, `@staticmethod` et `@classmethod`, et justifiez chaque choix en une demi-phrase.

---

<details>
<summary>Vérifier ses réponses</summary>

### Réponses

**1. B.** `self.nombre_instance += 1` lit la valeur de la classe (1 pour 0 au premier tour) puis écrit le résultat **sur l'instance** : chaque objet se retrouve avec son propre compteur à 1, et `User.nombre_instance` reste à 0.
**Pourquoi :** la propriété statique appartient à la classe ; y toucher par `self` crée une propriété d'instance qui masque la propriété de classe sans la mettre à jour.

**2. A.** `@classmethod` reçoit `cls`, la classe sur laquelle l'appel a été fait : la factory peut écrire `return cls(...)` et fonctionne telle quelle depuis une classe fille.
**Pourquoi :** c'est précisément ce que fait `create_zizou` dans le chapitre ; une méthode statique devrait citer le nom littéral de la classe et casserait dès l'apparition d'une sous-classe.

**3. B.** Sans `__str__` ni `__repr__`, Python retombe sur l'affichage par défaut : le module, le nom de la classe et l'adresse de l'objet.
**Pourquoi :** c'est ce que l'on compare dans le chapitre sur les dataclasses — l'affichage d'un objet ordinaire est peu intelligible, d'où `__str__` ou la dataclass.

**4. B.** `__eq__` a été redéfini pour comparer `nb_abonnes` seulement : les deux objets ont 100 abonnés, ils sont donc égaux au sens de la classe.
**Pourquoi :** redéfinir `__eq__` remplace la comparaison par identité ; le nom de chaîne n'entre pas dans la règle choisie.

**5.** Attendu : compteur global en **propriété statique** (incrémentée dans `__init__` sur le nom de la classe) ; formatage du pseudo en **`@staticmethod`** (aucun besoin de l'objet ni de la classe) ; `from_pseudo` en **`@classmethod`** (elle construit une instance, donc a besoin de `cls`). Une justification vaut même si l'élève garde le formatage en fonction hors classe : ce qui est attendu est le critère — « ai-je besoin de l'objet, de la classe, ou de rien ? ».
**Pourquoi :** le chapitre range les trois outils selon ce qu'ils reçoivent — `self`, `cls`, ou rien — et non selon ce qu'ils calculent.

</details>

---

[← Chapitre précédent](01-concepts-et-principes-de-programmation.md) · [Sommaire](Readme.md) · [Chapitre suivant →](03-poo-concepts-avances.md)
