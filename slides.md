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
paginate: true
header: "Python orienté objet — du script à la conception"
footer: "![height:20px](assets/Logo-diginamic-color-blk.png)"
---

<!-- _class: lead -->

# Python orienté objet

## Du script à la conception

Deux journées · neuf chapitres · un TP de clôture

---

<!-- _class: statement -->

> **Un programme qui « marche » n'est pas un programme réussi.**

---

## Ce que ces deux journées viennent chercher

- Vous savez écrire à l'impérative : variables, fonctions, conditions, boucles.
- Cela suffit tant qu'un programme tient dans un fichier.
- Quand le code est repris six mois plus tard, ce n'est pas la syntaxe qui manque : c'est la structure.
- La question d'un développeur après chaque modification : est-ce que je peux encore comprendre, étendre et corriger ce code sans tout casser ?

---

## Le parcours en deux jours

| | Les chapitres | Ce que vous savez faire le soir |
|---|---|---|
| **Jour 1** | 01 à 05 · ≈ 300 min | écrire une classe, l'encapsuler, organiser une hiérarchie, lever et capturer une exception |
| **Jour 2** | 06 à 09 · ≈ 205 min | reconnaître trois design patterns, lire et écrire fichiers, CSV et JSON, persister une classe |

- Le chapitre 01 code peu : il pose le vocabulaire que les huit suivants utilisent.
- Les exercices sont dans les chapitres, là où la notion est enseignée.
- Un TP de clôture reprend tout le programme sur un seul contexte, page blanche.

---

<!-- _class: section -->

# Jour 1

## Poser les bases de l'objet

≈ 300 min

---

## Agenda du jour 1

| Min | Ce qui se joue |
|---|---|
| 30 | Chapitre 01 - Concepts et principes de programmation : SOLID, KISS, DRY, YAGNI, Demeter |
| 45 | Chapitre 02 - Les briques de base : classe, constructeur, propriétés, méthodes, méthodes magiques |
| 50 | Chapitre 02 - Atelier « La classe Animal, pas à pas », étapes 1 à 6 |
| 45 | Chapitre 03 - Concepts avancés : héritage, super(), encapsulation, propriétés, classes abstraites |
| 20 | Chapitre 03 - Atelier : Animal, étapes 7 à 11, rejouées avec l'héritage |
| 45 | Chapitre 04 - Les dataclasses |
| 65 | Chapitre 05 - Les exceptions |

Pauses de 10 à 15 min par demi-journée, méridienne 12:30-13:30. Découpage conseillé, pas un horaire imposé : les supports restent ouverts.

---

# 01 - Concepts et principes de programmation

≈ 30 min · Prérequis : le cours Python impératif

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

## Les cinq principes SOLID

- **S** - Single Responsibility : une classe ne doit avoir qu'un seul rôle.
- **O** - Open/Closed : extensible sans être modifié.
- **L** - Liskov Substitution : une classe fille doit pouvoir remplacer sa mère sans altérer le comportement.
- **I** - Interface Segregation : mieux vaut plusieurs petites interfaces qu'une grosse avec des méthodes inutiles.
- **D** - Dependency Inversion : on dépend des abstractions, pas des détails.

Ces cinq principes ne s'appliquent pas d'un coup, ni au détriment de la lisibilité : ils servent de boussole quand un code résiste aux modifications.

---

## Quatre autres principes essentiels

- **KISS** - Keep It Simple, Stupid : la simplicité est une force.
- **DRY** - Don't Repeat Yourself : une correction se fait à un seul endroit.
- **YAGNI** - You Aren't Gonna Need It : n'ajoutez que ce qui est nécessaire.
- **La loi de Demeter** : une classe ne parle qu'à ses proches collaborateurs.

Ils se repèrent à l'œil dans un code : une ligne recopiée trois fois (DRY), un paramètre jamais lu (YAGNI), une méthode qui traverse quatre objets pour une valeur (Demeter), une fonction de 200 lignes (KISS).

---

<!-- _class: exercise -->

## Atelier (6 min) - des verbes aux noms

Un script que vous avez écrit en cours impératif : une calculatrice, un gestionnaire de notes, un jeu de devinettes. Sans ouvrir l'éditeur, répondez en trois lignes.

- Quelles **entités** ce programme manipule-t-il ?
- Quelles **données** chaque entité porte-t-elle ?
- Qu'est-ce qu'elle **sait faire** ?

> Passer des verbes aux noms, c'est le premier pas de la conception objet.

**Qui corrige** : formateur, deux ou trois volontaires au tableau. Rien n'est noté.

---

# 02 - Programmation orientée objet : les briques de base

≈ 95 min · 35 min de lecture, 50 min d'atelier

- Écrire une classe Python avec un constructeur `__init__` et des méthodes.
- Distinguer propriété d'instance, propriété statique, attribut de classe.
- Choisir entre méthode d'instance, méthode statique et méthode de classe.
- Personnaliser l'affichage et la comparaison avec `__str__` et `__eq__`.

---

## De quoi parle-t-on ?

- La **POO** est un paradigme : une abstraction des éléments du programme en **objets**, possédant des **propriétés** et des **méthodes**.
- On crée des **classes**, modèles des objets, qui une fois **instanciés** partagent propriétés et méthodes.
- Un objet est une **instance** d'une classe : la classe décrit, l'objet existe.

---

## Créer une classe

```python
class User:
    nom = "Lama"
    prenom = "Serges"

print(User.prenom)  # L'opérateur . est l'opérateur d'appartenance
```

- Affiche `Serges`.
- Aucun objet n'a encore été créé : `nom` et `prenom` appartiennent à la **classe** elle-même.

---

## Le constructeur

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

