[← Chapitre précédent](03-poo-concepts-avances.md) · [Sommaire](Readme.md) · [Chapitre suivant →](05-les-exceptions.md)

# 04 - Les dataclasses

> Une classe qui ne fait que porter des données, c'est quatre méthodes recopiées à
> chaque fois : `__init__`, `__repr__`, `__eq__`, et parfois `__hash__`. Les
> dataclasses écrivent ces répétitions à votre place — sans supprimer les règles de
> validation, comme le montrera l'exercice.

**Durée** ≈ 45 min (lecture ≈ 15 min + atelier 25 min + réflexion) · **Prérequis** : [chapitre 02 — les briques de base](02-poo-introduction.md), [chapitre 03 — encapsulation](03-poo-concepts-avances.md)

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

---

## Objectifs

À l'issue de ce chapitre, vous serez capable de :

- **Reconnaître** le cas d'usage d'une dataclass : une classe portée par ses données.
- **Écrire** une dataclass annotée, avec une valeur par défaut et une propriété de classe.
- **Utiliser** `__post_init__` pour exécuter un traitement à la construction.
- **Combiner** dataclass et encapsulation quand une valeur doit être contrôlée.

---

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

---

## II. Sans dataclass, avec dataclass

Une classe classique qui se contente de porter deux champs :

