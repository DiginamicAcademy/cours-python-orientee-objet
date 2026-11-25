[← Chapitre précédent](05-les-exceptions.md) · [Sommaire](Readme.md) · [Chapitre suivant →](07-les-fichiers.md)

# 06 - Les design patterns

> Un design pattern n'est pas une bibliothèque à installer : c'est une réponse déjà
> nommée à un problème que d'autres ont rencontré avant vous. Ce chapitre en ouvre
> trois — Singleton, State, Factory Method — et l'exercice vous fait construire le
> dernier, pas à pas ou entièrement seul.

**Durée** ≈ 60 min (lecture ≈ 25 min + atelier 30 min + réflexion) · **Prérequis** : [chapitre 03 — abstraction et héritage](03-poo-concepts-avances.md), [chapitre 05 — lever une exception](05-les-exceptions.md)

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

---

## Objectifs

À l'issue de ce chapitre, vous serez capable de :

- **Définir** un design pattern et dire ce qu'il n'est pas (une bibliothèque, une recette).
- **Reconnaître** le Singleton et le pattern State dans du code existant.
- **Écrire** une factory avec `@classmethod` qui refuse les paramètres invalides.
- **Choisir** entre instancier une classe directement et passer par une méthode de création.

---

## I. C'est quoi un design pattern ?

En ingénierie du logiciel, un **design pattern** (patrons de conception) est une
réponse générique à un problème récurrent dans un contexte donné, une **solution
réutilisable** à un problème qui se produit souvent dans la conception logicielle.

Le concept de design pattern est apparu pour la première fois dans les années 1960,
dans le domaine de l'architecture. Un architecte a constaté qu'il y avait des modèles
récurrents dans la conception de bâtiments, de villes et de communautés, et il a tenté
de les formaliser en **15 patterns** appelés « the grammar of architecture » (la
grammaire des architectures).

Dans les années 1980-1990, ce concept a été emprunté à l'architecture et adapté au
génie logiciel. Il a gagné en notoriété après la publication d'un livre de **23
design patterns**, souvent appelé le **GoF** (du nom de ses quatre auteurs, *Gang of
Four*), qui a formalisé et documenté des solutions éprouvées à des problèmes de
conception récurrents en programmation orientée objet.

En résumé, un design pattern est une **solution éprouvée et documentée** à un problème
récurrent dans la conception logicielle, offrant un langage commun aux développeurs
pour résoudre des problèmes de manière efficace et cohérente.