- `__init__` est appelée à chaque fois qu'on instancie la classe.
- `self` est défini dans la classe mais représente **l'objet en cours**.
- Un même patron, une multitude d'objets aux propriétés différentes.

---

## Les méthodes

```python
class User:
    def __init__(self, nom: str, prenom: str):
        self.nom = nom
        self.prenom = prenom

    def get_full_name(self):
        print(f"Utilisateur {self.nom.upper()} {self.prenom.capitalize()}")

user1 = User("Doe", "john")
user1.get_full_name()  # Utilisateur DOE John
```

- Une méthode est une fonction définie dans la classe, partagée par tous les objets.
- Une méthode qui ne retourne rien s'appelle **sans** `print()` autour : on verrait le message puis `None`.

---

## Les propriétés statiques

```python
class User:
    nombre_instance = 0  # Propriété statique de la classe

    def __init__(self, nom: str, prenom: str):
        User.nombre_instance += 1  # appartient à User, pas à self
        self.nom = nom
        self.prenom = prenom

user1 = User("Doe", "john")
user2 = User("Hotton", "Robin")

print(User.nombre_instance)  # 2
```

Le point à retenir tient en une ligne : on incrémente `User.nombre_instance`.

### Le piège : `self.nombre_instance`

- `self.nombre_instance += 1` **lit** la valeur de la classe puis **écrit sur l'instance**.
- Chaque objet se retrouve avec son propre compteur à 1 : `User.nombre_instance` ne bouge plus.

**Correction : formateur.** La distinction propriété d'instance / propriété de classe est la source de la moitié des bugs de ce chapitre.

---

## Les méthodes statiques

```python
class User:
    nombre_instance = 0

    def __init__(self, nom: str, prenom: str):
        User.nombre_instance += 1
        self.nom = nom
        self.prenom = prenom

    @staticmethod
    def get_instance_count():
        print(f"Le nombre d'instance est {User.nombre_instance}")

john = User("Doe", "john")
john.get_full_name()       # méthode d'objet depuis l'objet
User.get_instance_count()  # méthode statique depuis la classe
```

Une méthode statique ne reçoit **ni `self`, ni `cls`**.

---

## Les méthodes de classe

```python
class User:
    # ... constructeur et méthodes vus juste avant

    @classmethod
    def create_zizou(cls):
        return cls("Zidane", "Zinédine")

zizou = User.create_zizou()
print(zizou.__dict__)  # {'nom': 'Zidane', 'prenom': 'Zinédine'}
```

- `cls` est la classe sur laquelle on appelle la méthode : jamais un objet.
- Une factory peut ainsi écrire `return cls(...)` sans connaître le nom littéral de la classe, et le réutiliser depuis une classe fille.
- En général : `@staticmethod` pour les propriétés statiques, `@classmethod` pour les **factories**.

---

## Deux méthodes magiques : `__str__` et `__eq__`

<div class="cols-2">
<div>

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

`__str__` régit l'objet quand il est printé ou converti en chaîne. Sans elle, ni `__repr__` : `<__main__.User object at 0x...>`.

</div>
<div>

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

print(squeezie == zerator)  # True : 10 000 000 abonnés chacun
```

Sans `__eq__`, Python compare l'**identité** des objets : `__eq__` remplace cette règle par la vôtre.

</div>
</div>

---

<!-- _class: exercise -->

## Exercice 1 - La classe Animal, pas à pas (50 min)

Créer une classe `Animal` en Python et explorer les concepts de la POO, en onze étapes. Les notions des étapes 7 à 11 sont vues au chapitre 03 : **étapes 1 à 6 aujourd'hui**.

<div class="media-reduit">

![Aperçu du résultat attendu à la fin des onze étapes](assets/animal-etape-11.png)

</div>

---

<!-- _class: exercise -->

## Animal - étapes 1 et 2

<div class="cols-2">
<div>

**1. Création de la classe**

- Créez une classe `Animal`.

**2. Le constructeur**

- Ajoutez `__init__` avec deux attributs : `nom` et `age`.

</div>
<div>

![Étape 1](assets/animal-etape-01.png)

</div>
</div>

<div class="cols-2">
<div>

Deux briques déjà vues : la classe comme patron, le constructeur appelé à chaque instanciation.

</div>
<div>

![Étape 2](assets/animal-etape-02.png)

</div>
</div>

---

<!-- _class: exercise -->

## Animal - étapes 3 et 4

<div class="cols-2">
<div>

**3. Méthode**

- Ajoutez une méthode `crier`, vide pour le moment.

**4. Propriété statique**

- Ajoutez `population`, initialisée à zéro.

</div>
<div>

![Étape 3](assets/animal-etape-03.png)

</div>
</div>

<div class="cols-2">
<div>

`population` s'incrémente sur la classe, jamais sur `self`.

</div>
<div>

![Étape 4](assets/animal-etape-04.png)

</div>
</div>

---

<!-- _class: exercise -->

## Animal - étapes 5 et 6

<div class="cols-2">
<div>

**5. Méthode statique**

- Ajoutez `nombre_animaux` : renvoie le nombre total d'animaux créés.

**6. Méthode magique**

- Ajoutez `__str__` : `Nom (Âge ans)`.

</div>
<div>

![Étape 5](assets/animal-etape-05.png)

</div>
</div>

<div class="cols-2">
<div>

`@staticmethod` : pas de `self`, mais un entier en sortie.

</div>
<div>

![Étape 6](assets/animal-etape-06.png)

</div>
</div>

---

<!-- _class: correction -->

## Animal - qui corrige les étapes 1 à 6

- **Binômes** : on compare son `Animal` avec celui du binôme d'à côté.
- **Formateur** : passe dans les rangs, tranche les désaccords sur `population` et `self`.
- Le code n'est pas projeté avant la fin de l'atelier : les huit points de contrôle de l'énoncé sont les critères.

Quatre choses à vérifier avant d'ouvrir la correction du support :

- `population` incrémentée **au niveau de la classe**, pas de `self`.
- `nombre_animaux` décorée `@staticmethod` et renvoie un entier.
- `print(mon_animal)` affiche la description demandée.
- La classe a bien un constructeur à deux paramètres et une méthode `crier`.

---

# 03 - Programmation orientée objet : concepts avancés

≈ 65 min · 40 min de lecture, 20 min d'atelier

Quatre notions transforment une collection de classes en architecture.

- **L'héritage** pour ne pas répéter.
- **La visibilité et l'encapsulation** pour protéger.
- **La surcharge** pour adapter.
- **L'abstraction** pour imposer un contrat.

Chacune a son utilité, et chacune son piège.

---

## L'héritage

```python
class User:
    def __init__(self, nom: str, prenom: str):
        self.nom = nom
        self.prenom = prenom

    def get_full_name(self):
        print(f"Utilisateur {self.nom.upper()} {self.prenom.capitalize()}")