```python
# Création d'une classe sans dataclass
class User:
    nombre_instance = 0

    def __init__(self, nom: str, prenom: str):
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
    nombre_instance: ClassVar[int] = 0  # ClassVar : propriété de classe

    def __post_init__(self):  # Méthode appelée après la construction de l'objet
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

---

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

- incrémenter une propriété de classe (comme ici) ;
- calculer un champ dérivé des autres (`self.full_name = f"{self.nom} {self.prenom}"`) ;
- valider une valeur, ou déléguer la validation à un setter.

Elle ne prend **que** `self` : les arguments ont déjà été consommés par le
constructeur généré.

---

## IV. Une dataclass protège-t-elle quoi que ce soit ?

Non. Une dataclass génère un constructeur **public** qui acceptera n'importe quelle
valeur conforme au type déclaré — et `str` accepte n'importe quelle chaîne, même vide.
Un champ peut être déclaré `_mail` ou `__mail` (chapitre 03), la dataclass ne rend pas
pour autant l'accès privé effectif.

Dès qu'une valeur doit être **contrôlée** (un mail qui contient un `@`, un âge
positif), on revient à l'encapsulation : le champ reste privé et la règle vit dans un
setter. C'est exactement le programme de l'exercice qui suit.

---

## V. Atelier

### Exercice 1 — Gestion de contacts en dataclasses (25 min)

N'oubliez pas de faire un `main.py` pour créer vos objets et utiliser leurs méthodes,
afin d'être sûr que votre code fonctionne.

Le but de l'exercice est d'utiliser des dataclasses `Contact` et `Groupe`.

**MVP (Minimum Viable Product) — création des dataclasses.**

- Créez une dataclass `Contact` avec les attributs suivants : `nom`, `prenom`, `mail`
  et `telephone`. Placez cette dataclass dans un fichier nommé `contact.py`.
- Créez une nouvelle dataclass `Groupe` avec les attributs `nom_groupe` et une
  `liste_contacts`. Placez cette dataclass dans un fichier nommé `groupe.py`.

> [!TIP] Bonus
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

**Avant d'ouvrir la correction**, vérifiez que :

- [ ] Mes deux dataclasses sont chacune dans leur fichier et s'importent proprement.
- [ ] `Groupe` reçoit une liste vide à la création, et deux groupes ne partagent pas la même liste.
- [ ] Ajouter puis lister un contact affiche nom, prénom, mail et téléphone.
- [ ] Supprimer un contact qui n'est pas dans le groupe ne fait pas planter le programme.
- [ ] Un mail sans `@` ne passe pas, et le message de refus est lisible.
- [ ] Mon `main.py` crée un groupe, y ajoute un contact, le liste, le retire, reliste.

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
    def mail(self, new_mail) -> None:
        pattern = r"^[a-zA-Z0-9._-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$"
        if re.match(pattern, new_mail):
            self._mail = new_mail
        else:
            print("Le mail n'est pas valide.")

    @property
    def tel(self) -> str:
        return self._tel

    @tel.setter
    def tel(self, new_tel) -> None:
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

## Points clés

- Une **dataclass** déclare des champs annotés et génère `__init__`, `__repr__` et
  `__eq__` : elle supprime la répétition, pas la conception.
- `ClassVar[int]` signale une **propriété de classe** : elle ne devient pas un champ
  du constructeur.
- `__post_init__(self)` s'exécute **après** le remplissage des champs : compteurs,
  champs dérivés, validations.
- L'affichage d'une dataclass est lisible par défaut ; celui d'une classe ordinaire
  ne l'est pas.
- Une dataclass **ne protège rien** : dès qu'une valeur doit être contrôlée, on garde
  le champ privé et on écrit la règle dans un setter.

---

## 🧠 Vérifiez vos acquis

*Formatif, jamais noté. Répondez sans relire le chapitre. Les réponses se déplient juste après le séparateur : ce qui compte est de repérer où vous vacillez, pas de faire 5 sur 5.*

**1.** Que génère automatiquement un `@dataclass` sur une classe déclarée avec des champs annotés ?

- A. Un constructeur, un affichage lisible et une comparaison, soit `__init__`, `__repr__` et `__eq__`
- B. Un constructeur et un destructeur, afin de libérer la mémoire des objets de données
- C. Une validation automatique des types déclarés, qui refuse une valeur mal typée
- D. Une immuabilité par défaut, qui interdit de modifier un champ après la création

**2.** Pourquoi écrire `nombre_instance: ClassVar[int] = 0` plutôt que `nombre_instance: int = 0` ?

- A. Parce que `ClassVar` interdit l'écriture de la propriété depuis une instance
- B. Parce que sans `ClassVar`, la dataclass en ferait un champ exigé par le constructeur
- C. Parce que `ClassVar` est obligatoire dès qu'une classe possède une propriété de classe
- D. Parce que `ClassVar` rend le compteur plus rapide à incrémenter que `self`

**3.** Dans une dataclass, où placer le comptage des instances créées ?

- A. Dans le constructeur généré, en ajoutant une ligne après les affectations
- B. Dans `__post_init__`, appelée par la dataclass après le remplissage des champs
- C. Dans `__repr__`, puisque c'est la méthode qui affiche les objets
- D. Dans une méthode `@staticmethod`, appelée manuellement par l'appelant à chaque création

**4.** Une dataclass déclare `age: int`. On passe `Contact(..., age="vingt")`. Que se passe-t-il ?

- A. Une `TypeError` est levée, l'annotation étant vérifiée à l'exécution
- B. L'objet est créé avec `age` égal à `"vingt"` : l'annotation documente, elle ne valide pas
- C. La valeur est convertie automatiquement, comme le ferait `int("vingt")`
- D. Le constructeur généré refuse la création et retourne `None` silencieusement

**5.** *Question ouverte (4 lignes).* Vous stockez dans une dataclass un numéro de téléphone qui doit comporter exactement 10 chiffres. Décrivez où vous placez la règle, ce que vous déclarez comme champ, et ce que vous changez dans le constructeur pour que la règle s'applique **aussi** à la création. Une phrase par point.

---

<details>
<summary>Vérifier ses réponses</summary>

### Réponses

**1. A.** Le décorateur écrit `__init__` (remplir les champs), `__repr__` (affichage lisible) et `__eq__` (comparaison champ à champ).
**Pourquoi :** c'est la définition donnée au chapitre — la dataclass supprime la répétition de ces méthodes, et rien de plus.

**2. B.** Sans `ClassVar`, l'annotation est lue comme un champ : le constructeur généré exigerait un argument `nombre_instance`, et chaque objet recevrait sa propre valeur.
**Pourquoi :** `ClassVar` dit exactement l'inverse d'un champ : « ceci appartient à la classe ». Les autres réponses prêtent à `ClassVar` des pouvoirs de contrôle ou de performance qu'il n'a pas.

**3. B.** `__post_init__` est le crochet prévu pour un traitement d'après-construction ; c'est ce que fait l'exemple du chapitre.
**Pourquoi :** on ne peut pas écrire dans un constructeur généré, et `__repr__` n'est pas un lieu d'initialisation ; une méthode statique appelée à la main serait oubliée à la première instanciation.

**4. B.** Les annotations de types ne sont pas vérifiées à l'exécution par la dataclass : `"vingt"` est accepté tel quel.
**Pourquoi :** d'où la section IV — une dataclass ne contrôle rien ; si la valeur doit être contrainte, c'est un setter (ou `__post_init__`) qui porte la règle.

**5.** Attendu : un champ privé (`_telephone: str`) dans la dataclass ; la règle (10 caractères et `isdigit()`) écrite dans un setter `@telephone.setter` ; et, pour qu'elle s'applique à la création, le passage par la propriété — donc `__post_init__` qui réaffecte `self.telephone = self._telephone`, ou l'abandon de la dataclass au profit d'un `__init__` classique écrivant `self.telephone = telephone`.
**Pourquoi :** c'est la limite montrée au chapitre : le constructeur généré écrit dans l'attribut, donc il court-circuite le setter ; soit on rejoue l'affectation par la propriété après construction, soit on reprend la main sur le constructeur.

</details>

---

[← Chapitre précédent](03-poo-concepts-avances.md) · [Sommaire](Readme.md) · [Chapitre suivant →](05-les-exceptions.md)
