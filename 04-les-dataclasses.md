[← Chapitre précédent](03-poo-concepts-avances.md) · [Sommaire](Readme.md) · [Chapitre suivant →](05-les-exceptions.md)

# 04 - Les dataclasses

> ⏭️ **Facultatif.** Sauter ce chapitre ne casse pas la suite : rien de ce qui suit n'en dépend, à une réserve près, une étape de l'exercice du chapitre 08 reprend son exercice et se saute avec lui.

## 0. Introduction

Une classe qui ne fait que porter des données, c'est quatre méthodes recopiées à
chaque fois : `__init__`, `__repr__`, `__eq__`, et parfois `__hash__`. Les
dataclasses écrivent ces répétitions à votre place — sans supprimer les règles de
validation, comme le montrera l'exercice.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

Au programme :

- [I. Ce qu'est une dataclass](#04-i-ce-quest-une-dataclass)
- [II. Sans dataclass, avec dataclass](#04-ii-sans-dataclass-avec-dataclass)
- [III. Les deux annotations qui changent tout](#04-iii-les-deux-annotations-qui-changent-tout)
- [IV. Une dataclass protège-t-elle quoi que ce soit ?](#04-iv-une-dataclass-protège-t-elle-quoi-que-ce-soit)
- [V. Exercice](#04-v-exercice)

<a id="04-i-ce-quest-une-dataclass"></a>

## I. Ce qu'est une dataclass

Les dataclasses sont une nouveauté de Python 3.7 et sont des classes spéciales
introduites dans le module `dataclasses`, qui permettent de simplifier la création de
classes principalement destinées à stocker des données.

Les dataclasses sont principalement conçues pour simplifier la création de classes de
données, et elles génèrent automatiquement des méthodes spéciales, telles que
`__init__`, `__repr__` et `__eq__`, pour vous.

Le contrat est donc simple : **vous déclarez les champs et leurs types, Python écrit
le reste**. Pas de `def __init__` recopié, pas de `self.x = x` en série, pas de
`__repr__` bricolé pour le débogage.

<a id="04-ii-sans-dataclass-avec-dataclass"></a>

## II. Sans dataclass, avec dataclass

Une classe classique qui se contente de porter deux champs :

```python
# Création d'une classe sans dataclass
class User:
    nombre_instance = 0

    def __init__(self, nom: str, prenom: str) -> None:
        User.nombre_instance += 1
        self.nom = nom
        self.prenom = prenom
```

La même, déclarée en dataclass :

```python
# Avec la dataclass
from dataclasses import dataclass
from typing import ClassVar

@dataclass
class UserDataclass:
    nom: str
    prenom: str
    nombre_instance: ClassVar[int] = 0  # ClassVar : attribut de classe

    def __post_init__(self) -> None:  # Méthode appelée après la construction de l'objet
        UserDataclass.nombre_instance += 1
```

Et l'usage des deux :

```python
user = User("Moustaki", "Georges")
print(user)  # méthode magique __str__ appelée

data = UserDataclass("Fabian", "Lara")
print(data)
```

Nous le voyons dans l'exemple précédent, l'affichage de l'objet `User` est bien moins
intelligible que celui de l'objet `UserDataclass` : le premier retombe sur
l'affichage par défaut (`<__main__.User object at 0x...>`), le second sur le `__repr__`
généré, qui affiche le nom de la classe et le contenu de ses champs.

> On peut aussi réécrire la méthode `__str__` afin d'avoir un affichage personnalisé,
> dataclass ou pas : `@dataclass` fournit un `__repr__` par défaut, il n'interdit
> aucune surcharge.

<a id="04-iii-les-deux-annotations-qui-changent-tout"></a>

## III. Les deux annotations qui changent tout

### A. `ClassVar` — ce qui n'est pas un champ

`nombre_instance: ClassVar[int] = 0` se lit : *ceci n'est pas une donnée de l'objet,
c'est une donnée de la classe*. Sans `ClassVar`, la dataclass considérerait
`nombre_instance` comme un **quatrième champ** et exigerait de le passer au
constructeur — avec, en prime, une valeur partagée par tous les objets depuis leur
création, ce qui est exactement le bug que l'on cherche à éviter.

`ClassVar` vient de `typing`, et le type entre crochets est celui de la valeur.

### B. `__post_init__` — le traitement d'après-construction

`__post_init__(self)` est appelée **après** que la dataclass a rempli les champs.
C'est le point de chute naturel pour :

- incrémenter un attribut de classe (comme ici) ;
- calculer un champ dérivé des autres (`self.full_name = f"{self.nom} {self.prenom}"`) ;
- valider une valeur, ou déléguer la validation à un setter.

Elle ne prend **que** `self` : les arguments ont déjà été consommés par le
constructeur généré.

<a id="04-iv-une-dataclass-protège-t-elle-quoi-que-ce-soit"></a>

## IV. Une dataclass protège-t-elle quoi que ce soit ?

Non. Une dataclass génère un constructeur **public** qui acceptera n'importe quelle
valeur conforme au type déclaré — et `str` accepte n'importe quelle chaîne, même vide.
Un champ peut être déclaré `_mail` ou `__mail` (chapitre 03), la dataclass ne rend pas
pour autant l'accès privé effectif.

Dès qu'une valeur doit être **contrôlée** (un mail qui contient un `@`, un âge
positif), on revient à l'encapsulation : le champ reste privé et la règle vit dans un
setter. C'est exactement le programme de l'exercice qui suit.

<a id="04-v-exercice"></a>

## V. Exercice

## Exercices

### Exercice 2 — Gestion de contacts en dataclasses

N'oubliez pas de faire un `main.py` pour créer vos objets et utiliser leurs méthodes,
afin d'être sûr que votre code fonctionne.

Le but de l'exercice est d'utiliser des dataclasses `Contact` et `Groupe`.

**MVP (Minimum Viable Product) — création des dataclasses.**

- Créez une dataclass `Contact` avec les attributs suivants : `nom`, `prenom`, `mail`
  et `telephone`. Placez cette dataclass dans un fichier nommé `contact.py`.
- Créez une nouvelle dataclass `Groupe` avec les attributs `nom_groupe` et une
  `liste_contacts`. Placez cette dataclass dans un fichier nommé `groupe.py`.

> 💡 **Bonus.**
> Assurez-vous que l'adresse e-mail est valide et que le numéro de téléphone suit un
> format correct.
>
> Pour le mail, avec le module `re` :
>
> ```python
> pattern = r"^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$"
> ```
>
> Sinon, vérifiez que le mail possède un `@` et un `.`

- Créez des fonctions afin d'ajouter un `Contact` dans un `Groupe`, supprimer un
  `Contact` d'un `Groupe` et lister tous les `Contacts` d'un `Groupe`.

**Améliorations.**

- Ajoutez une fonction pour rechercher un contact par son nom ou son adresse e-mail
  dans la liste et afficher les informations du contact trouvé.
- Empêchez l'ajout d'un contact s'il existe déjà un contact avec le même nom ou la
  même adresse e-mail.
- Ajoutez une fonction pour supprimer un contact de la liste.
- *(Optionnel)* Ajoutez des fonctions pour exporter la liste de contacts dans un
  fichier CSV (Comma Separated Values) et importer des contacts à partir de ce fichier. L'export CSV est vu en
  détail au [chapitre 08](08-le-csv.md) : faites-le d'abord avec ce que vous savez
  déjà faire sur les fichiers.

**Trois points à vérifier avant d'ouvrir la correction.**

- La liste des contacts n'est pas partagée entre deux groupes.
- Supprimer un contact absent ne plante pas.
- Un mail sans `@` est refusé avec un message lisible.

<details>
<summary>Voir une correction possible</summary>

**Un chemin possible, pas le seul.** Trois fichiers : `contact.py`, `groupe.py`,
`main.py`.

`contact.py` — la dataclass, avec les contrôles sur le mail et le téléphone :

```python
from dataclasses import dataclass
import re

@dataclass
class Contact:
    nom: str
    prenom: str
    _mail: str
    _tel: str

    @property
    def mail(self) -> str:
        return self._mail

    @mail.setter
    def mail(self, new_mail: str) -> None:
        pattern = r"^[a-zA-Z0-9._-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$"
        if re.match(pattern, new_mail):
            self._mail = new_mail
        else:
            print("Le mail n'est pas valide.")

    @property
    def tel(self) -> str:
        return self._tel

    @tel.setter
    def tel(self, new_tel: str) -> None:
        if len(new_tel) == 10 and new_tel.isdigit():
            self._tel = new_tel
        else:
            print("Le téléphone n'est pas valide.")
```

**Le piège à éviter, tel qu'il se présente vraiment.** Dans un setter, la ligne
d'affectation doit porter l'attribut **caché** : `self._mail = new_mail`. Écrire
`self.mail = new_mail` rappellerait le setter lui-même, indéfiniment, jusqu'à une
`RecursionError`. C'est l'erreur la plus fréquente quand on découvre `@property`.

`groupe.py` — la dataclass de groupe, qui porte les comportements :

```python
from dataclasses import dataclass
from contact import Contact

@dataclass
class Groupe:
    nom_groupe: str
    liste_contacts: list[Contact]

    def ajouter_contact(self, contact: Contact) -> None:
        self.liste_contacts.append(contact)

    def supprimer_contact(self, contact: Contact) -> None:
        contact_index = self.liste_contacts.index(contact)
        self.liste_contacts.pop(contact_index)

    def lister_contacts(self) -> None:
        for contact in self.liste_contacts:
            print(contact.nom, contact.prenom, contact.mail, contact.tel)
```

`main.py` — de quoi vérifier que tout fonctionne :

```python
from contact import Contact
from groupe import Groupe

if __name__ == "__main__":
    mon_groupe = Groupe("groupe", [])
    mon_contact = Contact("nom", "prenom", "example@example.com", "0600000000")
    mon_groupe.ajouter_contact(mon_contact)
    mon_groupe.lister_contacts()
    mon_groupe.supprimer_contact(mon_contact)
    mon_groupe.lister_contacts()
```

**Ce que cette correction ne fait pas, et que l'énoncé demandait.** Deux points à
traiter de votre côté :

- `supprimer_contact` utilise `list.index()` : si le contact n'est pas dans la liste,
  une `ValueError` est levée. Testez l'appartenance (`if contact in ...`) ou entourez
  l'appel d'un `try`/`except` — c'est le chapitre 05 ;
- la recherche par nom ou par mail, et le refus des doublons, ne sont pas écrits.
  Une boucle qui compare `contact.nom` ou `contact.mail` suffit ; rappelez-vous que
  `mail` passe par son getter.

**Points à retenir.**

- Deux dataclasses dans deux fichiers s'importent comme n'importe quelles classes.
- La liste de contacts est passée à la création (`Groupe("groupe", [])`) : c'est ce
  qui évite de la partager entre toutes les instances.
- Un `@property` dans une dataclass reste un `@property` : ses règles s'appliquent, à
  condition que la valeur transite par la propriété et non par l'attribut brut.

</details>

---

[← Chapitre précédent](03-poo-concepts-avances.md) · [Sommaire](Readme.md) · [Chapitre suivant →](05-les-exceptions.md)