# La classe Admin dérive de la classe mère
class Admin(User):
    def __init__(self, nom: str, prenom: str):
        super().__init__(nom, prenom)  # Appel du constructeur de la classe mère
        self.admin = True              # Propriété spécifique à la classe Admin

admin = Admin("Clooney", "Georges")
admin.get_full_name()  # méthode de la classe mère accessible depuis la fille
```

`super()` représente la classe mère.

---

## Ce que l'héritage donne, et ce qu'il ne donne pas

- Les classes filles **héritent** des propriétés et méthodes accessibles de la mère.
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
    name: str        # propriété en public    (par défaut)
    _age: int        # propriété en protected (convention => accessibilité public)
    __solde: float   # propriété en private   (effectif)
```

Seul `__` a un effet réel : `_` n'est qu'une convention.

---

## Le name mangling

```python
user = User("Pitt", "Brad")
print(user._User__nom)   # Fonctionnera mais mauvaise pratique
print(user.__nom)         # Soulèvera une erreur : la propriété est privée
```

- Python **renomme** `__nom` en `_User__nom` : c'est le name mangling.
- L'attribut n'est donc pas invisible, il est **pénalisé** : y accéder est possible et se signale.
- Un `private` en Python est une barrière sociale, pas une barrière de sécurité.

---

## L'encapsulation

Rendre les propriétés `private` et ne permettre l'accès et le changement que par des méthodes : les `getters` et les `setters`.

```python
class User:

    def __init__(self, nom: str, prenom: str):
        self.__nom = nom
        self.__prenom = prenom

    # Getter & setter => propriété en lecture/écriture
    @property
    def nom(self):
        return self.__nom

    @nom.setter
    def nom(self, valeur):
        self.__nom = valeur

    # Getter sans setter => propriété en lecture seule
    @property
    def prenom(self):
        return self.__prenom
```

---

## Les deux décorateurs, et leur piège

- `@property` : déclare une méthode utilisable **comme une propriété`. C'est la bonne pratique Python pour un getter.
- `@nom.setter` : modifie la valeur en appelant la méthode comme une propriété.

**Le piège, dans le corps du setter :**

```python
    @nom.setter
    def nom(self, valeur):
        self.nom = valeur   # rappelle le setter lui-même, sans fin
```

On affecte **l'attribut caché** (`self.__nom`), jamais la propriété : sinon `RecursionError`.

---

## Contraindre à la création

```python
class User:

    def __init__(self, nom: str):
        self.nom: str = nom  # Appel du setter

    @property
    def nom(self):
        return self.__nom

    @nom.setter
    def nom(self, valeur):
        if not isinstance(valeur, str) or len(valeur) < 2:
            raise ValueError("Le nom doit être une chaîne de caractères d'au moins 2 caractères.")
        self.__nom = valeur
```

- Les validations vivent dans les **setters**.
- `self.nom = nom` dans le constructeur, et non `self.__nom = nom` : la règle court à la **création**, pas seulement aux modifications suivantes.

---

## La surcharge

Surcharger une méthode de la classe mère, c'est la **redéfinir dans la classe fille** pour modifier son comportement.

```python
class Admin(User):
    # ... __init__ avec super().__init__(nom, prenom)

    # Surcharge de la méthode de la classe mère
    def get_full_name(self):
        print(f"{super().get_full_name()}, admin={self.admin}")

admin = Admin("Clooney", "Georges")
admin.get_full_name()
```

Sortie réelle : `Admin: nom=CLOONEY, prenom=Georges` puis `None, admin=True`.

### Pourquoi `None` dans la sortie ?

- La mère **affiche** et ne **retourne** rien : `super().get_full_name()` affiche la première ligne, puis vaut `None` dans la chaîne formatée.
- C'est le piège du chapitre 02, version héritage. Pour rendre l'exemple propre : la mère **retourne** une chaîne, l'appelant décide de l'afficher.

Une méthode qui rend un service doit retourner quelque chose ; une méthode qui affiche ne se réutilise pas dans une expression.

---

## L'abstraction

```python
from abc import ABC, abstractmethod

class Utilisateur(ABC):
    def __init__(self, nom, prenom):
        self.nom = nom
        self.prenom = prenom

    @abstractmethod
    def afficher_nom_complet(self):
        pass

class Admin(Utilisateur):
    def afficher_nom_complet(self):
        return f"Administrateur {self.nom.upper()} {self.prenom.capitalize()}"
