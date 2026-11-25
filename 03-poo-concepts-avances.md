[← Chapitre précédent](02-poo-introduction.md) · [Sommaire](Readme.md) · [Chapitre suivant →](04-les-dataclasses.md)

# 03 - Programmation orientée objet : concepts avancés

> Quatre notions transforment une collection de classes en architecture : l'héritage
> pour ne pas répéter, la visibilité et l'encapsulation pour protéger, la surcharge
> pour adapter, l'abstraction pour imposer un contrat. Chacune a son utilité, et
> chacune son piège.

**Durée** ≈ 65 min (lecture ≈ 40 min + atelier 20 min + réflexion) · **Prérequis** : [chapitre 02 — les briques de base](02-poo-introduction.md)

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

---

## Objectifs

À l'issue de ce chapitre, vous serez capable de :

- **Organiser** des classes en hiérarchie mère/fille et réutiliser un constructeur avec `super()`.
- **Appliquer** les trois niveaux de visibilité et écrire une classe encapsulée avec `@property`.
- **Surcharger** une méthode héritée pour adapter son comportement.
- **Déclarer** une classe abstraite avec le module `abc` et distinguer abstraction et surcharge.

---

## I. L'héritage

L'héritage, dans le contexte de la **POO** (programmation orientée objet), permet de créer des **classes mères** et des
**classes filles**. Les classes filles vont **hériter** des **propriétés** et
**méthodes** accessibles de la classe mère. L'héritage permet de diviser les
fonctionnalités **en plusieurs classes**, et de créer une classe mère qui sert de
**patron de base** pour les classes filles. On dit que les classes filles **dérivent**
de la classe mère.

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
admin.get_full_name()  # méthode de la classe mère accessible depuis la classe fille
```

`super()` représente la classe mère. On appelle le constructeur de la classe mère dans
le constructeur de la classe fille pour profiter de ses propriétés.

Sans cet appel, `self.nom` et `self.prenom` ne seraient jamais créés : la classe fille
hérite bien des **méthodes** de sa mère, mais pas de l'initialisation de ses
propriétés.

---

## II. La visibilité

Il existe trois types de visibilité en programmation orientée objet.

La visibilité `public` d'une propriété ou méthode permet qu'elle soit accessible depuis
l'intérieur et l'extérieur de la classe. C'est le réglage par défaut pour toute
propriété ou méthode créées en Python.

La visibilité `protected` rend une propriété ou méthode accessible uniquement depuis
l'intérieur de la classe, et depuis toutes les classes héritant de la classe où cette
propriété ou méthode a été définie. Pour définir une propriété ou méthode en
`protected`, la convention prescrit de la préfixer d'un `_`.

Enfin, la visibilité `private` rend la propriété ou méthode accessible uniquement à
l'intérieur de la classe dans laquelle elle a été construite. Pour déclarer une
propriété ou méthode `private`, vous pouvez la préfixer par `__`.

> [!WARNING] Particularité de Python
> En Python, seul le `__` permet de définir une propriété ou méthode en `private`.
> Le `_` n'est qu'une convention pour signaler une propriété ou méthode `protected`.
> Sinon, toutes les propriétés et méthodes sont en `public`.

```python
from dataclasses import dataclass

@dataclass
class Visibility:
    name: str        # propriété en public    (par défaut)
    _age: int        # propriété en protected (convention => accessibilité public)
    __solde: float   # propriété en private   (effectif)
```

---

## III. L'encapsulation

L'encapsulation en programmation orientée objet constitue le fait de rendre les
propriétés d'une classe `private` et de ne permettre l'accès et le changement de leurs
valeurs que par des méthodes. Ces méthodes sont appelées `getters` (accès à la
propriété) et `setters` (changement de la valeur donnée).

L'encapsulation permet de contrôler le cycle de vie des propriétés d'une classe, et de
créer ou non des méthodes selon qu'on veut autoriser l'accès ou la mutabilité.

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


user = User("Pitt", "Brad")
print(user.nom)        # Utilisation d'un getter, la bonne pratique
user.nom = "Tipp"      # Utilisation du setter pour changer le nom
print(user._User__nom)  # Fonctionnera mais mauvaise pratique
print(user.__nom)       # Soulèvera une erreur car la propriété nom est privée
```

