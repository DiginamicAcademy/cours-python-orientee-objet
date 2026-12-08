---
marp: true
theme: default
style: |
  section {background-color: #121114; font-size: 20px}
  h1,h2,h3 {color: #8393f0}
  p,ul,li,td,th {color: #ccc}
  section table {font-size: 0.85em}
  section table td {background-color: #121114}
  section table th {background-color: #272133; font-weight: bolder}
  pre {background-color: #17151a; color: #ccc}
  blockquote {border: 2px green solid; border-left-width: 15px; padding: 0.5em 15px;font-style: italic }
  section.lead {text-align: center}
  section.lead h1 {font-size: 2em}
  section.section {text-align: center}
  section.statement {text-align: center}
  section.exercise {border-top: 10px solid #4a90d9}
  section.correction {border-top: 10px solid #67b26f}
  .card {border: 2px solid #3a3a44; border-radius: 10px; padding: 0.4em 0.8em; margin: 0.3em 0}
  .card-title {font-weight: bolder; color: #8393f0; margin-bottom: 0.2em}
  .card-blue {border-color: #4a90d9}
  .card-green {border-color: #67b26f}
  .card-red {border-color: #d9534f}
  .card-purple {border-color: #8393f0}
  .cols-2 {display: grid; grid-template-columns: 1fr 1fr; gap: 1em}
  .cols-3 {display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 1em}
  .cols-2 > div, .cols-3 > div {min-width: 0}
  .split {display: flex; align-items: center; gap: 1.2em}
  .split-media {flex: 0 0 62%; min-width: 0}
  .split p {flex: 1 1 auto; min-width: 0; font-size: 0.95em}
  .split img {max-width: 100%; max-height: 58vh}
  .media-reduit {display: flex; justify-content: center}
  .media-reduit img {max-height: 310px; width: auto}
  section.uml {padding-right: 440px}
  .uml-coin {position: absolute; top: 96px; right: 26px; width: 390px; display: flex; justify-content: center}
  .uml-coin img {width: 100%; height: auto; max-height: 560px; object-fit: contain}
  section pre code {color: #e8e8f2 !important}
  .hljs-string, .hljs-regexp {color: #9ae6a0 !important}
  .hljs-subst, .hljs-literal {color: #ffd479 !important}
  .hljs-built_in, .hljs-builtin-name {color: #8fd9e8 !important}
  .hljs-keyword, .hljs-selector-tag {color: #a3b4ff !important}
  .hljs-title, .hljs-title.function_, .hljs-title.class_ {color: #f3cf7a !important}
  .hljs-number {color: #ffb0a0 !important}
  .hljs-variable, .hljs-params, .hljs-attr, .hljs-meta {color: #e8e8f2 !important}
  .hljs-comment {color: #a0a0b2 !important; font-style: italic}
  .hljs-punctuation, .hljs-operator {color: #cfcfe0 !important}
paginate: true
header: "Python orienté objet — du script à la conception"
footer: "![height:20px](assets/Logo-diginamic-color-blk.png)"

---

<!-- _class: lead -->

# Python orienté objet

## Du script à la conception

Neuf chapitres · un TP de clôture

---

<!-- _class: statement -->

> **Un programme qui « marche » n'est pas un programme réussi.**

---

## Ce que ce cours vient chercher

- Vous savez écrire à l'impérative : variables, fonctions, conditions, boucles.
- Cela suffit tant qu'un programme tient dans un fichier.
- Quand le code est repris six mois plus tard, ce n'est pas la syntaxe qui manque : c'est la structure.
- La question d'un développeur après chaque modification : est-ce que je peux encore comprendre, étendre et corriger ce code sans tout casser ?

---

## Programme

| Ce qui se joue |
|---|
| Chapitre 01 - Concepts et principes de programmation : SOLID, KISS, DRY, YAGNI, Demeter |
| Chapitre 02 - Les briques de base : classe, attributs, méthodes, méthodes magiques |
| Chapitre 03 - Concepts avancés : héritage, super(), encapsulation, `@property`, classes abstraites |
| Chapitre 04 - Les dataclasses |
| Chapitre 05 - Les exceptions |
| Chapitre 06 - Les design patterns : Singleton, Strategy |
| Chapitre 07 - Les fichiers : les modes d'ouverture, `with`, lire et écrire |
| Chapitre 08 - Le CSV : lire et écrire ligne à ligne, le module `csv` |
| Chapitre 09 - Le JSON : `dump`, `load`, persister une classe |

**Travail pratique de clôture** : entreprise et comptes, en autonomie.


---

# 01 - Concepts et principes de programmation

Prérequis : le cours Python impératif

- Définir la POO et ce qu'elle modélise.
- Justifier la POO face à une écriture purement impérative.
- Nommer les cinq principes SOLID et les résumer chacun.
- Reconnaître KISS, DRY, YAGNI et la loi de Demeter dans un code existant.

---

## Deux manières de découper un programme

| Impératif | Orienté objet |
|---|---|
| Une suite d'instructions qui transforment un état | Un système d'objets qui portent données et comportements |
| On raisonne en verbes : lire, calculer, afficher | On raisonne en noms : un utilisateur, une facture, une connexion |
| Découpage par fonctions | Découpage par objets |
| « Dans quel ordre ? » | « Qui est responsable de quoi ? » |

- Les deux paradigmes cohabitent très bien : un programme objet passe par des fonctions pour exister.
- Ce qui change est l'organisation logique du code.

---

## Pourquoi utiliser la POO ?

- Facilite la **réutilisation** : des classes, de l'héritage.
- Meilleure **lisibilité** : une structure plus naturelle.
- **Évolutivité** accrue : extension contrôlée des fonctionnalités.
- Meilleure **maintenance** : moins de dépendances excessives.

Elle permet aussi de mettre en œuvre les bonnes pratiques de conception logicielle : un code propre, clair, évolutif, maintenable.

---

## Quatre autres principes essentiels

- **KISS** - Keep It Simple, Stupid : la simplicité est une force.
- **DRY** - Don't Repeat Yourself : une correction se fait à un seul endroit.
- **YAGNI** - You Aren't Gonna Need It : n'ajoutez que ce qui est nécessaire.
- **La loi de Demeter** : une classe ne parle qu'à ses proches collaborateurs.

Ils se repèrent à l'œil dans un code : une ligne recopiée trois fois (DRY), un paramètre jamais lu (YAGNI), une méthode qui traverse quatre objets pour une valeur (Demeter), une fonction de 200 lignes (KISS).

---

## Les cinq principes SOLID

- **S** - Single Responsibility : une classe ne doit avoir qu'un seul rôle.
- **O** - Open/Closed : extensible sans être modifié.
- **L** - Liskov Substitution : une classe fille doit pouvoir remplacer sa mère sans altérer le comportement.
- **I** - Interface Segregation : mieux vaut plusieurs petites interfaces qu'une grosse avec des méthodes inutiles.
- **D** - Dependency Inversion : on dépend des abstractions, pas des détails.

Ces cinq principes ne s'appliquent pas d'un coup, ni au détriment de la lisibilité : ils servent de boussole quand un code résiste aux modifications.

---

# 02 - Programmation orientée objet : les briques de base


- Écrire une classe Python avec un constructeur `__init__` et des méthodes.
- Distinguer un attribut d'instance d'un attribut de classe, et ce que `@property` ajoute.
- Choisir entre méthode d'instance, méthode statique et méthode de classe.
- Personnaliser l'affichage et la comparaison avec `__str__` et `__eq__`.

---

<!-- _class: uml -->
## De quoi parle-t-on ?

- La **POO** est un paradigme : une abstraction des éléments du programme en **objets**, possédant des **attributs** et des **méthodes**.
- On crée des **classes**, modèles des objets, qui une fois **instanciés** partagent attributs et méthodes.
- Un objet est une **instance** d'une classe : la classe décrit, l'objet existe.


<div class="uml-coin">

![Modèle : cours-modele](assets/uml/cours-modele.svg)

</div>

---

<!-- _class: uml -->
## Créer une classe

```python
class User:
    nom = "Lama"
    prenom = "Serges"

print(User.prenom)  # L'opérateur . est l'opérateur d'accès aux attributs
```

- Affiche `Serges`.
- Aucun objet n'a encore été créé : `nom` et `prenom` appartiennent à la **classe** elle-même.
- Ce sont donc des **attributs de classe** : tous les objets créés les partagent, avec les mêmes valeurs.
- Or il faut plusieurs utilisateurs, chacun avec son nom : il faut des attributs propres à chaque objet.

<div class="uml-coin">

![Modèle : user-etape-01](assets/uml/user-etape-01.svg)

</div>

---

<!-- _class: uml -->
## Le constructeur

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

- `__init__` est appelée à chaque fois qu'on instancie la classe.
- `self.nom` et `self.prenom` sont des **attributs d'instance** : propres à chaque objet, avec leur propre valeur.
- `self` est le premier paramètre de chaque méthode d'instance : il reçoit **l'objet en cours**.
- Un même patron, une multitude d'objets aux attributs différents.

<div class="uml-coin">

![Modèle : user-etape-02](assets/uml/user-etape-02.svg)

</div>

---

<!-- _class: uml -->
## Les méthodes

```python
class User:
    def __init__(self, nom: str, prenom: str) -> None:
        self.nom = nom
        self.prenom = prenom

    def initiales(self) -> str:
        return f"{self.nom[0].upper()}.{self.prenom[0].upper()}."

user1 = User("Doe", "john")
print(user1.initiales())  # D.J.
```

- Une méthode est une fonction définie dans la classe, partagée par tous les objets.
- `initiales` **retourne** une chaîne : elle se compose (f-string, concaténation, test). Une méthode qui imprime ne rend rien.

<div class="uml-coin">

![Modèle : user-etape-03](assets/uml/user-etape-03.svg)

</div>

---

<!-- _class: uml -->
## Les attributs de classe

```python
class User:
    nombre_instance = 0  # Attribut de classe

    def __init__(self, nom: str, prenom: str) -> None:
        User.nombre_instance += 1  # appartient à User, pas à self
        self.nom = nom
        self.prenom = prenom

user1 = User("Doe", "john")
user2 = User("Hotton", "Robin")

print(User.nombre_instance)  # 2
```

Le point à retenir tient en une ligne : on incrémente `User.nombre_instance`.


<div class="uml-coin">

![Modèle : user-etape-04](assets/uml/user-etape-04.svg)

</div>

---

## Le piège : `self.nombre_instance`


- `self.nombre_instance += 1` **lit** la valeur de la classe puis **écrit sur l'instance**.
- Chaque objet se retrouve avec son propre compteur à 1 : `User.nombre_instance` ne bouge plus.

**Correction : formateur.** La distinction attribut d'instance / attribut de classe est la source de la moitié des bugs de ce chapitre.

---

<!-- _class: uml -->
## Les méthodes statiques

```python
class User:
    nombre_instance = 0

    def __init__(self, nom: str, prenom: str) -> None:
        User.nombre_instance += 1
        self.nom = nom
        self.prenom = prenom

    @staticmethod
    def get_instance_count() -> None:
        print(f"Le nombre d'instance est {User.nombre_instance}")

john = User("Doe", "john")
print(john.initiales())    # D.J. : méthode d'objet appelée depuis l'objet
User.get_instance_count()  # méthode statique depuis la classe
```

Une méthode statique ne reçoit **ni `self`, ni `cls`**.

<div class="uml-coin">

![Modèle : user-etape-05](assets/uml/user-etape-05.svg)

</div>

---

<!-- _class: uml -->
## Les méthodes de classe

```python
class User:
    # ... constructeur et méthodes vus juste avant

    @classmethod
    def from_ligne(cls, ligne: str) -> "User":
        nom, prenom = ligne.split(";")
        return cls(nom, prenom)

zidane = User.from_ligne("Zidane;Zinédine")
print(zidane.__dict__)  # {'nom': 'Zidane', 'prenom': 'Zinédine'}
```

- `cls` est la classe sur laquelle on appelle la méthode : jamais un objet.
- Une factory peut ainsi écrire `return cls(...)` sans connaître le nom littéral de la classe, et le réutiliser depuis une classe fille.
- **Factory Method est un patron de conception** : nommé ici, et le chapitre 06 ne le réenseignera pas.
- En général : `@staticmethod` pour un utilitaire qui ne lit aucun état, `@classmethod` pour les **factories**.


<div class="uml-coin">

![Modèle : user-etape-06](assets/uml/user-etape-06.svg)

</div>

---

<!-- _class: uml -->
## `__str__` : l'objet tel qu'il s'affiche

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

- **Méthode magique** : Python l'appelle à votre place, au moment d'afficher l'objet. Vous ne l'appelez jamais directement.
- Elle change le comportement **par défaut** de la classe : sans elle, l'affichage est `<__main__.User object at 0x...>`.
- On la **redéfinit** dans la classe : même nom, même signature, et Python prend la vôtre.

<div class="uml-coin">

![Modèle : les deux méthodes magiques](assets/uml/user-etape-07.svg)

</div>

---

<!-- _class: uml -->
## `__eq__` : décider de l'égalité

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

print(squeezie == zerator)  # True : 10 000 000 abonnés chacun
```

- Même famille : `__eq__` est la méthode magique que Python appelle quand on écrit `==`.
- Par défaut, deux objets ne sont égaux que s'ils sont le **même** objet : ce comportement ne convient pas toujours.
- On la **redéfinit** pour décider soi-même de ce que « égal » veut dire, ici le nombre d'abonnés.

<div class="uml-coin">

![Modèle : `__eq__` sur Youtuber](assets/uml/user-etape-07-eq.svg)

</div>

---
<!-- _class: exercise -->

## Exercices du chapitre

- **Exercice 1**

[Énoncés et corrections, chapitre 02](https://github.com/DiginamicAcademy/cours-python-orientee-objet/blob/main/02-poo-introduction.md#exercices)

---

# 03 - Programmation orientée objet : concepts avancés


Quatre notions transforment une collection de classes en architecture.

- **L'héritage** pour ne pas répéter.
- **La visibilité et l'encapsulation** pour protéger.
- **La surcharge** pour adapter.
- **L'abstraction** pour imposer un contrat.

Chacune a son utilité, et chacune son piège.

---

<!-- _class: uml -->
## L'héritage

```python
class User:
    def __init__(self, nom: str, prenom: str) -> None:
        self.nom = nom
        self.prenom = prenom

    def initiales(self) -> str:
        return f"{self.nom[0].upper()}.{self.prenom[0].upper()}."

# La classe Admin dérive de la classe mère
class Admin(User):
    def __init__(self, nom: str, prenom: str) -> None:
        super().__init__(nom, prenom)  # Appel du constructeur de la classe mère
        self.admin = True              # Attribut propre à Admin

admin = Admin("Clooney", "Georges")
print(admin.initiales())  # C.G. : méthode de la classe mère accessible depuis la fille
```

`super()` représente la classe mère.


<div class="uml-coin">

![Modèle : user-etape-08](assets/uml/user-etape-08.svg)

</div>

---

## Ce que l'héritage donne, et ce qu'il ne donne pas

- Les classes filles **héritent** des attributs et méthodes accessibles de la mère.
- Elles **dérivent** d'elle : la mère sert de patron de base.
- Mais l'initialisation n'est **pas** automatique : sans `super().__init__(...)`, `self.nom` et `self.prenom` ne sont jamais créés.
- Une méthode qui les lit lève alors une `AttributeError`.

---

## La visibilité : trois niveaux

| Réglage | Accessible depuis | Comment on l'écrit en Python |
|---|---|---|
| `public` | l'intérieur **et** l'extérieur de la classe | rien : c'est le défaut |
| `protected` | la classe et ses classes héritantes | un préfixe `_` |
| `private` | la seule classe où elle est définie | un préfixe `__` |

```python
@dataclass
class Visibility:
    name: str        # attribut en public    (par défaut)
    _age: int        # attribut en protected (convention => accessibilité public)
    __solde: float   # attribut en private   (effectif)
```

Seul `__` a un effet réel : `_` n'est qu'une convention.

---

## Le name mangling

```python
user = User("Pitt", "Brad")
print(user._User__nom)   # Fonctionnera mais mauvaise pratique
print(user.__nom)         # Soulèvera une erreur : l'attribut est privé
```

- Python **renomme** `__nom` en `_User__nom` : c'est le name mangling.
- L'attribut n'est donc pas invisible, il est **pénalisé** : y accéder est possible et se signale.
- Un `private` en Python est une barrière sociale, pas une barrière de sécurité.

---

<!-- _class: uml -->
## L'encapsulation

Rendre les attributs `private` et ne permettre l'accès et le changement que par des méthodes : les `getters` et les `setters`.

```python
class User:

    def __init__(self, nom: str, prenom: str) -> None:
        self.__nom = nom
        self.__prenom = prenom

    # Getter & setter => propriété en lecture/écriture
    @property
    def nom(self) -> str:
        return self.__nom

    @nom.setter
    def nom(self, valeur: str) -> None:
        self.__nom = valeur

    # Getter sans setter => propriété en lecture seule
    @property
    def prenom(self) -> str:
        return self.__prenom
```


<div class="uml-coin">

![Modèle : user-etape-09](assets/uml/user-etape-09.svg)

</div>

---


## Les deux décorateurs, et leur piège

- `@property` : expose une méthode **comme un attribut en lecture**. C'est la bonne pratique Python pour un getter.
- `@nom.setter` : expose la même méthode comme un attribut en écriture.

**Le piège, dans le corps du setter :**

```python
    @nom.setter
    def nom(self, valeur: str) -> None:
        self.nom = valeur   # rappelle le setter lui-même, sans fin
```

On affecte **l'attribut caché** (`self.__nom`), jamais la propriété : sinon `RecursionError`.

---

## Contraindre à la création

```python
class User:

    def __init__(self, nom: str) -> None:
        self.nom: str = nom  # Appel du setter

    @property
    def nom(self) -> str:
        return self.__nom

    @nom.setter
    def nom(self, valeur: str) -> None:
        if not isinstance(valeur, str) or len(valeur) < 2:
            raise ValueError("Le nom doit être une chaîne de caractères d'au moins 2 caractères.")
        self.__nom = valeur
```

- Les validations vivent dans les **setters**.
- `self.nom = nom` dans le constructeur, et non `self.__nom = nom` : la règle court à la **création**, pas seulement aux modifications suivantes.

---


<!-- _class: uml -->
## La surcharge

Surcharger une méthode de la classe mère, c'est la **redéfinir dans la classe fille** pour modifier son comportement.

```python
class Admin(User):
    # ... __init__ avec super().__init__(nom, prenom)

    # Surcharge de la méthode de la classe mère
    def initiales(self) -> str:
        return super().initiales() + " (admin)"

admin = Admin("Clooney", "Georges")
print(admin.initiales())  # C.G. (admin)
```

Sortie : `C.G. (admin)`.

<div class="uml-coin">

![Modèle : user-etape-10](assets/uml/user-etape-10.svg)

</div>

---

## Retourner ou imprimer


- La mère **retourne** une chaîne, la fille **compose** dessus : `super().initiales()` vaut `"C.G."`, `+ " (admin)"` l'enrichit sans rien afficher.
- Une méthode qui retourne se compose : f-string, concaténation, test, réutilisation. Une méthode qui imprime ne rend rien (`None`) et ne se réutilise pas.

C'est pour cela que `__str__` existe : décrire l'objet une fois, et laisser Python décider où et quand l'afficher.



---

<!-- _class: uml -->
## L'abstraction

```python
from abc import ABC, abstractmethod

class Utilisateur(ABC):
    def __init__(self, nom: str, prenom: str) -> None:
        self.nom = nom
        self.prenom = prenom

    @abstractmethod
    def afficher_nom_complet(self) -> str:
        pass

class Admin(Utilisateur):
    def afficher_nom_complet(self) -> str:
        return f"Administrateur {self.nom.upper()} {self.prenom.capitalize()}"
```

Obligatoire : hériter de `ABC` **et** au moins une méthode décorée `@abstractmethod`.


<div class="uml-coin">

![Modèle : user-etape-11](assets/uml/user-etape-11.svg)

</div>

---

## Abstraction ou surcharge ?

| Abstraction | Surcharge |
|---|---|
| Empêche l'**instanciation** de la mère | Redéfinit une méthode **existante** |
| **Exige** l'implémentation d'une méthode | **Modifie** un comportement hérité |
| Un contrat que les filles doivent respecter | Une personnalisation, sans rien imposer |

- Retirer `@abstractmethod` en gardant `ABC` : la classe redevient instanciable.
- **Les interfaces** : pas de concept tel quel en Python. Le meilleur mot est un **contrat** — tous les attributs et méthodes sont abstraits, aucune implémentation héritée.

---
<!-- _class: exercise -->

## L'exercice du chapitre

[L'exercice, chapitre 03](https://github.com/DiginamicAcademy/cours-python-orientee-objet/blob/main/03-poo-concepts-avances.md#03-vi-exercice--reprenez-lexercice-1)

---

# 04 - Les dataclasses

*Facultatif : peut être sauté sans casser la suite.*


- Reconnaître le cas d'usage : une classe portée par ses données.
- Écrire une dataclass annotée, avec une valeur par défaut et un attribut de classe.
- Utiliser `__post_init__` pour un traitement à la construction.
- Combiner dataclass et encapsulation quand une valeur doit être contrôlée.

---

## Ce qu'est une dataclass

Nouveauté de Python 3.7, dans le module `dataclasses` : des classes spéciales pour les classes destinées à stocker des données.

- Elle génère `__init__`, `__repr__` et `__eq__` **pour vous**.
- Le contrat : **vous déclarez les champs et leurs types, Python écrit le reste**.
- Pas de `def __init__` recopié, pas de `self.x = x` en série, pas de `__repr__` bricolé pour le débogage.

Elle supprime la répétition, pas la conception.

---

## Sans dataclass, avec dataclass

<div class="cols-2">
<div>

```python
class User:
    nombre_instance = 0

    def __init__(self, nom: str,
                 prenom: str) -> None:
        User.nombre_instance += 1
        self.nom = nom
        self.prenom = prenom

user = User("Moustaki", "Georges")
print(user)
# <__main__.User object at 0x...>
```

</div>
<div>

```python
from dataclasses import dataclass
from typing import ClassVar

@dataclass
class UserDataclass:
    nom: str
    prenom: str
    nombre_instance: ClassVar[int] = 0

    def __post_init__(self) -> None:
        UserDataclass.nombre_instance += 1

data = UserDataclass("Fabian", "Lara")
print(data)
# UserDataclass(nom='Fabian', ...)
```

</div>
</div>

`@dataclass` fournit un `__repr__` par défaut : il n'interdit aucune surcharge, `__str__` compris.

---

## Les deux annotations qui changent tout

**`ClassVar` - ce qui n'est pas un champ**

- `nombre_instance: ClassVar[int] = 0` se lit : *ceci n'est pas une donnée de l'objet, c'est une donnée de la classe*.
- Sans `ClassVar`, la dataclass en fait un **champ de plus**, exigé au constructeur - avec une valeur partagée depuis la création.

**`__post_init__` - le traitement d'après-construction**

- Appelée **après** que la dataclass a rempli les champs ; ne prend **que** `self`.
- Point de chute naturel : incrémenter un attribut de classe, calculer un champ dérivé, valider une valeur.

---

## Une dataclass protège-t-elle quoi que ce soit ?

Non.

- Le constructeur généré est **public** : il accepte n'importe quelle valeur : le type déclaré n'est pas vérifié.
- Et `str` accepte n'importe quelle chaîne, même vide. Une annotation **documente, elle ne valide pas**.
- Un champ déclaré `_mail` ou `__mail` ne rend pas pour autant l'accès privé effectif.

- Getters et setters restent la bonne pratique d'une classe écrite à la main : ils contrôlent ce qui entre.
- Dans une dataclass, `__init__`, `__repr__` et `__eq__` sont générés : il n'y a pas ce boilerplate à écrire.

Dès qu'une valeur doit être **contrôlée**, on revient à l'encapsulation : le champ reste privé, la règle vit dans un setter.

---
<!-- _class: exercise -->

## Exercices du chapitre

- **Exercice 2**

[Énoncés et corrections, chapitre 04](https://github.com/DiginamicAcademy/cours-python-orientee-objet/blob/main/04-les-dataclasses.md#exercices)

---

# 05 - Les exceptions

- Reconnaître une exception et savoir qu'elle est un objet d'une classe dédiée.
- Capturer avec `try` / `except`, avec ou sans message.
- Lever une exception explicite avec `raise`, au bon moment.
- Garantir une libération de ressource avec `finally`, nommer les exceptions usuelles.

---

## Une exception, c'est quoi ?

- Un **événement inattendu** ou une erreur qui **interrompt le cours normal** de l'exécution : erreur de syntaxe, division par zéro, ressource indisponible.
- Destiné à gérer des erreurs **imprévues**.
- **Non gérée, elle se propage** vers le haut jusqu'à être capturée ou que le programme s'arrête.

Gérer les exceptions, c'est gérer les erreurs proprement et continuer de fonctionner malgré les problèmes. Le programme ne doit pas mourir là-dessus - et il ne doit pas le cacher non plus.

---

## Les exceptions sont des classes

```python
try:
    resultat = 10 / 0
except ZeroDivisionError:
    print("Une erreur s'est produite : division par zéro.")
```

- Toutes les exceptions héritent d'`Exception`, qui hérite elle-même de `BaseException`.
- On capture une classe dérivant d'**`Exception`**, pas `BaseException` : celle-ci couvre aussi ce qui signale qu'il faut **arrêter** l'interpréteur.
- On utilise l'exception **la plus spécifique possible** : capturer `Exception`, c'est attraper tout et n'importe quoi.

---

## `except ... as` - récupérer le message

```python
try:
    resultat = 10 / 0
except ZeroDivisionError as e:
    print("Une erreur s'est produite :", e)
```

- L'exception est associée à une variable (nom libre, convention : un nom court).
- Le reste du bloc `try` est **ignoré** : la ligne suivante ne s'exécute pas.
- Si aucun `except` ne correspond au type levé, l'exception se propage à l'appelant.

---

## `raise` - lever une exception

```python
def diviser(a: float, b: float) -> float:
    if b == 0:
        raise ValueError("Le dénominateur ne peut pas être zéro.")
    return a / b
```

- Là où `try` / `except` **réagit** à une erreur, `raise` la **provoque**.
- C'est ce qui permet à une fonction de **refuser brutalement** des arguments invalides plutôt que de retourner une valeur douteuse.
- C'est aussi la réponse à `from_factory` qui renvoyait `None` : l'appelant ne peut pas oublier de tester un `None`.

---

## `finally` - dans tous les cas

```python
fichier = open("inexistant.txt", "w")
try:
    fichier.write("Hello!")
finally:
    fichier.close()
```

- S'exécute **quelle que soit la suite des événements**, exception levée ou non.
- Lieu du **nettoyage des ressources** : fermetures de fichiers, déconnexions de bases de données, libérations mémoire.
- Le chapitre 07 donnera sa forme condensée : `with open(...)`.

---

## Le filet de sécurité, et où placer le `try`

**`except Exception` comme filet :**

- Possible, pour rattraper une exception imprévue.
- À condition de la **logger** pour notifier le développeur : sinon vous cachez un problème qui en engendrera d'autres.

**Où placer le `try` :**

- Il doit couvrir **le moins de lignes possible**, pour ne pas capturer l'erreur d'une ligne voisine qui n'avait rien à voir.

---

## La hiérarchie : toutes les familles à connaître

| Famille | Les nommer |
|---|---|
| Signaux d'arrêt (dérivent de `BaseException`) | `SystemExit`, `KeyboardInterrupt`, `GeneratorExit` |
| Arithmétique | `ArithmeticError`, `ZeroDivisionError`, `OverflowError`, `FloatingPointError` |
| Accès à un élément | `LookupError`, `KeyError`, `IndexError`, `StopIteration`, `StopAsyncIteration` |
| Noms, attributs, imports | `NameError`, `UnboundLocalError`, `AttributeError`, `ImportError`, `ModuleNotFoundError` |
| Types et valeurs | `TypeError`, `ValueError`, `AssertionError`, `UnicodeError` |
| Système et fichiers | `OSError` (absorbe `IOError`, `EnvironmentError`, `WindowsError`), `FileNotFoundError`, `FileExistsError`, `PermissionError`, `IsADirectoryError`, `TimeoutError` |
| Exécution | `RuntimeError`, `RecursionError`, `NotImplementedError` |
| Code source | `SyntaxError`, `IndentationError`, `TabError` |

Les connaître évite de les réinventer et aide à choisir le `except` le plus précis.

---
<!-- _class: exercise -->

## Exercices du chapitre

- **Exercice 3**
- **Exercice 4**

[Énoncés et corrections, chapitre 05](https://github.com/DiginamicAcademy/cours-python-orientee-objet/blob/main/05-les-exceptions.md#exercices)

---

# 06 - Les design patterns

- Définir un design pattern et dire ce qu'il n'est pas : une bibliothèque, une recette.
- Reconnaître le Singleton et le pattern Strategy dans du code existant.
- Choisir entre instancier une classe directement et passer par une méthode de création.

---

## C'est quoi un design pattern ?

- Une **réponse générique** à un problème récurrent dans un contexte donné : une solution **réutilisable**, **éprouvée et documentée**.
- Origine architecture, années 1960 : des modèles récurrents dans les bâtiments et les villes, formalisés en **15 patterns** (« the grammar of architecture »).
- Années 1980-1990, adaptation au génie logiciel : le **GoF** (*Gang of Four*), un livre de **23 design patterns** POO.
- Un pattern offre un **langage commun** aux développeurs.

Ce n'est **pas** un morceau de code à copier : il décrit une **structure** et un **rôle**. Deux implémentations du même pattern peuvent peu se ressembler, pourvu qu'elles rendent le même service.

Catalogue en ligne : refactoring.guru, sans compte, se lit pattern par pattern.

---

## Singleton - une seule instance

```python
class SingletonClass:
    _instance = None

    def __new__(cls) -> "SingletonClass":
        if cls._instance is None:
            cls._instance = super(SingletonClass, cls).__new__(cls)
        return cls._instance
```

- Pattern **créationnel** : la classe est responsable de ne créer qu'une instance, maintenue dans un attribut de classe.
- L'astuce est dans `__new__` : elle **fabrique** l'objet **avant** que `__init__` ne le remplisse.
- Conséquence : `a is b` vaut `True`, et une modification faite par l'un est visible par l'autre.
- Cas d'usage : ressources partagées - connexion à une base, fichier de configuration. Délicat dès qu'un test veut repartir de zéro.

---

## Strategy - un algorithme interchangeable

```python
from abc import ABC, abstractmethod

class Livraison(ABC):
    """Contrat commun à toutes les livraisons."""

    @abstractmethod
    def cout(self, poids: float) -> float:
        pass


class Colissimo(Livraison):
    def cout(self, poids: float) -> float:
        return 4.90 + poids * 0.5


class RetraitMagasin(Livraison):
    def cout(self, poids: float) -> float:
        return 0.00
```

- Pattern **comportemental** : une famille d'algorithmes derrière un même contrat, choisie à l'exécution.
- Chaque stratégie concrète calcule à sa manière ; aucune ne connaît les autres.

---

## Strategy - le contexte délègue

```python
class Panier:
    def __init__(self, livraison: Livraison) -> None:
        self.livraison = livraison

    def total(self, poids: float) -> float:
        return self.livraison.cout(poids)  # délégation : la stratégie décide


panier = Panier(Colissimo())
print(panier.total(2))        # 5.90

panier.livraison = RetraitMagasin()  # on change d'algorithme, pas de classe
print(panier.total(2))        # 0.00
```

- Sans le pattern : la classe `Panier` empile les `if` et change à chaque transporteur ajouté.
- Ajouter un transporteur, c'est ajouter une classe : le panier ne bouge pas.
- Deux cas stables : un `if` reste plus simple.

---

## Ce chapitre ouvre deux patrons sur vingt-trois

| Pattern | Famille | Le problème qu'il règle |
|---|---|---|
| **Singleton** | créationnelle | une classe, une seule instance, accès global |
| **Strategy** | comportementale | une famille d'algorithmes à choisir à l'exécution |

Le GoF en compte 23, et le catalogue en déborde : Observer, Adaptateur, Itérateur, Décorateur, Prototype, Proxy. De quoi les reconnaître quand vous les croiserez dans du code existant, pas de les mémoriser ici.

---

# 07 - Les fichiers

Prérequis : chapitre 05

- Ouvrir un fichier avec le bon mode, et savoir ce que chaque lettre change.
- Garantir la fermeture avec `with`.
- Déplacer le curseur avec `seek()` et `tell()`, lire ligne par ligne.
- Expliquer l'encodage et la gestion universelle des fins de ligne.

Tant que les données vivent dans une variable, elles meurent avec le programme.

---

## Ouvrir un fichier

```python
fichier = open("fichier.txt", "r")
```

- `open()` renvoie un **file object** : une instance de `io.TextIOWrapper` (module `io`), en mode texte. Beaucoup de ses méthodes ne sont disponibles que selon le mode d'ouverture.
- **La variable** référence cet objet et doit être évocateur : `alias_texte_rapide`, `alias_ecriture`, `alias_lecture_ligne`.
- À ne jamais oublier : le `.close()` ou le `with`.

Les huit paramètres d'`open()` : **file** (chemin), **mode**, **buffering** (zone mémoire tampon), **encoding**, **errors** (erreurs d'encodage), **newline** (fins de ligne), **closefd** (descripteur - `False` = fermeture manuelle, déconseillé), **opener** (fonction personnalisée retournant un descripteur).

---

## Fermer un fichier

```python
fichier = open("chemin", "r")
# Traitement
fichier.close()

with open("chemin", "r") as fichier:
    # Traitement
    pass
# Le fichier est fermé ici, même si une exception a été levée dans le bloc
```

- Fermer **vide le buffer** : ce qui n'était pas encore écrit va sur le disque, et le **descripteur** est libéré.
- Oublier de fermer est une source fréquente de bugs : Python ne ferme pas tout seul, et une boucle finit à court de descripteurs.
- **`with` est la méthode recommandée** : c'est le `try` / `finally` du chapitre 05, en plus court.

---

## Le contexte du fichier

- Chemin **absolu** (complet), ou chemin **relatif au script qui l'appelle**.
- Le relatif est relatif au script **qui tourne** : avec un `main.py` qui lance un autre module, vous pouvez être amené à écrire `"../"` dans le chemin.
- L'astuce pour retrouver le dossier du fichier en cours, même importé depuis ailleurs :

```python
import os

os.path.dirname(os.path.abspath(__file__))
```

---

## Les modes d'ouverture, tous nommés

| Mode | Ce qu'il fait |
|---|---|
| `r` | lecture - `FileNotFoundError` si le fichier n'existe pas |
| `w` | écriture - crée le fichier, sinon **le vide** avant d'écrire |
| `a` | ajout - curseur **à la fin**, crée s'il manque, n'écrase jamais |
| `x` (donc `xb`) | création **exclusive** : écrit, mais n'écrase pas |
| `r+` | lit **et** écrit - pas d'ajout en fin sans déplacer le curseur, pas de création |
| `w+` | écrase, puis permet de relire ce qu'on vient d'écrire |
| `a+` | ajoute à la fin et permet de lire, avec création si nécessaire |
| `rb` | lecture **binaire** - un `b` s'ajoute à n'importe quel mode |
| `wt` | mode **texte** - le `t` est le comportement par défaut |

- Un chemin inexistant en `w` ou en `r` lève une `FileNotFoundError`.
- **Un `with` n'écrase pas un `with`** : ce qui vide le fichier, c'est le mode `w`, pas le bloc.

---

## `w+` en action, et l'objet fichier qui répond

```python
with open("chemin", "w+") as fichier:
    fichier.write("Hello !")
    fichier.seek(0)        # Le curseur revient au début du fichier
    print(fichier.read())  # Hello !
```

L'objet fichier sait ce qu'il est : `.filemode()` (`'r'`), `.closed`, `.writable()`, `.readable()`, `.seekable()`.

- Dans un bloc `with` ouvert en `r` : `closed` est `False`, `writable()` `False`, `readable()` `True`.
- Sert à **éviter des traitements inutiles** : tester `.readable()` avant de lire, plutôt que laisser l'opération échouer.

---

## Lire un fichier

```python
with open("chemin", "r") as fichier:
    line = fichier.readline()          # une ligne ; curseur sur la suivante

with open("chemin", "r") as fichier:
    for line in fichier.readlines():   # liste de chaînes, une par ligne
        print(line, end="")
```

- `readline()` **consomme** une ligne et avance le curseur.
- `readlines()` retourne une **liste de chaînes** - et chaque chaîne **conserve son `\n`**.
- Sans `end=""`, chaque ligne est suivie d'une ligne vide : c'est le détail le plus fréquent quand on lit des lignes pour la première fois.

---

## Se déplacer, écrire plusieurs lignes

```python
fichier.tell()    # position courante, en octets depuis le début
fichier.seek(0)   # le curseur repart au début

ma_liste = ["1\n", "2\n", "3\n"]
file = open("foo.txt", "w")
file.writelines(ma_liste)
file.close()      # sans fermeture, le buffer n'est pas garanti écrit
```

- La position de `tell()` se compte en **octets**, retours à la ligne compris : la valeur dépend de l'enregistrement du fichier.
- Le geste important est `seek(0)` : sans lui, pas de relecture d'un fichier déjà parcouru.
- `writelines()` écrit une itérable de chaînes **sans ajouter un seul retour à la ligne** : sans `\n` dans les chaînes, le fichier contient `123`.

---

## Encodage et fins de ligne

**L'encodage** - représenter des caractères par un code numérique ; il faut le **même** dans les deux sens.

- Par défaut : `locale.getpreferredencoding(False)` - il **diffère selon le système**.
- **Toujours préciser `encoding="utf-8"`**, sinon : `UnicodeDecodeError: 'charmap' codec can't decode byte 0x81 ...` chez le voisin seulement.

**Les fins de ligne** - un fichier n'est qu'une suite d'octets, avec des balises invisibles.

- `\n` (Linux, macOS), `\r\n` (Windows) ; Python convertit **automatiquement** la balise de l'autre système vers la sienne.
- Pour l'empêcher : `newline=""` - et voir alors `Bonjour:\r\n...` sous Windows, `Bonjour:\n...` sous Linux.
- Le mode écriture utilise `\n` par défaut.

---
<!-- _class: exercise -->

## L'exercice du chapitre

[L'exercice, chapitre 07](https://github.com/DiginamicAcademy/cours-python-orientee-objet/blob/main/07-les-fichiers.md#07-viii-exercice)

---

# 08 - Le CSV

Prérequis : chapitre 07

- Énoncer les règles qui font qu'un fichier est, ou n'est pas, un CSV valide.
- Lire un CSV avec `csv.reader` et avec `csv.DictReader`, et choisir l'un ou l'autre.
- Écrire un CSV avec `csv.writer` et `csv.DictWriter`, en-tête compris.
- Poser `delimiter`, `quotechar` et `newline` au bon moment.

Des lignes, des virgules, rien d'autre - c'est justement pour ça qu'il faut un module.

---

## Les règles d'or

**CSV** = Comma Separated Values (valeurs séparées par des virgules) : format brut, sans balises, pour des données tabulaires. Des **enregistrements**, des **champs** séparés par un **délimiteur**, et souvent une première ligne d'**en-tête**.

- Chaque enregistrement sur **une ligne**, séparée par une fin de ligne.
- Une ligne ne contient **que** des données : pas de texte avant, pas de texte après.
- Une ligne commence par une lettre ou un chiffre, jamais par un caractère spécial.
- Une ligne de commentaires commençant par `#` est autorisée.
- Le délimiteur est la **virgule** ; si votre texte contient des virgules, **changez de délimiteur**.

Voilà pourquoi on ne découpe pas un CSV à la main avec `split(",")` : une adresse avec une virgule, un texte avec un guillemet, et le fichier se lit mal chez le voisin.

---

## Ce que le module `csv` met sur la table

Cinq classes, dans la bibliothèque standard :

- **`csv.reader`** - lecture, une **liste** de cellules par ligne ;
- **`csv.DictReader`** - lecture, un **dictionnaire** par ligne, indexé par l'en-tête ;
- **`csv.writer`** - écriture ;
- **`csv.DictWriter`** - écriture depuis des dictionnaires, `fieldnames` imposés ;
- **`csv.Sniffer`** - devine le **délimiteur** et le **dialecte** (une série de paramètres pour un fichier CSV).

Deux paramètres essentiels : **`delimiter`** (d'une cellule à l'autre) et **`quotechar`** (entoure un champ qui contient un délimiteur).

Le fichier d'exemple du chapitre :

```text
Name,Department
John Doe,Sales
Jane Smith,Marketing
Mark Johnson,Engineering
```

---

## Lire un CSV

```python
with open('data.csv', newline='') as fichier:
    lecteur = csv.reader(fichier)
    next(fichier)                  # passe l'en-tête, si nécessaire
    for ligne in lecteur:
        print(ligne)               # ['John Doe', 'Sales']

with open('data.csv', mode='r', newline='') as fichier:
    lecteur = csv.DictReader(fichier)
    for ligne in lecteur:
        print(ligne)               # {'Name': 'John Doe', 'Department': 'Sales'}
```

- `reader` ne sait pas qu'une ligne est un en-tête : il la lit comme les autres. D'où `next(fichier)`, qui **retourne** la ligne consommée et avance le curseur.
- `DictReader` garde l'en-tête en mémoire : à privilégier dès qu'il y a plus de trois colonnes - `ligne["Department"]` se relit mieux que `ligne[1]`.
- Si une ligne a besoin d'être découpée à la main, vous avez ouvert le fichier avec `open()` seul.

---

## Écrire

```python
with open("data.csv", mode="w", newline="\n") as fichier:
    writer = csv.writer(fichier)
    writer.writerows([["nom", "prenom", "age"], ["jean", "michel", "22"]])

with open('data.csv', 'w', newline='') as fichier:
    champs = ['nom', 'age', 'ville']
    writer = csv.DictWriter(fichier, fieldnames=champs)

    writer.writeheader()
    writer.writerow({'nom': 'John Doe', 'age': 30, 'ville': 'New York'})
    writer.writerows([{'nom': 'Mark', 'age': 25, 'ville': 'Paris'}])
```

- `csv.writer` émet `\r\n` par défaut, et le mode texte convertit le `\n` : **fins de ligne doublées** sans `newline`.
- `DictWriter` prend `fieldnames` explicitement : vous décidez de l'ordre des colonnes, `writeheader()` écrit l'en-tête avec.
- Une cellule contenant `Doe, John` est **entourée de guillemets** par le module - il ne modifie jamais la donnée.

---
<!-- _class: exercise -->

## L'exercice du chapitre

[L'exercice, chapitre 08](https://github.com/DiginamicAcademy/cours-python-orientee-objet/blob/main/08-le-csv.md#08-vii-exercice)

---

# 09 - Le JSON

Prérequis : chapitres 07 et 08

- Lire et écrire du JSON depuis une chaîne (`dumps` / `loads`) et depuis un fichier (`dump` / `load`).
- Nommer les correspondances de types entre Python et JSON, et leurs limites.
- Sérialiser une classe que vous avez écrite, avec un `to_dict` et un `from_dict`.
- Enchaîner chargement au démarrage et sauvegarde à chaque modification.

Ce chapitre ferme la boucle : c'est ce qui fait survivre vos objets à la fin du programme.

---

## C'est quoi le JSON ?

**JSON** - JavaScript Object Notation : un format léger pour stocker et échanger des données entre applications, lisible par un humain, générable par une machine.

```json
{
  "nom": "John",
  "prenom": "Doe",
  "age": 30
}
```

- Comparé au CSV, le JSON accepte **l'imbrication** : un objet peut contenir une liste d'objets, qui contient elle-même un objet.
- C'est ce qui le rend capable de représenter un **modèle objet**, et pas seulement un tableau.

---

## Une chaîne : `dumps` et `loads`

```python
import json

data = {"nom": "John", "prenom": "Doe", "age": 30}
json_data = json.dumps(data)
print(json_data)  # {"nom": "John", "prenom": "Doe", "age": 30}

json_str = '{"nom": "Alice", "prenom": "Smith", "age": 25}'
python_data = json.loads(json_str)
print(python_data)  # {'nom': 'Alice', 'prenom': 'Smith', 'age': 25}
```

- **Sérialisation** : convertir des données en JSON. **Désérialisation** : l'inverse, JSON réutilisable en Python.
- Le **`s`** de `dumps` et `loads` veut dire **string** : ces deux méthodes manipulent des chaînes en mémoire, pas des fichiers.
- Le type du résultat compte : `dumps` renvoie une `str`, `loads` consomme une `str` - jamais un objet fichier ouvert.

---

## Un fichier : `dump` et `load`

```python
with open("data.json", "w") as fichier_json:
    json.dump({"nom": "John", "prenom": "Doe", "age": 30}, fichier_json, indent=4)

with open("data.json", "r") as fichier_json:
    contenu = json.load(fichier_json)
print(contenu["prenom"])  # Doe
```

- Sans le `s`, les méthodes travaillent directement sur un **objet fichier** (chapitre 07).
- `indent=4` rend le fichier lisible : sans lui tout tient sur une ligne, parfaitement valide et parfaitement illisible.
- Fichier absent → `FileNotFoundError`. Un programme qui démarre doit gérer le **premier lancement**.

---

## Huit types traversent sans rien faire

| Type Python | Exemple Python | Exemple JSON | Type JSON |
|---|---|---|---|
| `int` | `42` | `42` | Number |
| `float` | `3.14159` | `3.14159` | Number |
| `str` | `"hello"` | `"hello"` | String |
| `bool` | `True` | `true` | Boolean |
| `None` | `None` | `null` | Null |
| `list` | `[1, 2, 3]` | `[1, 2, 3]` | Array |
| `tuple` | `(1, 2, 3)` | `[1, 2, 3]` | Array |
| `dict` | `{"a": 1}` | `{"a": 1}` | Object |

Deux détails qui surprennent à la relecture : le **tuple** ressort en **liste** (le JSON n'a pas de tuple, l'information est perdue) ; les **clés** doivent être des chaînes, donc `{1: "a"}` ressort `{"1": "a"}`.

---

## Ce que `json` refuse par défaut

Pas d'équivalent JSON pour : `set`, `complex`, `datetime`, `Decimal`, `bytes`, et **vos classes**.

```text
TypeError: Object of type set is not JSON serializable
```

Trois issues, de la plus simple à la plus propre :

- convertir **avant** de sérialiser (`list(mon_ensemble)`, `str(ma_date)`, `float(mon_decimal)`) ;
- passer un `default=` à `json.dumps` (`default=str` suffit pour dépanner) ;
- écrire soi-même la représentation de **ses** classes - c'est la suite, et le programme de l'exercice.

Un objet sérialisé via `str(ma_date)` revient **en chaîne** : le JSON ne se souvient pas du type d'origine.

---

## Sérialiser ses propres objets

```python
class Livre:
    def __init__(self, titre: str, auteur: str, annee_publication: int) -> None:
        self.titre = titre
        self.auteur = auteur
        self.annee_publication = annee_publication

    def to_dict(self) -> dict:
        return {
            "titre": self.titre,
            "auteur": self.auteur,
            "annee_publication": self.annee_publication,
        }

    @classmethod
    def from_dict(cls, donnees: dict) -> "Livre":
        return cls(donnees["titre"], donnees["auteur"], donnees["annee_publication"])
```

- Le pont standard est un aller-retour **objet ↔ dictionnaire** : `json` ne connaît que ses huit types.
- `to_dict` expose ce que l'objet accepte de montrer ; `from_dict` en `@classmethod` reconstruit - une classe fille hérite de la méthode sans la réécrire.
- **Un fichier, un contrat** : le JSON produit devient l'entrée du lancement suivant. Un nom de clé changé, c'est un changement cassant - `donnees.get("disponible", True)` plutôt que `donnees["disponible"]`.

---
<!-- _class: exercise -->

## Exercices du chapitre

- **Exercice 5**
- **Exercice 6**

[Énoncés et corrections, chapitre 09](https://github.com/DiginamicAcademy/cours-python-orientee-objet/blob/main/09-le-json.md#exercices)

---

## Travail pratique - ce sur quoi vous serez jugé

- **Encapsulation stricte** partout : attributs `__privés`, lecture par `@property`, écriture seulement là où un setter le permet. Une valeur refusée se traite par `raise`, jamais par un `print` qui laisse l'objet à moitié construit.
- **Une dataclass est un cas particulier, assumé** : ses champs sont son API de construction. Mais une donnée sensible ne doit jamais sortir de l'objet - le mot de passe de connexion ne doit jamais apparaître dans un `print`.
- **Un fichier par exercice** (`exercice1.py` ... `exercice4.py`), exécutable tel quel, avec sa démonstration dans un bloc `if __name__ == "__main__":`, dans l'ordre demandé.
- **Conservez les noms imposés** : classes, attributs, méthodes - ce sont eux qui sont vérifiés. Fichiers en UTF-8, accents compris.
- L'exercice 4 crée lui-même son `data/movies.json` : ne le joignez pas au rendu, ne l'écrivez pas à la main.

Un fichier qui ne démarre pas ne peut pas être corrigé : lancez chaque script avant de le rendre. La répartition des points est donnée au moment du rendu.

---

## Le cours en dix lignes

- Une classe décrit, un objet existe : `__init__` remplit `self`, les méthodes portent le comportement.
- Trois sortes de méthodes : `self` pour l'objet, `cls` pour la classe, `@staticmethod` pour l'utilitaire.
- Une donnée sensible se protège : `__privé`, `@property`, et un setter qui **lève** une exception.
- Une classe abstraite apparaît quand **deux** classes se répètent - pas avant. `ABC` + `@abstractmethod`.
- Une dataclass stocke des données et génère `__init__`, `__repr__`, `__eq__` ; `ClassVar` pour ce qui n'est pas un champ.
- Une valeur refusée est une exception : la plus précise possible, avec un message qui dit ce qui n'allait pas.
- Trois patterns à reconnaître : **Singleton** (un seul exemplaire), **Factory** (une seule façon de créer), **Strategy** (le comportement se choisit à l'exécution).
- Un fichier s'ouvre avec le bon mode et se referme : `with`, `encoding=`, `newline=`.
- Le CSV transporte un tableau de chaînes ; le JSON transporte un modèle, imbriqué.
- Une classe ne se sérialise pas toute seule : `to_dict`, `from_dict`, et un fichier traité comme un contrat.

Tout le vocabulaire est dans l'annexe `A-Glossaire-et-ressources.md`.

---

<!-- _class: lead -->

# Merci

## Python orienté objet - du script à la conception

Ce que vous emportez : décrire, protéger, abstraire, persister.

- Le TP de clôture vous attend : une entreprise, ses clients, ses comptes.
- Les chapitres, les exercices corrigés et le glossaire restent ouverts après la formation.
- Bon code, et à la prochaine étape du parcours.