```

Obligatoire : hériter de `ABC` **et** au moins une méthode décorée `@abstractmethod`.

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

## Atelier (20 min) - Animal, étapes 7 et 8

<div class="cols-2">
<div>

**7. Héritage**

- `class Chien(Animal)` : vérifiez que `Chien("Rex", 3)` fonctionne sans réécrire le constructeur.

**8. Encapsulation**

- Passez `_nom` et `_age` en protected, avec getters et setters.
- Vérifiez que `animal._nom` reste atteignable : `_` n'est qu'une convention.

</div>
<div>

![Étape 7](assets/animal-etape-07.png)

![Étape 8](assets/animal-etape-08.png)

</div>
</div>

---

<!-- _class: exercise -->

## Animal, étapes 9 et 10

<div class="cols-2">
<div>

**9. Surcharge**

- Dans `Chien`, surchargez `crier` : elle doit renvoyer `Woof!`.

**10. Abstraction**

- `Animal` doit être abstraite, car `crier` est définie avec `pass`.
- Une sous-classe qui ne la redéfinit pas ne s'instancie plus.

</div>
<div>

![Étape 9](assets/animal-etape-09.png)

![Étape 10](assets/animal-etape-10.png)

</div>
</div>

---

<!-- _class: exercise -->

## Animal, étape 11 - la méthode de classe

<div class="split">
<div class="split-media">

![Étape 11](assets/animal-etape-11.png)

</div>
<div>

**11. Méthode de classe**

- `from_factory` dans `Chien` : ne crée l'objet que si le nom fait au moins 3 caractères **et** si l'âge est supérieur à 0.

</div>
</div>

**Qui corrige** : binômes sur les cinq points de l'atelier, formateur pour trancher la `TypeError` attendue sur `Animal("Bob", 4)`.

Deux manques assumés de la correction du chapitre 02, à corriger chez vous : l'âge n'est pas validé (déplacez la règle dans le setter `age`), et `from_factory` retourne `None` - lever une exception est plus robuste, chapitre 05.

---

# 04 - Les dataclasses

≈ 45 min · 15 min de lecture, 25 min d'atelier

- Reconnaître le cas d'usage : une classe portée par ses données.
- Écrire une dataclass annotée, avec une valeur par défaut et une propriété de classe.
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
                 prenom: str):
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

    def __post_init__(self):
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
- Point de chute naturel : incrémenter une propriété de classe, calculer un champ dérivé, valider une valeur.

---

## Une dataclass protège-t-elle quoi que ce soit ?

Non.

- Le constructeur généré est **public** : il accepte n'importe quelle valeur conforme au type déclaré.
- Et `str` accepte n'importe quelle chaîne, même vide. Une annotation **documente, elle ne valide pas**.
- Un champ déclaré `_mail` ou `__mail` ne rend pas pour autant l'accès privé effectif.

Dès qu'une valeur doit être **contrôlée**, on revient à l'encapsulation : le champ reste privé, la règle vit dans un setter.

---

<!-- _class: exercise -->

## Exercice 1 - Gestion de contacts en dataclasses (25 min)

**MVP - création des dataclasses.**

- Dataclass `Contact` (dans `contact.py`) : `nom`, `prenom`, `mail`, `telephone`.
- Dataclass `Groupe` (dans `groupe.py`) : `nom_groupe` et une `liste_contacts`.
- Fonctions pour ajouter un contact, en supprimer un, lister ceux du groupe.
- Un `main.py` pour créer vos objets et tester, comme dans l'exercice du chapitre 02.

**Bonus** - adresse e-mail valide et numéro de téléphone au bon format : avec `re`, ou en vérifiant simplement le `@` et le `.`.

---

<!-- _class: exercise -->

## Contact et Groupe - les améliorations

- Rechercher un contact par nom ou par adresse e-mail, afficher ses informations.
- Empêcher l'ajout si un contact porte déjà le même nom ou le même mail.
- Supprimer un contact de la liste.
- *(Optionnel)* Exporter et importer la liste en CSV : c'est le chapitre 08, faites-le d'abord avec ce que vous savez déjà faire sur les fichiers.

**Critères avant d'ouvrir la correction** : deux groupes ne partagent pas la même liste ; supprimer un contact absent ne fait pas planter le programme ; un mail sans `@` est refusé avec un message lisible.

---

<!-- _class: correction -->

## Contact et Groupe - correction

```python
    @property
    def mail(self) -> str:
        return self._mail

    @mail.setter
    def mail(self, new_mail) -> None:
        pattern = r"^[a-zA-Z0-9._-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$"
        if re.match(pattern, new_mail):
            self._mail = new_mail      # l'attribut caché, jamais self.mail
        else:
            print("Le mail n'est pas valide.")
```

- **Qui corrige** : formateur sur le setter (l'erreur la plus fréquente de tout le cours), binômes sur le reste.
- `supprimer_contact` de la correction utilise `list.index()` : contact absent = `ValueError`. Le chapitre suivant y répond.
- `Groupe("groupe", [])` : la liste est passée à la création, c'est ce qui évite de la partager entre toutes les instances.

---

# 05 - Les exceptions

≈ 65 min · 25 min de lecture, 35 min d'atelier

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
def diviser(a, b):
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

## Exercice 1 - Une calculatrice qui ne plante pas (15 min)

Une fonction `calculatrice(nombre1, nombre2, operation)` :

- dans un bloc `try`, effectuez l'opération demandée (`+`, `-`, `*`, `/`) et **retournez** le résultat ;
- si une exception se produit, capturez-la et retournez un message d'erreur approprié ;
- appelez-la hors du `try` avec différentes valeurs, affichez le résultat ou le message.

```python
resultat = calculatrice(5, 2, "+")   # Résultat attendu : 7
print(resultat)