### A. Le décorateur `@property`

Il va permettre de déclarer une méthode dans notre classe qui pourra être utilisée
comme une propriété. C'est la bonne pratique en Python pour implémenter des `getters`.

### B. Le décorateur `@nom.setter`

Il va nous permettre de modifier la valeur d'une propriété `nom` d'un objet en appelant
la méthode comme une propriété.

Attention dans le corps du setter : on affecte **l'attribut caché** (`self.__nom`),
jamais la propriété (`self.nom`). Écrire `self.nom = valeur` dans le setter rappelle le
setter lui-même, sans fin — l'exécution s'arrête sur une `RecursionError`.

### C. Contrainte à la création d'un objet

Lors de la création d'un objet, il est parfois nécessaire de vérifier que les valeurs
passées au constructeur sont valides. Pour cela, on met les **validations** dans les
**getters** et **setters**, et on les appelle lors de l'initialisation de l'objet.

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

Écrire `self.nom: str = nom` dans le constructeur, et non `self.__nom = nom`, est le
geste qui compte : passer par le property fait courir la règle de validation à la
création, et pas seulement aux modifications ultérieures.

---

## IV. La surcharge

Surcharger une méthode définie dans une **classe mère**, c'est l'action de la
**redéfinir dans la classe fille** pour **modifier** son comportement.

```python
class User:
    def __init__(self, nom: str, prenom: str):
        self.nom = nom
        self.prenom = prenom

    def get_full_name(self):
        print(f"{self.__class__.__name__}: nom={self.nom.upper()}, prenom={self.prenom.capitalize()}")


class Admin(User):
    def __init__(self, nom: str, prenom: str):
        super().__init__(nom, prenom)
        self.admin = True

    # Surcharge de la méthode de la classe mère
    def get_full_name(self):
        print(f"{super().get_full_name()}, admin={self.admin}")


admin = Admin("Clooney", "Georges")
admin.get_full_name()
```

**Sortie réelle de ce code**, et elle mérite qu'on s'y arrête :

```text
Admin: nom=CLOONEY, prenom=Georges
None, admin=True
```

La mère **affiche** et ne **retourne** rien : `super().get_full_name()` affiche donc la
première ligne, puis vaut `None` à l'intérieur de la chaîne formatée. C'est le piège
signalé au chapitre 02, version héritage. Pour rendre l'exemple propre, il faut que la
mère retourne une chaîne (`return f"..."`) et que l'appelant décide de l'afficher : une
méthode qui rend un service doit retourner quelque chose, une méthode qui affiche ne
doit pas être réutilisée dans une expression.

Grâce à l'héritage, nous pouvons **hériter** de toutes les fonctionnalités que nous
voulons dans la classe fille, mais si certaines méthodes ne nous conviennent plus pour
le contexte de la classe fille, nous pouvons toujours **surcharger les méthodes de la
classe mère** tout en gardant l'avantage de l'héritage.

---

## V. L'abstraction

L'**abstraction** permet de créer des classes abstraites en cachant les détails
d'implémentation. Cette approche permet de gérer la complexité des systèmes logiciels
en se concentrant sur ce qu'un objet **fait** plutôt que sur **comment** il le fait.
L'abstraction est essentielle pour créer une architecture logicielle claire, modulaire
et facile à maintenir.

Python ne propose pas de classe abstraite *stricto sensu*, mais il propose le module
`abc` (Abstract Base Classes, classes de base abstraites) qui permet une telle
implémentation.

Une classe abstraite est une classe qui ne peut pas être instanciée directement, mais
qui sert de modèle pour d'autres classes concrètes. Elle définit des méthodes
abstraites que les classes filles doivent implémenter.

> Il est obligatoire d'hériter de la classe `ABC` (**ABC** — Abstract Base Classes) du
> module `abc` et d'avoir au moins
> une méthode abstraite avec le décorateur `@abstractmethod` pour créer une classe
> abstraite.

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