Un pattern n'est pas un morceau de code à copier : il décrit une **structure** et un
**rôle**. Deux implémentations du même pattern peuvent se ressembler peu, pourvu
qu'elles rendent le même service. Le catalogue en ligne
[refactoring.guru](https://refactoring.guru/fr/design-patterns) est une référence
pratique pour les explorer ; il n'exige pas de compte et se lit pattern par pattern.

---

## II. Singleton

Le **Singleton** est un design pattern créateur qui consiste à rendre une classe
responsable de la création d'une seule de ses instances, tout en maintenant cette
unique instance dans une variable globale (statique).

Le Singleton garantit qu'une classe ne possède qu'une seule instance et offre un point
d'accès global à cette instance. Il est souvent utilisé pour gérer des ressources
partagées, telles que des connexions à une base de données ou des fichiers de
configuration.

```python
class SingletonClass:
    _instance = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super(SingletonClass, cls).__new__(cls)
        return cls._instance
```

L'astuce tient tout entière dans `__new__` : c'est la méthode qui **fabrique** l'objet
avant que `__init__` ne le remplisse. En la contrôlant, on décide de créer un objet
neuf ou de retourner celui qui existe déjà.

Conséquence directe : deux « créations » successives renvoient **le même objet**. Un
`a is b` y vaut `True`, et une modification faite par l'un est visible par l'autre —
c'est le service attendu d'une ressource partagée, et c'est aussi ce qui rend le
pattern délicat dès qu'un test veut repartir de zéro.

---

## III. State

Le pattern **State** (état) est un patron de conception comportemental qui permet à un
objet de modifier son comportement lorsque son **état interne** change. L'objet
délègue son comportement à une instance de « state », qui encapsule le comportement
associé à un état donné. Ce pattern est souvent associé à la notion de machine à états.

Le principe : la classe principale (le *contexte*) possède une propriété
**privée** qui référence **l'état courant**, et une méthode pour **changer d'état** à
la demande. Le contexte délègue le travail à l'état ; l'état courant décide ce que
signifie un clic, un double-clic, une rotation.

Un exemple parlant : un bouton **on/off** ou un robinet — deux ou trois états
mutuellement exclusifs, et la même action qui ne produit pas le même effet selon
l'état où l'on se trouve.

Le contrat commun des états s'écrit avec une classe abstraite (chapitre 03) :

```python
from abc import ABC, abstractmethod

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

    def cliquer(self) -> None:
        if self.__etat is not None:
            self.__etat.cliquer()  # délégation : l'état décide
```

Un état concret implémente alors le geste qui a du sens **pour lui** :

```python
class Allume(Etat):
    def cliquer(self) -> None:
        print("la lumière s'éteint")

    def double_clic(self) -> None:
        print("la lumière clignote")
```

On garde ainsi un contexte unique et stable (`Sonnerie`), et autant d'états que de
comportements distincts. Si l'on voulait tout écrire dans le contexte, il faudrait
tester l'état à chaque ligne de chaque méthode — c'est précisément ce que l'on veut
éviter avec le pattern State.

---

## IV. Factory Method

Le pattern **Factory Method** (méthode fabrique) est un design pattern **créationnel**
qui fournit un **point d'entrée unique** pour instancier des classes différentes,
selon des règles centralisées au lieu de les multiplier chez l'appelant.

Un `@classmethod` s'y prête naturellement (chapitre 02) : il reçoit `cls`, donc il
sait créer une instance sans que l'appelant ait à connaître les détails de
construction, et il fonctionne tel quel depuis une classe fille.

```python
@classmethod
def from_factory(cls, *args) -> "Vehicule":
    if cls == Vehicule:
        raise NotImplementedError("Utilisez une sous-classe de Vehicule.")
    return cls(*args)
```

L'intérêt n'est pas le mot `classmethod`, c'est le **point d'entrée unique** : si la
règle de création change (un paramètre obligatoire, une valeur par défaut, une
validation), elle change à un seul endroit, et tous les appelants en bénéficient sans
une ligne de modification.

---

## V. Atelier

### Exercice 1 — VehiculeFactory (30 min)

L'objectif de cet exercice est d'appliquer les concepts de la programmation orientée
objet en utilisant le
[design pattern Factory](https://refactoring.guru/fr/design-patterns/factory-method).
Vous devrez créer trois classes : `Vehicule`, `Voiture` et `Moto`.

**Représentation UML (Unified Modeling Language).** Sur le schéma ci-dessous : Ⓒ représente une classe, Ⓐ une
classe abstraite, □ un attribut `private`, ◊ un attribut `protected`, ○ une méthode
publique.

![Représentation UML de Vehicule, Voiture et Moto](assets/uml-vehicule-factory.png)

> [!TIP] Visibilité d'attributs
> Quand on entend `protected` ou `private`, on pense `getter` et `setter` (chapitre 03).

**Classe `Vehicule`.** La classe abstraite `Vehicule` doit avoir les caractéristiques
suivantes :

- Attributs :
  - Marque
  - Modèle
  - Année
  - Vitesse (avec une valeur par défaut de 0)
- Méthodes :
  - `accelerer`, **abstraite**, permet d'augmenter la vitesse
  - `arreter`, qui met la vitesse à 0
  - `from_factory`, qui récupère tous les paramètres (`*args`, `**kwargs`) pour créer
    des classes enfants

> 📌 La méthode abstraite `accelerer` devra être implémentée dans les classes filles
> (`Voiture` et `Moto`).

**Classe `Voiture`.** La classe `Voiture` hérite de la classe `Vehicule` et possède un
attribut supplémentaire :

- Attribut :
  - Nombre de portes (`nb_portes`) de type `int`

**Classe `Moto`.** La classe `Moto` hérite également de la classe `Vehicule` et a une
méthode spécifique :

- Méthode :
  - `acrobaties`, qui retourne la chaîne de caractères "Wheel-in!"

Ajoutez un `main.py` qui crée une voiture et une moto **par la factory**, leur fait
accélérer et s'arrêter, puis affiche le résultat de `acrobaties()`.

**Deux chemins au choix.** Faites l'exercice **en autonomie**, ou suivez la
**version accompagnée** ci-dessous. La version accompagnée reprend le même objectif et
le même schéma UML, sans réénoncé : elle implémente petit à petit, pour garder une
application fonctionnelle à chaque instant.

<details>
<summary>Version accompagnée — pas à pas</summary>

> Ce design pattern sert à centraliser une foule d'instanciations de classes
> différentes grâce à une seule méthode.

Pour ce faire, on va implémenter petit à petit les concepts plutôt que faire tout d'un
coup et se rendre compte que ça ne fonctionne pas. Cela nous ferait perdre plus de
temps que ce que l'on pourrait en gagner.

**Ceci est une méthode agile et permet d'avoir constamment une application
fonctionnelle.**

**Étape 1 — créer les classes.** On crée d'abord les trois classes les plus basiques
possibles, au format [PascalCase](https://fr.wikipedia.org/wiki/Camel_case), c'est-à-dire
avec la première lettre de chaque mot collée et en majuscule : `VehiculeFactory`.

```python
class Vehicule:
    def __init__(self):
        pass
```

```python
class Voiture:
    def __init__(self):
        pass
```

```python
class Moto:
    def __init__(self):
        pass
```

**Étape 2 — l'héritage.** Maintenant que nos classes sont créées, nous allons pouvoir
leur instaurer de l'héritage, qui aura pour but de réduire la duplication de code, et
donc de faciliter la maintenance.

Il a aussi un autre gros avantage : grâce à l'héritage, on peut faire de la
**généralisation de traitement**. Exemple : faire une boucle sur tous les véhicules
pour tous leur faire exécuter la même méthode.

```python
class Voiture(Vehicule):
    def __init__(self):
        pass
```

```python
class Moto(Vehicule):
    def __init__(self):
        pass
```

**Étape 3 — l'abstraction.** L'abstraction va de concert avec l'héritage afin de
réduire la duplication de code, mais elle a aussi une autre fonctionnalité majeure.
**Une classe abstraite ne peut pas être instanciée.** Le but est de **ne pas pouvoir
créer d'objets amalgame qui n'ont pas de forme ou de représentation fixe**, comme un
« véhicule » générique.

Pour définir une classe abstraite en Python, il faut d'abord déclarer un héritage entre
notre classe et la classe `abc.ABC` (**ABC** — Abstract Base Classes) :

```python
from abc import ABC

class Vehicule(ABC):
    ...
```

Soit déclarer une méthode avec l'annotation `@abstractmethod` :

```python
from abc import abstractmethod

@abstractmethod
def accelerer(self) -> None:
    pass
```

Sauf qu'en pratique, si la classe n'a pas de méthode abstraite, elle peut quand même
être instanciée.

> Donc pour rendre une classe abstraite, elle doit absolument avoir au moins une
> méthode abstraite.

> [!TIP] Les retours de fonctions
> La partie `-> None` du code ci-dessus permet de fixer ce que devra renvoyer la
> méthode. Ici, elle renvoie un `None`, car dans mon code je l'utilisais pour de
> l'affichage : la méthode ne doit donc rien renvoyer.

**Étape 4 — les attributs.** Maintenant que nos trois classes et leurs relations sont
définies, on peut définir leurs attributs.

Il faut se demander si l'attribut que l'on veut ajouter peut se mettre dans `Voiture`
et/ou dans `Moto` :

- s'il ne peut se mettre que dans une seule des deux, on l'affecte à cette classe ;
- sinon on l'affecte à `Vehicule`, car elle mutualise l'information.

Je veux ajouter les attributs suivants, écrits au format
[snake_case](https://fr.wikipedia.org/wiki/Snake_case) : `marque`, `modele`, `annee`,
`vitesse` et `nb_portes`.

Où les mettre ? Comme `marque`, `modele`, `annee` et `vitesse` peuvent être aussi bien
dans `Voiture` que dans `Moto`, on les met dans `Vehicule`.

```python
class Vehicule(ABC):
    def __init__(self, marque: str, modele: str, annee: int):
        self._marque: str = marque
        self._modele: str = modele
        self._annee: int = annee
        self._vitesse: int = 0
```

> [!TIP] Les affectations d'attributs
> On peut décider d'affecter des informations à la création de l'objet en les mettant
> dans la signature de fonction : `def __init__(self, marque: str, modele: str, annee: int):`,
> ou alors de les affecter avec une valeur par défaut : `self._vitesse: int = 0`.
>
> Il est aussi possible de laisser le choix de remplir un attribut à la création d'un
> objet, mais avec une valeur par défaut, ce qui rend l'attribut optionnel :
> `def __init__(self, marque: str, modele: str, annee: int, vitesse: int = 0):`

Vous vous demandez pourquoi on a mis un `_` devant nos attributs ?

> [!INFO] La visibilité des attributs
> Ceci est une convention utilisée en Python, et qui consiste à laisser ou non l'accès
> à un attribut :
>
> ```python
> self.publique   # attribut accessible par tout le monde
> self._protected # attribut accessible uniquement par héritage
> self.__private  # attribut accessible uniquement par la classe qui le possède
> ```
>
> Dans d'autres langages, ce n'est pas une convention mais il est instauré en dur avec
> des mots-clés, comme en Java.

Comme il n'y a que la voiture qui possède des portes, on lui affecte l'attribut privé :

```python
class Voiture(Vehicule):
    def __init__(self, marque: str, modele: str, annee: int, nombre_portes: int):
        super().__init__(marque, modele, annee)
        self.__nombre_portes: int = nombre_portes
```

> [!INFO] Le mot-clé `super()`
> C'est la façon dont une classe fille utilise une méthode de sa classe mère.
>
> Ici, elle appelle le `__init__()` de sa classe mère afin qu'elle fasse le traitement
> de ses attributs à sa place.

**Étape 5 — les méthodes.** Les méthodes sont les actions que peut faire une classe.
Je veux que mes véhicules puissent `accelerer` et `arreter`, et je veux aussi que ma
moto puisse faire des `acrobaties`, comme un « wheel-in ! ».

```python
from abc import ABC, abstractmethod

class Vehicule(ABC):
    ...

    def demarrer(self) -> str:
        return f"{self.marque} {self.modele} démarre."

    @abstractmethod
    def accelerer(self) -> str:
        pass

    def arreter(self) -> str:
        self.vitesse = 0
```

Comme on a déjà défini `demarrer`, `accelerer` et `arreter` dans la classe `Vehicule`,
on n'aura plus besoin de les réécrire — sauf `accelerer`, car elle est abstraite.

```python
class Voiture(Vehicule):
    ...

    def accelerer(self) -> None:
        self.vitesse += 10
```

Pareil que pour la voiture, sauf qu'on doit aussi ajouter la méthode `acrobaties`, qui
est spécifique à la moto :

```python
class Moto(Vehicule):
    ...

    def accelerer(self) -> None:
        self.vitesse += 30

    def acrobaties(self) -> str:
        print("La Moto fait un wheel-in")
```

**Étape 6 — l'encapsulation.** L'encapsulation permet principalement de protéger les
attributs et les méthodes `protected` et `private`. Elle a divers autres usages, que je
ne détaille pas ici.

> Les méthodes `accelerer` et `arreter` sont de l'encapsulation, car on ne donne
> qu'une quantité limitée d'actions effectuable sur un attribut.

Une fonctionnalité de l'encapsulation, ce sont les `getters` et les `setters` :

```python
@property
def marque(self) -> str:
    return self._marque

@marque.setter
def marque(self, valeur) -> None:
    self._marque = valeur
```

> [!INFO] getters / setters
> Il est très intéressant d'en mettre uniquement à partir du moment où on doit faire
> des traitements sur l'attribut :
>
> ```python
> @nombre_portes.setter
> def nombre_portes(self, valeur) -> None:
>     if valeur > 2:
>         self.__nombre_portes = valeur
>     else:
>         raise ValueError("Le nombre de portes doit être supérieur à 2.")
> ```
>
> Ici, on ne peut pas créer une voiture avec 2 portes ou moins.

> [!TIP]
> Vous pouvez utiliser getters et setters dans le constructeur `__init__` afin de
> restreindre aussi à la création les règles sur les attributs, et que l'on ne puisse
> pas créer de voiture sans porte :
>
> ```python
> class Voiture(Vehicule):
>     def __init__(self, marque: str, modele: str, annee: int, nombre_portes: int = 2):
>         super().__init__(marque, modele, annee)
>         self.nombre_portes: int = nombre_portes
> ```
>
> On a remplacé le `self.__nombre_portes` par `self.nombre_portes`.
>
> Il est aussi possible de faire pareil pour les méthodes.

**Étape 7 — implémentation de la factory.** Maintenant que nos deux entités `Moto` et
`Voiture` sont créées, on peut faire notre factory.

La fabrique ne contiendra qu'une seule méthode de classe, qui aura pour but de créer le
bon objet avec les bons attributs quand on l'appellera.

```python
@classmethod
def from_factory(cls, *args) -> "Vehicule":
    if cls == Vehicule:
        raise NotImplementedError("Utilisez une sous-classe de Vehicule.")
    return cls(*args)
```

On peut maintenant l'appeler dans le `main.py` afin de créer des véhicules :

```python
from voiture import Voiture
from moto import Moto

# CREATION DES VÉHICULES
print("Création d'une voiture")
voiture: Voiture = Voiture.from_factory("Toyota", "Camry", 2022, 4)
print("Création d'une moto")
moto: Moto = Moto.from_factory("Harley-Davidson", "Sportster", 2023)
```

Maintenant que nos véhicules sont créés, on peut utiliser leurs méthodes :

```python
# METHODES DES VEHICULES
vehicules = [voiture, moto]
for vehicule in vehicules:
    class_name = vehicule.__class__.__name__
    print("\nNouveau véhicule")
    print(vehicule)
    print(f"la {class_name} roule à {vehicule.vitesse} km/h")
    print(f"la {class_name} accelere")
    vehicule.accelerer()
    print(f"la {class_name} roule à {vehicule.vitesse} km/h")
    print(f"la {class_name} s'est arrêtée")
    vehicule.arreter()
    print(f"la {class_name} roule à {vehicule.vitesse} km/h")
print(moto.acrobaties())
```

En bonus, on peut même les détruire avec un affichage personnalisé, grâce à la méthode
magique `__del__` dans la classe `Vehicule` :

```python
class Vehicule(ABC):
    ...

    # DESTRUCTEUR
    def __del__(self) -> None:
        class_name = self.__class__.__name__
        print(f"Objet {class_name} est détruit.")
```

Ce qui nous permettra de réaliser ceci :

```python
print("\nLibération de l'espace mémoire")
del voiture  # Objet Voiture est détruit.
del moto     # Objet Moto est détruit.
```

</details>

**Avant d'ouvrir la correction**, vérifiez que :

- [ ] `Vehicule` est abstraite : `Vehicule("Toyota", "Camry", 2022)` lève une `TypeError`.
- [ ] `Voiture` et `Moto` héritent de `Vehicule` sans redéclarer marque, modèle, année, vitesse.
- [ ] `Vehicule.accelerer` est décorée `@abstractmethod`, et chaque fille la redéfinit à sa manière.
- [ ] `arreter` mise à 0 la vitesse, sans être réécrite dans les classes filles.
- [ ] `from_factory` est une méthode de classe, et `Voiture.from_factory(...)` renvoie bien une `Voiture`.
- [ ] Ma voiture porte son nombre de portes, et ma moto seule sait faire des acrobaties.
- [ ] Une vitesse négative ou un nombre de portes invalide est refusé, pas stocké.

<details>
<summary>Voir une correction possible</summary>

**Un chemin possible, pas le seul.** Quatre fichiers : `vehicule.py`, `voiture.py`,
`moto.py`, `main.py`.

`vehicule.py` — la classe abstraite, avec sa factory et ses getters/setters :

```python
from abc import ABC, abstractmethod

class Vehicule(ABC):
    """Classe abstraite représentant un véhicule."""

    # CONSTRUCTEUR
    def __init__(self, marque: str, modele: str, annee: int):
        self.marque: str = marque   # passe par le setter
        self.modele: str = modele
        self.annee: int = annee
        self.vitesse: int = 0

    # AFFICHAGE
    def __str__(self) -> str:
        class_name = self.__class__.__name__
        return f"{class_name}[marque: {self.marque}, modele: {self.modele}, fabrication: {self.annee}, vitesse: {self.vitesse} km/h]"

    # DESTRUCTEUR
    def __del__(self) -> None:
        class_name = self.__class__.__name__
        print(f"Objet {class_name} est détruit.")

    # GETTERS / SETTERS
    @property
    def vitesse(self) -> int:
        return self._vitesse

    @vitesse.setter
    def vitesse(self, valeur) -> None:
        self._vitesse = valeur

    # METHODES
    @abstractmethod
    def accelerer(self) -> None:
        pass

    def arreter(self) -> None:
        self.vitesse = 0

    @classmethod
    def from_factory(cls, *args) -> "Vehicule":
        if cls == Vehicule:
            raise NotImplementedError("Utilisez une sous-classe de Vehicule.")
        return cls(*args)
```

La classe mère porte une docstring complète qui documente attributs et méthodes :
c'est elle qui sert de contrat aux deux classes filles, donc c'est là que ces
explications ont leur place.

`voiture.py` — la classe concrète avec sa règle de validation :

```python
from vehicule import Vehicule

class Voiture(Vehicule):
    def __init__(self, marque: str, modele: str, annee: int, nombre_portes: int = 3) -> None:
        super().__init__(marque, modele, annee)
        self.nombre_portes: int = nombre_portes  # passe par le setter

    def __str__(self):
        return f"Voiture[marque: {self.marque}, modele: {self.modele}, fabrication: {self.annee}, vitesse: {self.vitesse} km/h, nombre de portes: {self.nombre_portes}]"

    @property
    def nombre_portes(self) -> int:
        return self.__nombre_portes

    @nombre_portes.setter
    def nombre_portes(self, valeur) -> None:
        if valeur > 2:
            self.__nombre_portes = valeur
        else:
            raise ValueError("Le nombre de portes doit être supérieur à 2.")

    def accelerer(self) -> None:
        self.vitesse += 10
```

`moto.py` — la classe concrète avec sa méthode spécifique :

```python
from vehicule import Vehicule

class Moto(Vehicule):
    def __init__(self, marque: str, modele: str, annee: int):
        super().__init__(marque, modele, annee)

    def accelerer(self) -> None:
        self.vitesse += 30

    def acrobaties(self) -> str:
        return "Wheel-in!"
```

`main.py` — factory, boucle générale, destruction :

```python
from voiture import Voiture
from moto import Moto

# CREATION DES VEHICULES
voiture: Voiture = Voiture.from_factory("Toyota", "Camry", 2022, 4)
moto: Moto = Moto.from_factory("Harley-Davidson", "Sportster", 2023)

# METHODES DES VEHICULES
for vehicule in [voiture, moto]:
    class_name = vehicule.__class__.__name__
    print(f"\nNouveau véhicule")
    print(vehicule)
    print(f"la {class_name} roule à {vehicule.vitesse} km/h")
    vehicule.accelerer()
    print(f"la {class_name} roule à {vehicule.vitesse} km/h")
    vehicule.arreter()
    print(f"la {class_name} roule à {vehicule.vitesse} km/h")

print(moto.acrobaties())
```

**Ce que cette correction ne fait pas, et que l'énoncé demandait.** Trois points à
traiter de votre côté :

- la factory accepte n'importe quoi : `Voiture.from_factory("Toyota", "Camry", 2022)`
  sans nombre de portes lève une `TypeError` venue du constructeur, pas un message à
  vous. Vérifiez les arguments dans `from_factory` — c'est le sens du pattern ;
- `annee` n'est pas contrôlé : on peut créer un véhicule de l'année -5 ou "l'année
  prochaine". Un setter avec borne basse et haute règle le problème ;
- **attention au `del`** : tant que la liste `[voiture, moto]` existe, les deux objets
  ont encore une référence. `del voiture` ne supprime que le **nom**, pas l'objet — le
  message de `__del__` ne s'affiche donc **pas** à cette ligne. Pour l'observer, il
  faut retirer aussi la référence de la liste, ou sortir de la portée.

**Points à retenir.**

- Une méthode abstraite rend la mère instanciable… seulement si la mère hérite de
  `ABC`. Les deux conditions sont nécessaires (chapitre 03).
- `from_factory` utilise `cls` : appelée depuis `Voiture`, elle fabrique une `Voiture`
  — c'est ce qui rend la factory réutilisable par toutes les filles sans la réécrire.
- La boucle `for vehicule in [voiture, moto]` est la **généralisation de traitement**
  promise par l'héritage : une seule écriture, deux comportements.
- Une docstring de classe abstraite documente le **contrat** que les filles doivent
  respecter.

</details>

---

## Points clés

- Un design pattern est une **solution récurrente nommée**, pas un bout de code à
  coller : ce qui se réutilise est la structure et le rôle.
- **Singleton** : une seule instance, garantie par `__new__`, accès global — utile
  pour une ressource partagée, gêné dès qu'il faut repartir de zéro.
- **State** : le contexte délègue à un objet d'état ; le même geste change d'effet
  quand l'état change, sans gerbe de `if` dans le contexte.
- **Factory Method** : un point d'entrée unique de création, naturalisé en Python par
  un `@classmethod` qui reçoit `cls`.
- Le bénéfice d'une factory n'est pas de créer des objets — c'est de **centraliser les
  règles de création**, donc de ne les changer qu'à un seul endroit.

---

## 🧠 Vérifiez vos acquis

*Formatif, jamais noté. Répondez sans relire le chapitre. Les réponses se déplient juste après le séparateur : ce qui compte est de repérer où vous vacillez, pas de faire 5 sur 5.*

**1.** Qu'est-ce qu'un design pattern, exactement ?

- A. Une réponse générique et documentée à un problème de conception qui revient souvent dans un contexte donné
- B. Une bibliothèque installable qui implémente les comportements les plus fréquents d'un projet
- C. Un gabarit de projet imposé par le GoF, dont les vingt-trois fichiers se recopient
- D. Une convention de nommage des classes, apparue dans les années 1960 en architecture

**2.** Dans le code du Singleton, quel mécanisme empêche la création d'une seconde instance ?

- A. Le constructeur `__init__`, qui refuse les arguments lors du second appel
- B. La méthode `__new__`, qui renvoie l'instance déjà stockée dans `_instance` au lieu d'en fabriquer une neuve
- C. L'attribut `_instance`, que Python protège en écriture une fois qu'il est rempli
- D. Le décorateur `@staticmethod`, qui limite la classe à un seul appel par exécution

**3.** Le pattern State répond surtout à quel inconvénient ?

- A. Des classes filles trop nombreuses, que l'on regroupe dans une seule classe mère
- B. Un contexte qui devrait tester son état dans chaque méthode pour savoir quoi faire
- C. Des objets trop lourds à créer, que l'on met en cache dans l'état courant
- D. Une hiérarchie d'héritage trop profonde, que l'on remplace par des exceptions

**4.** Pourquoi `from_factory` est-elle écrite en `@classmethod` et non en `@staticmethod` ?

- A. Parce qu'elle reçoit `cls` et peut renvoyer `cls(*args)`, y compris depuis une classe fille
- B. Parce qu'une méthode statique n'a pas le droit d'appeler le constructeur de sa classe
- C. Parce que le pattern Factory Method l'impose dans le catalogue du GoF, en Python comme ailleurs
- D. Parce que la méthode doit être appelée depuis l'objet, et non depuis la classe

**5.** *Question ouverte (4 lignes).* Votre application doit s'assurer qu'un seul objet `Connexion` existe, et doit pouvoir créer indifféremment un `CompteCourant` ou un `CompteEpargne` selon une donnée lue dans un fichier de configuration. Nommez le pattern adapté à chacun des deux besoins, puis expliquez en une phrase ce que le second n'apporte pas au premier.

---

<details>
<summary>Vérifier ses réponses</summary>

### Réponses

**1. A.** Un pattern est une solution **générique, réutilisable et documentée** à un problème récurrent — d'où l'intérêt d'un langage commun entre développeurs.
**Pourquoi :** le chapitre insiste sur le caractère générique de la réponse ; un pattern ne se livre pas comme un code à coller, et le GoF est un catalogue de 23 patterns, pas un gabarit de projet.

**2. B.** `__new__` précède `__init__` : c'est elle qui fabrique l'objet. En la détournant, on retourne l'instance existante au lieu d'en créer une nouvelle.
**Pourquoi :** `_instance` n'est qu'un stockage ; rien en Python n'interdit son écriture, et ce n'est pas `__init__` qui décide de l'existence de l'objet.

**3. B.** Sans State, le contexte porte des tests d'état dans chacune de ses méthodes ; avec State, il délègue à l'objet « état courant ».
**Pourquoi :** c'est l'exemple du chapitre — la sonnerie garde une propriété privée de son état et une méthode pour le changer, et n'a plus à savoir dans quel état elle se trouve.

**4. A.** `@classmethod` reçoit `cls`, la classe sur laquelle l'appel a été fait : `cls(*args)` construit le bon type, et la factory n'a pas à être réécrite dans chaque fille.
**Pourquoi :** c'est ce qui distingue les deux décorateurs (chapitre 02) et ce qui rend la factory générique ; les autres réponses prêtent au GoF ou à Python des interdictions qui n'existent pas.

**5.** Attendu : **Singleton** pour `Connexion` (une seule ressource partagée, accès global), **Factory Method** pour les comptes (un point d'entrée unique qui choisit la classe à instancier selon la configuration). Écart attendu : la factory centralise la **création de plusieurs types** d'objets, elle ne dit rien du **nombre** d'instances créées — appeler deux fois la factory produit deux objets, là où le Singleton garantit l'unicité.
**Pourquoi :** les deux patterns sont tous les deux « créationnels » mais ne règlent pas la même chose : l'un borne l'existence à une instance, l'autre uniformise le point d'entrée de création.

</details>

---

[← Chapitre précédent](05-les-exceptions.md) · [Sommaire](Readme.md) · [Chapitre suivant →](07-les-fichiers.md)