resultat = calculatrice(10, 0, "/")  # "Division par zéro impossible."
print(resultat)
```

---

<!-- _class: correction -->

## Calculatrice - correction et ses trois lectures

```python
    elif operator == "/":
        return a / b  # lève ZeroDivisionError si b == 0
    else:
        print("Erreur : Veuillez entrer une opération valide.")
except ZeroDivisionError as zero_division_exception:
    print(zero_division_exception)
```

- La division par zéro n'est **pas** testée à la main : on laisse `a / b` lever, et on capture.
- `float(input(...))` est l'autre source d'erreur : une saisie non numérique lève une `ValueError`.
- **Le piège de `if resultat:`** : sur `5 - 5`, la condition est fausse et rien ne s'affiche. Écrivez `if resultat is not None:`.

**Qui corrige** : formateur sur le troisième point, binômes sur le reste.

---

<!-- _class: exercise -->

## Exercice 2 - Une exception personnalisée (20 min)

Créer `ValeurNegativeException`, levée chaque fois qu'une valeur négative est rencontrée.

- Une classe qui **hérite d'`Exception`**, un constructeur qui prend un message et appelle celui de la classe de base.
- Le message doit décrire clairement l'erreur : « La valeur ne peut pas être négative. ».
- Une fonction `verifier_valeur(nombre)` : si le nombre est négatif, **levez** l'exception ; sinon affichez que la valeur est valide.
- Testez, puis capturez l'exception et affichez son message.

```python
try:
    verifier_valeur(10)  # Valeur valide
    verifier_valeur(-5)  # Cette ligne devrait lever une exception
except ValeurNegativeException as e:
    print(e)
```

---

<!-- _class: correction -->

## Exception personnalisée - correction

```python
class ValeurNegativeException(Exception):
    def __init__(self, message="Une erreur personnalisée s'est produite."):
        super().__init__(message)


def verifier_valeur(valeur):
    if valeur < 0:
        raise ValeurNegativeException()
    else:
        print(valeur)  # affiche la valeur valide
```

- Écart assumé de la correction : l'énoncé veut « La valeur ne peut pas être négative. ». Passez-le au `raise`, ou changez la valeur par défaut du constructeur.
- `raise` interrompt immédiatement le `try` : ni le `else`, ni la ligne suivante ne s'exécutent.
- Sans hériter d'`Exception`, le `raise` échoue en `TypeError`. **Le message fait partie de l'API de l'exception.**

---

<!-- _class: section -->

# Jour 2

## Du patron de conception au fichier persisté

≈ 205 min de chapitres, puis le travail pratique

---

## Agenda du jour 2

| Min | Ce qui se joue |
|---|---|
| 60 | Chapitre 06 - Les design patterns : Singleton, State, Factory Method |
| 60 | Chapitre 07 - Les fichiers : les modes d'ouverture, `with`, lire et écrire |
| 30 | Chapitre 08 - Le CSV : lire et écrire ligne à ligne, le module `csv` |
| 55 | Chapitre 09 - Le JSON : `dump`, `load`, persister une classe |
| 120 | Travail pratique de clôture : entreprise et comptes, en autonomie |

---

# 06 - Les design patterns

≈ 60 min · 25 min de lecture, 30 min d'atelier

- Définir un design pattern et dire ce qu'il n'est pas : une bibliothèque, une recette.
- Reconnaître le Singleton et le pattern State dans du code existant.
- Écrire une factory avec `@classmethod` qui refuse les paramètres invalides.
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

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super(SingletonClass, cls).__new__(cls)
        return cls._instance
```

- Pattern **créateur** : la classe est responsable de ne créer qu'une instance, maintenue dans une variable globale (statique).
- L'astuce est dans `__new__` : elle **fabrique** l'objet **avant** que `__init__` ne le remplisse.
- Conséquence : `a is b` vaut `True`, et une modification faite par l'un est visible par l'autre.
- Cas d'usage : ressources partagées - connexion à une base, fichier de configuration. Délicat dès qu'un test veut repartir de zéro.

---

## State - le contexte délègue à l'état

```python
class Etat(ABC):
    """Contrat commun à tous les états de la sonnerie."""

    @abstractmethod
    def cliquer(self) -> None:
        pass

    @abstractmethod
    def double_clic(self) -> None:
        pass


class Sonnerie:
    """Le contexte : il ne connaît que l'état courant, jamais lequel."""

    def __init__(self) -> None:
        self.__etat: Etat | None = None

    def definir_etat(self, etat: Etat) -> None:
        self.__etat = etat  # changer d'état, à la demande
```

Un patron **comportemental** (machine à états) : le contexte porte une propriété **privée** `__etat` et une méthode pour changer d'état.

---

## State - l'état courant décide

```python
class Allume(Etat):
    def cliquer(self) -> None:
        print("la lumière s'éteint")

    def double_clic(self) -> None:
        print("la lumière clignote")

# dans Sonnerie
    def cliquer(self) -> None:
        if self.__etat is not None:
            self.__etat.cliquer()  # délégation : l'état décide
```

- Exemple parlant : un bouton **on/off**, un robinet - la même action ne produit pas le même effet selon l'état.
- Un contexte unique et stable, autant d'états que de comportements distincts.
- Sans le pattern : tester l'état à chaque ligne de chaque méthode.

---

## Factory Method - un point d'entrée unique

```python
@classmethod
def from_factory(cls, *args) -> "Vehicule":
    if cls == Vehicule:
        raise NotImplementedError("Utilisez une sous-classe de Vehicule.")
    return cls(*args)
```