# Exemples d'utilisation
admin = Admin("Clooney", "Georges")
print(admin.afficher_nom_complet())  # Administrateur CLOONEY Georges
```

L'utilisation de l'abstraction et de la surcharge se ressemblent beaucoup.

L'idée fondamentale de l'abstraction est **d'empêcher l'instanciation** d'une classe et
**d'exiger l'implémentation** de méthodes abstraites, créant ainsi un contrat que les
classes filles doivent respecter. Cela garantit que chaque classe fille fournira une
implémentation spécifique de ces méthodes, mais cela ne modifie pas le comportement des
méthodes héritées de la classe mère.

En revanche, la surcharge consiste à **redéfinir une méthode existante** dans la classe
fille pour modifier son comportement. Cela permet à la classe fille de personnaliser ou
d'étendre le comportement hérité de la classe mère sans nécessairement ajouter de
nouvelles méthodes abstraites.

> [!INFO] Les interfaces
> Concept que l'on ne retrouve pas tel quel en Python.
>
> Le meilleur mot pour le représenter est un **contrat** : tous les attributs et toutes
> les méthodes d'une interface sont abstraits. Une classe qui l'implémente doit fournir
> le comportement, sans hériter d'aucune implémentation.

---

## VI. Atelier — reprenez l'exercice 1

Aucun exercice nouveau ici : vous avez déjà tout ce qu'il faut pour terminer
l'[exercice 1 du chapitre 02](02-poo-introduction.md),
dont les étapes 7 à 11 reposent sur ce chapitre (héritage, encapsulation, surcharge,
abstraction, factory).

**Atelier (20 min).** Reprenez `animal.py` et `chien.py` et enchaînez dans cet ordre :

1. `class Chien(Animal)` — vérifiez que `Chien("Rex", 3)` fonctionne sans réécrire le constructeur ;
2. `_nom` et `_age` avec leurs getters/setters — vérifiez que `animal.nom` lit et que `animal._nom` est toujours atteignable (rappel : `_` n'est qu'une convention) ;
3. surchargez `crier` dans `Chien` ;
4. rendez `Animal` abstraite — vérifiez qu'une `TypeError` est levée sur `Animal("Bob", 4)` ;
5. terminez par `from_factory`.

Une fois ces étapes validées, ajoutez dans le setter `age` la règle que la correction
du chapitre 02 ne couvrait pas : une valeur négative ou nulle doit être refusée.

---

## Points clés

- L'héritage factorise les comportements ; `super().__init__(...)` réutilise
  l'initialisation de la mère.
- Visibilité en Python : `public` partout par défaut, `_` = convention `protected`,
  `__` = `private` effectif (avec `NomClasse__attribut` pour forcer l'accès).
- Encapsulation = propriétés `private` + `@property` / `@nom.setter` ; on valide dans
  le setter et on **passe par le setter** dans le constructeur.
- Dans un setter, on affecte l'attribut caché, jamais la propriété : sinon récursion
  infinie.
- Surcharger = redéfinir une méthode héritée ; abstraire = interdire l'instanciation
  et exiger une implémentation.
- Une méthode qui affiche ne se réutilise pas dans une expression : retournez une
  valeur, laissez l'appelant afficher.

---

## 🧠 Vérifiez vos acquis

*Formatif, jamais noté. Répondez sans relire le chapitre. Les réponses se déplient juste après le séparateur : ce qui compte est de repérer où vous vacillez, pas de faire 5 sur 5.*

**1.** Une classe fille définit son propre `__init__` sans appeler `super().__init__(...)`. Qu'observe-t-on ?

- A. Les méthodes de la mère deviennent inaccessibles depuis la fille, car l'héritage est rompu
- B. Les propriétés créées par la mère n'existent pas, et une méthode qui les lit lève une `AttributeError`
- C. Python appelle le constructeur de la mère automatiquement, avec les mêmes arguments
- D. Une `TypeError` immédiate à la définition de la classe fille, ce qui force à écrire `super()`

**2.** Quelle est la différence réelle, en Python, entre `_age` et `__solde` ?

- A. Aucune : les deux sont des conventions de style sans effet sur l'accès depuis l'extérieur
- B. `_age` bloque l'accès depuis les classes filles, `__solde` l'autorise
- C. `_age` est une convention laissant l'accès possible ; `__solde` est renommé en `_Visibility__solde` et n'est pas atteignable sous ce nom
- D. `_age` est accessible seulement dans le même module, `__solde` seulement dans la classe

**3.** Un setter `nom` contenant `self.nom = valeur` provoque…

- A. Une `RecursionError`, car le setter rappelle lui-même sans fin
- B. Une `AttributeError`, car la propriété n'existe pas encore à ce moment
- C. L'affectation attendue, Python sachant éviter l'appel récursif d'un property
- D. Une `TypeError`, car un setter ne peut pas recevoir la valeur en paramètre

**4.** On retire le décorateur `@abstractmethod` de `Utilisateur` tout en gardant l'héritage de `ABC`. Que devient la classe ?

- A. Elle reste abstraite, car hériter de `ABC` suffit à interdire l'instanciation
- B. Elle devient instanciable, car sans méthode abstraite rien n'interdit la création d'un objet
- C. Elle provoque une erreur à l'importation du module, le mélange étant interdit
- D. Elle devient une interface, ce qui en Python exige `ABC` sans méthode concrète

**5.** *Question ouverte (4 lignes).* Pour un gestionnaire de forms, on vous demande : une classe `Forme` dont on ne doit pas pouvoir créer d'objet, une méthode `surface()` que chaque forme devra fournir, et une `Rectangle` qui calcule sa surface. Écrivez en prose les éléments à placer dans chaque classe (héritages, décorateurs, méthodes), puis dites pourquoi `Forme` doit être abstraite plutôt que simplement déconseillée à l'instanciation.

---

<details>
<summary>Vérifier ses réponses</summary>

### Réponses

**1. B.** L'héritage des méthodes subsiste, mais l'initialisation de la mère n'est jamais exécutée : `self.nom` n'existe pas, et `get_full_name()` lève une `AttributeError`.
**Pourquoi :** `super().__init__(...)` n'est pas automatique ; il rejoue explicitement la création des propriétés de la mère.

**2. C.** `_age` reste lisible et écrivable depuis l'extérieur : le `_` est une convention d'usage. `__solde` est renommé (name mangling) en `_Visibility__solde`, et `visibilité.__solde` lève une `AttributeError`.
**Pourquoi :** le chapitre insiste sur la particularité de Python — seul `__` a un effet effectif ; c'est ce qu'illustre `user._User__nom`, qui « fonctionne mais est une mauvaise pratique ».

**3. A.** Écrire `self.nom = valeur` dans le setter déclenche à nouveau le setter : récursion jusqu'à la `RecursionError`.
**Pourquoi :** la propriété `nom` **est** ce setter. La bonne écriture est l'affectation de l'attribut caché, `self.__nom = valeur`.

**4. B.** Une classe héritant de `ABC` sans aucune méthode abstraite s'instancie normalement : c'est la présence d'une méthode abstraite qui bloque l'instanciation.
**Pourquoi :** d'où la règle du chapitre — pour rendre une classe abstraite, il lui faut **au moins une** méthode décorée `@abstractmethod`, en plus de l'héritage de `ABC`.

**5.** Attendu : `class Forme(ABC)`, avec au moins une méthode `surface()` décorée `@abstractmethod` (corps `pass`) ; `class Rectangle(Forme)` qui implémente `surface()` avec son calcul propre, et qui porte ses propres attributs (`largeur`, `hauteur`) dans son constructeur. Justification attendue : une forme sans type n'a pas de surface calculable — autoriser `Forme()` reviendrait à laisser créer des objets inertes, là où l'abstraction rend l'erreur impossible à l'exécution au lieu de la déconseiller.
**Pourquoi :** c'est exactement l'argument du chapitre contre les « objets amalgame » : une classe abstraite n'est pas un conseil, c'est une interdiction d'instanciation assortie d'un contrat d'implémentation.

</details>

---

[← Chapitre précédent](02-poo-introduction.md) · [Sommaire](Readme.md) · [Chapitre suivant →](04-les-dataclasses.md)