- Pattern **créationnel** : instancier des classes différentes selon des règles **centralisées**, au lieu de les multiplier chez l'appelant.
- Un `@classmethod` s'y prête : il reçoit `cls`, il crée sans que l'appelant connaisse les détails, et il marche tel quel depuis une classe fille.
- L'intérêt n'est pas le mot `classmethod`, c'est le **point d'entrée unique** : une règle qui change, change **à un seul endroit**.

---

## Ce chapitre ouvre trois patrons sur vingt-trois

| Pattern | Famille | Le problème qu'il règle |
|---|---|---|
| **Singleton** | créationnelle | une classe, une seule instance, accès global |
| **Factory Method** | créationnelle | un point d'entrée unique pour plusieurs types |
| **State** | comportementale | un contexte qui ne doit pas tester son état partout |

Le GoF en compte 23, et le catalogue en déborde : Observer, Adaptateur, Itérateur, Décorateur, Prototype, Proxy. De quoi les reconnaître quand vous les croiserez dans du code existant, pas de les mémoriser ici.

---

<!-- _class: exercise -->

## Exercice 1 - VehiculeFactory (30 min)

Trois classes : `Vehicule`, `Voiture`, `Moto`, avec le pattern Factory.

**Représentation UML** (Unified Modeling Language) : Ⓒ une classe, Ⓐ une classe abstraite, □ un attribut `private`, ◊ un attribut `protected`, ○ une méthode publique.

<div class="media-reduit">

![Représentation UML de Vehicule, Voiture et Moto](assets/uml-vehicule-factory.png)

</div>

Deux chemins au choix : en autonomie, ou la version accompagnée, petit à petit, pour garder une application fonctionnelle à chaque instant.

---

<!-- _class: exercise -->

## Ce que chaque classe doit porter

**`Vehicule`, la classe abstraite**

- Attributs : marque, modèle, année, vitesse (valeur par défaut 0).
- `accelerer`, **abstraite** ; `arreter`, qui met la vitesse à 0 ; `from_factory`, qui récupère tous les paramètres (`*args`, `**kwargs`) pour créer les classes enfants.

**`Voiture`** hérite de `Vehicule` et porte un attribut de plus : `nb_portes`, un `int`.

**`Moto`** hérite de `Vehicule` et porte une méthode spécifique : `acrobaties`, qui retourne `"Wheel-in!"`.

Un `main.py` crée une voiture et une moto **par la factory**, leur fait accélérer et s'arrêter, affiche le résultat de `acrobaties()`.

---

<!-- _class: exercise -->

## Version accompagnée - étapes 1 à 3

**1. Créer les classes**, les plus basiques possibles, en PascalCase (`VehiculeFactory`) : `Vehicule`, `Voiture`, `Moto`.

**2. L'héritage** - `class Voiture(Vehicule)`, `class Moto(Vehicule)` : réduire la duplication, et permettre la **généralisation de traitement** (une boucle sur tous les véhicules pour la même méthode).

**3. L'abstraction** :

```python
from abc import ABC, abstractmethod

class Vehicule(ABC):
    @abstractmethod
    def accelerer(self) -> None:
        pass
```

- Une classe abstraite **ne peut pas être instanciée** : pas d'« objet amalgame » sans forme fixe, comme un véhicule générique.
- Sans méthode abstraite, elle reste instanciable : **il lui en faut au moins une**.

---

<!-- _class: exercise -->

## Version accompagnée - étapes 4 et 5

**4. Les attributs.** Où les mettre ? `marque`, `modele`, `annee`, `vitesse` peuvent être dans `Voiture` comme dans `Moto` : donc dans `Vehicule`, qui mutualise. `nb_portes` n'appartient qu'à la voiture : donc chez `Voiture`, en `private`.

```python
class Voiture(Vehicule):
    def __init__(self, marque: str, modele: str, annee: int, nombre_portes: int):
        super().__init__(marque, modele, annee)
        self.__nombre_portes: int = nombre_portes
```

**5. Les méthodes.** `demarrer` et `arreter` dans la mère (plus `accelerer`, abstraite) : les filles n'ont plus qu'à écrire leur accélération, `+ 10` en voiture, `+ 30` en moto, et `acrobaties` pour la moto.

---

<!-- _class: exercise -->

## Version accompagnée - étapes 6 et 7

**6. L'encapsulation** - `accelerer` et `arreter` **sont** de l'encapsulation : on ne donne qu'une quantité limitée d'actions sur un attribut. Les getters/setters se justifient dès qu'un traitement est nécessaire :

```python
@nombre_portes.setter
def nombre_portes(self, valeur) -> None:
    if valeur > 2:
        self.__nombre_portes = valeur
    else:
        raise ValueError("Le nombre de portes doit être supérieur à 2.")
```

Et pour que la règle coure **aussi** à la création : `self.nombre_portes: int = nombre_portes` dans le constructeur.

**7. La factory** - une seule méthode de classe, puis `Voiture.from_factory("Toyota", "Camry", 2022, 4)` dans le `main.py`.

---

<!-- _class: correction -->

## VehiculeFactory - une correction possible

```python
class Moto(Vehicule):
    def accelerer(self) -> None:
        self.vitesse += 30

    def acrobaties(self) -> str:
        return "Wheel-in!"

voiture: Voiture = Voiture.from_factory("Toyota", "Camry", 2022, 4)
moto: Moto = Moto.from_factory("Harley-Davidson", "Sportster", 2023)

for vehicule in [voiture, moto]:
    print(vehicule)
    vehicule.accelerer()
    vehicule.arreter()
```

- **Qui corrige** : formateur sur la factory et les validations, binômes sur le reste.
- `from_factory` utilise `cls` : appelée depuis `Voiture`, elle fabrique une `Voiture`, sans être réécrite dans les filles.
- En bonus, un destructeur `__del__` dans `Vehicule` affiche « Objet Moto est détruit. »

---

<!-- _class: correction -->

## Ce que cette correction ne fait pas

- La factory **accepte n'importe quoi** : `Voiture.from_factory("Toyota", "Camry", 2022)` sans nombre de portes lève une `TypeError` venue du constructeur, pas un message à vous. Vérifiez les arguments **dans** `from_factory` : c'est le sens du pattern.
- `annee` n'est pas contrôlé : on peut créer un véhicule de l'année -5. Un setter avec borne basse et haute règle le problème.
- **Attention au `del`** : tant que la liste `[voiture, moto]` existe, les objets ont encore une référence. `del voiture` ne supprime que le **nom**, pas l'objet : le message de `__del__` ne s'affiche pas à cette ligne.

---

# 07 - Les fichiers

≈ 60 min · 25 min de lecture, 30 min d'atelier · Prérequis : chapitre 05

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

- `open()` renvoie un **file object** : une instance de la classe `io`. Beaucoup de ses méthodes ne sont disponibles que selon le mode d'ouverture.
- **L'alias** référence cet objet et doit être évocateur : `alias_texte_rapide`, `alias_ecriture`, `alias_lecture_ligne`.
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

## Atelier - `notes.txt`, cinq manipulations (30 min)

Dans un même fichier que vous créez, dans l'ordre - chacune réutilise ce que la précédente a écrit.

1. **Écrire** trois phrases, une par ligne (`writelines`, ou trois `write`). Refermez.
2. **Relire** de deux façons : `readline()` dans une boucle, puis `readlines()` affichée avec `repr()`. Que contiennent les fins de chaîne ?
3. **Revenir en arrière** sans refermer : `tell()`, puis `seek(0)`, puis `read(5)`. Pourquoi `read(5)` renvoie les cinq premiers caractères ?
4. **Ajouter** une quatrième ligne **sans écraser** : quel mode ? Que se passerait-il avec `w` ?
5. **Interroger l'objet** : pour `r`, `w`, `a`, afficher `readable()`, `writable()` et `closed` **sorti du bloc**.

**Qui corrige** : binômes sur 1 à 3, formateur sur 4 et 5 (le mode `a`, et `closed` qui vaut `True` hors du bloc).

---

# 08 - Le CSV

≈ 30 min · 20 min de lecture, 8 min d'atelier, plus la réflexion · Prérequis : chapitre 07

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

## Atelier - `contacts.csv` (8 min)

Dans la continuité de l'atelier du chapitre 07 : on passe du fichier de notes au fichier de données.

1. Créez `contacts.csv` avec `csv.DictWriter`, trois champs `nom`, `prenom`, `mail` : `writeheader()`, puis trois contacts avec `writerows`.
2. Relisez avec `csv.DictReader` et affichez `ligne["prenom"]` puis `ligne["mail"]`.
3. Remplacez `DictReader` par `csv.reader` en passant l'en-tête : vos deux boucles doivent afficher la même information.
4. Ajoutez un contact dont le prénom contient une **virgule** (`Jean, dit "Jeannot"`), relisez : que renvoie le lecteur ?
5. Reprenez l'exercice 1 du chapitre 04 : remplacez la liste de contacts en mémoire par ce fichier, un `Contact` par ligne lue.

**Qui corrige** : formateur sur 4 et 5 (le quoting, et la construction des objets), binômes sur 1 à 3. Le CSV ne transporte **aucun type** - tout ce qu'il lit est une chaîne - et ne change pas de forme en cours d'écriture.

---

# 09 - Le JSON

≈ 55 min · 20 min de lecture, 30 min d'atelier · Prérequis : chapitres 07 et 08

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
    def __init__(self, titre, auteur, annee_publication):
        self.titre = titre
        self.auteur = auteur
        self.annee_publication = annee_publication

    def to_dict(self):
        return {
            "titre": self.titre,
            "auteur": self.auteur,
            "annee_publication": self.annee_publication,
        }

    @classmethod
    def from_dict(cls, donnees):
        return cls(donnees["titre"], donnees["auteur"], donnees["annee_publication"])
```

- Le pont standard est un aller-retour **objet ↔ dictionnaire** : `json` ne connaît que ses huit types.
- `to_dict` expose ce que l'objet accepte de montrer ; `from_dict` en `@classmethod` reconstruit - une classe fille hérite de la méthode sans la réécrire.
- **Un fichier, un contrat** : le JSON produit devient l'entrée du lancement suivant. Un nom de clé changé, c'est un changement cassant - `donnees.get("disponible", True)` plutôt que `donnees["disponible"]`.

---

<!-- _class: exercise -->

## Exercice 1 - Une bibliothèque persistée en JSON (30 min)

**MVP** (Minimum Viable Product, produit minimal viable) : on rend vite la version minimale, puis on itère.

1. `Livre` : titre, auteur, année de publication, et une méthode d'affichage des détails.
2. `Bibliotheque` : ajouter, retirer, lister les livres - une liste suffit pour l'instant.
3. Un programme principal : ajouter, retirer, afficher la liste.

**Améliorations** - 4. `LivreEmpruntable` hérite de `Livre`, avec `disponible` à `True` par défaut et un affichage qui l'indique. 5. La bibliothèque gère emprunts et retours. 6. Le programme principal les propose.

**Base de données JSON** - 7. `bibliotheque.json`, chargé au démarrage. 8. Mis à jour à chaque modification. 9. Recherche par titre. 10. Interface de terminal améliorée.

---

<!-- _class: correction -->

## Bibliothèque - ce qui fait la différence

```python
    def charger_bibliotheque(self):
        try:
            with open("bibliotheque.json", "r") as fichier_json:
                data = json.load(fichier_json)
                # ... un Livre ou un LivreEmpruntable par entrée ...
        except FileNotFoundError:
            print("Le fichier 'bibliotheque.json' n'existe pas. La bibliothèque est vide.")
```

- Le `try` n'est pas un ornement : sans lui, le premier lancement s'arrête sur un fichier qui n'a aucune raison d'exister encore.
- **Mais cette correction ne reconstruit pas le bon type** : elle crée un `LivreEmpruntable` si `disponible` vaut `True`, un `Livre` sinon. Un livre emprunté revient **amputé** de `disponible` et ne pourra plus être retourné - la clé dit un **état**, pas un **type**.
- La recherche par titre (étape 9) n'y est pas écrite, et `"2023"` entre guillemets est une **chaîne** : un tri par année comparerait du texte.

**Qui corrige** : formateur sur la sauvegarde et les types, binômes sur le MVP.

---

<!-- _class: exercise -->

## Exercice 2 - Bonus : Texte RPG (hors temps)

Il va au-delà des 55 minutes et se poursuit pendant le TP ou à la maison. Il mobilise tout le cours : héritage, abstraction, encapsulation, factory, exceptions, fichiers, JSON.

Avant de commencer, une première représentation en **pseudo-UML** (Unified Modeling Language) pour structurer votre pensée, et donc votre code.

<div class="media-reduit">

![Représentation pseudo-UML du jeu Texte RPG](assets/uml-texte-rpg.png)

</div>

**MVP** : un personnage et un ennemi, nom et points de vie, chacun peut attaquer, le joueur choisit d'attaquer. **Ajouts** : l'ennemi riposte, des statistiques, des XP et des niveaux. **Premium** : inventaire, potions, équipement, sauvegarde et chargement de la partie.

**Qui corrige** : personne en salle - c'est un bonus. La borne à poser tout de suite : `points_de_vie` ne doit pas descendre sous 0 ni remonter au-dessus du maximum, et c'est un **setter** du chapitre 03 qui le garantit.

---

<!-- _class: exercise -->

## Travail pratique - L'entreprise et ses comptes

≈ 2 h, hors temps de présence · Python 3.10 ou plus, bibliothèque standard uniquement · **Page blanche** : pas de fichier de données, pas de squelette.

Une petite entreprise tient sa comptabilité dans un tableur et ses clients dans un carnet. On vous confie le premier noyau objet du futur outil.

| Exercice | Ce qu'il est | Ce qu'il mobilise | Durée |
|---|---|---|---|
| I - La fiche de l'entreprise | exigé | chapitres 02, 03, 05 | 20 min |
| II - La connexion à la base | exigé | chapitres 04, 06 | 25 min |
| III - Clients et comptes bancaires | exigé | chapitres 02, 03, 04, 05 | 45 min |
| IV - Catalogue de films et terminal | bonus | chapitres 07, 09 | 30 min |

L'énoncé complet est dans `tp/TP-01-entreprise-poo.md` : contexte, consignes, démonstrations attendues, auto-évaluation.

---

## Travail pratique - ce sur quoi vous serez jugé

- **Encapsulation stricte** partout : attributs `__privés`, lecture par `@property`, écriture seulement là où un setter le permet. Une valeur refusée se traite par `raise`, jamais par un `print` qui laisse l'objet à moitié construit.
- **Une dataclass est un cas particulier, assumé** : ses champs sont son API de construction. Mais une donnée sensible ne doit jamais sortir de l'objet - le mot de passe de connexion ne doit jamais apparaître dans un `print`.
- **Un fichier par exercice** (`exercice1.py` ... `exercice4.py`), exécutable tel quel, avec sa démonstration dans un bloc `if __name__ == "__main__":`, dans l'ordre demandé.
- **Conservez les noms imposés** : classes, attributs, méthodes - ce sont eux qui sont vérifiés. Fichiers en UTF-8, accents compris.
- L'exercice 4 crée lui-même son `data/movies.json` : ne le joignez pas au rendu, ne l'écrivez pas à la main.

Un fichier qui ne démarre pas ne peut pas être corrigé : lancez chaque script avant de le rendre. La répartition des points est donnée au moment du rendu.

---

## Les deux jours en dix lignes

- Une classe décrit, un objet existe : `__init__` remplit `self`, les méthodes portent le comportement.
- Trois sortes de méthodes : `self` pour l'objet, `cls` pour la classe, `@staticmethod` pour l'utilitaire.
- Une donnée sensible se protège : `__privé`, `@property`, et un setter qui **lève** une exception.
- Une classe abstraite apparaît quand **deux** classes se répètent - pas avant. `ABC` + `@abstractmethod`.
- Une dataclass stocke des données et génère `__init__`, `__repr__`, `__eq__` ; `ClassVar` pour ce qui n'est pas un champ.
- Une valeur refusée est une exception : la plus précise possible, avec un message qui dit ce qui n'allait pas.
- Trois patterns à reconnaître : **Singleton** (un seul exemplaire), **Factory** (une seule façon de créer), **State** (le comportement change avec l'état).
- Un fichier s'ouvre avec le bon mode et se referme : `with`, `encoding=`, `newline=`.
- Le CSV transporte un tableau de chaînes ; le JSON transporte un modèle, imbriqué.
- Une classe ne se sérialise pas toute seule : `to_dict`, `from_dict`, et un fichier traité comme un contrat.

Chaque chapitre se termine par « Vérifiez vos acquis » - formatif, jamais noté. Tout le vocabulaire est dans l'annexe `A-Glossaire-et-ressources.md`.

