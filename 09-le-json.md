[← Chapitre précédent](08-le-csv.md) · [Sommaire](Readme.md) · [Chapitre suivant →](A-Glossaire-et-ressources.md)

# 09 - Le JSON

> Le JSON est ce qui permet à vos objets de survivre à la fin du programme : une
> bibliothèque, un inventaire de jeu, une configuration, écrits dans un fichier que
> n'importe quelle autre application saura lire. Ce chapitre ferme la boucle — et
> l'exercice final mobilise tout le cours.

**Durée** ≈ 55 min (lecture ≈ 20 min + atelier 30 min + réflexion) · **Prérequis** : [chapitre 07 — les fichiers](07-les-fichiers.md), [chapitre 08 — le CSV](08-le-csv.md)

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

---

## Objectifs

À l'issue de ce chapitre, vous serez capable de :

- **Lire et écrire** du JSON depuis une chaîne (`dumps` / `loads`) et depuis un fichier (`dump` / `load`).
- **Nommer** les correspondances de types entre Python et JSON, et leurs limites.
- **Sérialiser** une classe que vous avez écrite, avec un `to_dict` et un `from_dict`.
- **Enchaîner** chargement en début de programme et sauvegarde à chaque modification.

---

## I. C'est quoi le JSON ?

**JSON** (JavaScript Object Notation) est un format de données léger qui permet de
stocker et d'échanger des données entre les applications. Il est facile à lire et à
écrire pour les humains, et facile à analyser et à générer pour les machines.

Voici à quoi ressemblent des données JSON :

```json
{
  "nom": "John",
  "prenom": "Doe",
  "age": 30
}
```

Comparé au **CSV** (Comma Separated Values) du chapitre précédent, le JSON accepte **l'imbrication** : un objet peut
contenir une liste d'objets, qui contient elle-même un objet. C'est ce qui le rend
capable de représenter un modèle objet, et pas seulement un tableau.

---

## II. Sérialiser et désérialiser une chaîne

La **sérialisation** est le processus de conversion de données en un format JSON. La
**désérialisation** est le processus inverse : la conversion de données JSON en un
format utilisable en Python.

En Python, on utilise le module `json` (bibliothèque standard) pour travailler avec des
données JSON.

```python
import json

# Conversion d'un dictionnaire Python en JSON
data = {"nom": "John", "prenom": "Doe", "age": 30}
json_data = json.dumps(data)
print(json_data)  # {"nom": "John", "prenom": "Doe", "age": 30}

# Conversion de JSON en dictionnaire Python
json_str = '{"nom": "Alice", "prenom": "Smith", "age": 25}'
python_data = json.loads(json_str)
print(python_data)  # {'nom': 'Alice', 'prenom': 'Smith', 'age': 25}
```

Retenez la mnemonic : le **`s`** de `dumps` et `loads` signifie **string**. Ces deux
méthodes manipulent des **chaînes de caractères** en mémoire, pas des fichiers.

Le type du résultat compte : `json.dumps` renvoie une `str` (à écrire vous-même dans un
fichier si besoin), et `json.loads` consomme une `str` — jamais un objet fichier ouvert.

---

## III. Sérialiser et désérialiser un fichier

Sans le `s`, les deux méthodes travaillent directement avec un **objet fichier**
(chapitre 07) :

```python
import json

# Écrire dans un fichier
with open("data.json", "w") as fichier_json:
    json.dump({"nom": "John", "prenom": "Doe", "age": 30}, fichier_json, indent=4)

# Lire depuis un fichier
with open("data.json", "r") as fichier_json:
    contenu = json.load(fichier_json)
print(contenu["prenom"])  # Doe
```

`indent=4` rend le fichier lisible par un humain, en développant chaque niveau
d'imbrication. Sans lui, tout tient sur une ligne — parfaitement valide, parfaitement
illisible en relecture.

Si le fichier n'existe pas encore, `json.load` lèvera une `FileNotFoundError` : un
programme qui démarre doit gérer le **premier lancement**, où le fichier de données
n'existe pas encore (l'exercice vous le fait écrire).

---

## IV. La correspondance des types

Lors de la sérialisation et de la désérialisation, les types de données Python sont
convertis en équivalents JSON, et réciproquement.

### A. Ce qui passe sans rien faire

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

Deux détails à connaître, parce qu'ils surprennent à la relecture :

- le **tuple** devient un tableau JSON, et ressort de la désérialisation en tant que
  **liste** : le tuple n'a pas d'équivalent en JSON, l'information est perdue ;
- les **clés** d'un dictionnaire doivent être des chaînes : un dictionnaire à clés
  entières ressort avec des clés **en texte** (`{1: "a"}` devient `{"1": "a"}`).

### B. Ce que `json` refuse par défaut

Les types suivants n'ont **pas** d'équivalent JSON : `set`, `complex`, `datetime`,
`Decimal`, `bytes`, et **vos classes**. Un `json.dumps` sur l'un d'eux lève une
`TypeError` du type :

```text
TypeError: Object of type set is not JSON serializable
```

Trois issues possibles, de la plus simple à la plus propre :

- convertir **avant** de sérialiser (`list(mon_ensemble)`, `str(ma_date)`,
  `float(mon_decimal)`) ;
- passer un `default=` à `json.dumps`, qui dira comment transformer un objet inconnu
  (`default=str` suffit pour dépanner) ;
- écrire soi-même la représentation de **ses** classes — c'est la section V, et le
  programme de l'exercice.

Un objet sérialisé via `str(ma_date)` revient **en chaîne de caractères** : c'est à
vous de le reconvertir au retour. Le JSON ne se souvient pas du type d'origine.

---

## V. Sérialiser ses propres objets

Une classe ne se sérialise pas toute seule : `json` ne connaît que les huit types de la
section IV.A. Le pont standard est un aller-retour **objet ↔ dictionnaire** :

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

`to_dict` expose ce que l'objet accepte de montrer ; `from_dict`, en `@classmethod`,
reconstruit l'objet — et comme toujours avec `cls`, une classe fille hérite du méthode
sans avoir à la réécrire.

C'est exactement le raisonnement à l'œuvre dans l'exercice : la liste des livres d'une
bibliothèque devient une **liste de dictionnaires**, qui devient un fichier JSON.

> [!TIP] Un fichier, un contrat
> Le fichier JSON que produit votre programme devient une donnée d'entrée de son
> exécution suivante. Si vous changez un nom de clé, l'ancien fichier ne se charge
> plus : prévoyez le coup (`donnees.get("disponible", True)` plutôt que
> `donnees["disponible"]`).

---

## VI. Ateliers

### Exercice 1 — Une bibliothèque persistée en JSON (30 min)

**MVP — version minimale.**

1. Créez une classe de base appelée `Livre` avec les attributs : titre, auteur et année
   de publication. Cette classe devrait également inclure une méthode pour afficher les
   détails du livre.
2. Créez une classe `Bibliotheque` qui permet d'ajouter, retirer et lister les livres
   disponibles. Pour l'instant, vous pouvez utiliser des listes pour stocker les livres
   dans la bibliothèque.
3. Créez un programme principal qui vous permet de :
   - ajouter un livre à la bibliothèque ;
   - retirer un livre de la bibliothèque ;
   - afficher la liste des livres disponibles dans la bibliothèque.

**Améliorations.**

4. Ajoutez une classe dérivée `LivreEmpruntable` qui hérite de la classe `Livre`. Cette
   classe devrait inclure un attribut `disponible` pour suivre l'état de l'emprunt
   (initialisé à `True` par défaut). La méthode d'affichage des détails devrait être
   mise à jour pour indiquer l'état de disponibilité.
5. Modifiez la classe `Bibliotheque` pour qu'elle prenne en charge les opérations
   d'emprunt et de retour de livres. Assurez-vous que la disponibilité des livres est
   correctement mise à jour.
6. Ajoutez un programme principal amélioré qui permet aux utilisateurs d'emprunter et de
   retourner des livres.

**Base de données de livres en JSON.**

7. Créez un fichier JSON nommé `bibliotheque.json` pour stocker les informations sur les
   livres de la bibliothèque. Lorsque le programme démarre, il devrait charger les
   données du fichier JSON dans la bibliothèque.
8. À chaque modification de la bibliothèque (ajout, retrait, emprunt, retour), mettez à
   jour le fichier JSON pour refléter ces changements.
9. Ajoutez une fonctionnalité permettant de rechercher des livres par titre dans la
   bibliothèque en utilisant des données JSON.
10. Améliorez l'interface utilisateur du programme principal en ajoutant des options
    pour effectuer ces opérations.

**Avant d'ouvrir la correction**, vérifiez que :

- [ ] `Livre` sait afficher ses trois informations, et `Bibliotheque` sait lister ses livres.
- [ ] Retirer un livre qui n'y est pas affiche un message au lieu de planter.
- [ ] `LivreEmpruntable` hérite de `Livre`, démarre à `disponible = True`, et l'affiche.
- [ ] Emprunter un livre déjà emprunté est refusé ; retourner un livre en rayon l'est aussi.
- [ ] Le programme démarre sans erreur **même si `bibliotheque.json` n'existe pas**.
- [ ] Après un ajout, je peux ouvrir le fichier à la main et y lire mon livre.
- [ ] Après un redémarrage, mes livres sont rechargés, avec leur état de disponibilité.
- [ ] Une recherche par titre renvoie le livre trouvé, et un message clair sinon.

<details>
<summary>Voir une correction possible</summary>

**Un chemin possible, pas le seul.** La correction du fond se découpe en trois
versions successives — la MVP (deux classes et un `main.py`), la version avec les
améliorations (emprunts et retours), et la version avec la base de données JSON. Seule
la dernière est développée ici, les deux autres n'étant que des retranchements :
`LivreEmpruntable` n'existe pas dans la MVP, et les méthodes `emprunter_livre` /
`retourner_livre` n'apparaissent qu'avec les améliorations.

Fichiers : `livre.py`, `livre_empruntable.py`, `bibliotheque.py`, `main.py`,
`bibliotheque.json`.

`livre.py` — la classe de base :

```python
class Livre:
    def __init__(self, titre, auteur, annee_publication):
        self.titre = titre
        self.auteur = auteur
        self.annee_publication = annee_publication

    def afficher_details(self):
        print(f"Titre: {self.titre}")
        print(f"Auteur: {self.auteur}")
        print(f"Année de publication: {self.annee_publication}")
```

`livre_empruntable.py` — la classe dérivée, qui surcharge l'affichage :

```python
from livre import Livre

class LivreEmpruntable(Livre):
    def __init__(self, titre, auteur, annee_publication):
        super().__init__(titre, auteur, annee_publication)
        self.disponible = True

    def afficher_details(self):
        disponibilite = "disponible" if self.disponible else "emprunté"
        print(f"Titre: {self.titre} - Auteur: {self.auteur} - "
              f"Année de publication: {self.annee_publication} - État: {disponibilite}")
```

`bibliotheque.py` — les collections, les emprunts, et le passage par le JSON :

```python
import json
from livre import Livre
from livre_empruntable import LivreEmpruntable

class Bibliotheque:
    def __init__(self):
        self.livres = []

    def ajouter_livre(self, livre):
        self.livres.append(livre)

    def retirer_livre(self, titre):
        for livre in self.livres:
            if livre.titre == titre:
                self.livres.remove(livre)
                return
        print(f"Le livre avec le titre '{titre}' n'est pas dans la bibliothèque.")

    def lister_livres(self):
        for livre in self.livres:
            livre.afficher_details()

    def emprunter_livre(self, titre):
        for livre in self.livres:
            if (livre.titre == titre
                    and isinstance(livre, LivreEmpruntable)
                    and livre.disponible):
                livre.disponible = False
                print(f"Le livre '{livre.titre}' a été emprunté.")
                return
        print(f"Le livre avec le titre '{titre}' n'est pas disponible pour l'emprunt.")

    def retourner_livre(self, titre):
        for livre in self.livres:
            if (livre.titre == titre
                    and isinstance(livre, LivreEmpruntable)
                    and not livre.disponible):
                livre.disponible = True
                print(f"Le livre '{livre.titre}' a été retourné à la bibliothèque.")
                return
        print(f"Le livre avec le titre '{titre}' ne peut pas être retourné.")

    def charger_bibliotheque(self):
        try:
            with open("bibliotheque.json", "r") as fichier_json:
                data = json.load(fichier_json)
                for livre_data in data:
                    if livre_data["disponible"]:
                        livre = LivreEmpruntable(
                            livre_data["titre"],
                            livre_data["auteur"],
                            livre_data["annee_publication"],
                        )
                    else:
                        livre = Livre(
                            livre_data["titre"],
                            livre_data["auteur"],
                            livre_data["annee_publication"],
                        )
                    self.livres.append(livre)
        except FileNotFoundError:
            print("Le fichier 'bibliotheque.json' n'existe pas. La bibliothèque est vide.")

    def sauvegarder_bibliotheque(self):
        data = []
        for livre in self.livres:
            livre_data = {
                "titre": livre.titre,
                "auteur": livre.auteur,
                "annee_publication": livre.annee_publication,
                "disponible": isinstance(livre, LivreEmpruntable) and livre.disponible,
            }
            data.append(livre_data)

        with open("bibliotheque.json", "w") as fichier_json:
            json.dump(data, fichier_json, indent=4)
```

Le fichier produit, après deux ajouts, a cette forme — une **liste** d'**objets**, avec
`indent=4` :

```json
[
    {
        "titre": "robin",
        "auteur": "hotton",
        "annee_publication": "2023",
        "disponible": true
    },
    {
        "titre": "mai",
        "auteur": "traore",
        "annee_publication": "2023",
        "disponible": true
    }
]
```

**Ce que cette correction ne fait pas, et que l'énoncé demandait.** Trois points à
traiter de votre côté :

- la recherche par titre (étape 9) n'est pas écrite : une méthode qui parcourt
  `self.livres` et compare `livre.titre` suffit, en pensant à `lower()` si vous voulez
  être tolérant à la casse ;
- **la sauvegarde ne reconstruit pas le bon type** : `charger_bibliotheque` crée un
  `LivreEmpruntable` si `disponible` vaut `True`, et un simple `Livre` sinon. Un livre
  emprunté revient donc de la sauvegarde **amputé** de son attribut `disponible`, et ne
  pourra plus jamais être retourné. La clé `disponible` dit un **état**, pas un
  **type** : il faut une clé de type (`"classe": "LivreEmpruntable"`) ou décider du type
  autrement ;
- `annee_publication` est écrit `"2023"` **entre guillemets** dans le fichier : c'est
  une chaîne, pas un nombre. C'est le JSON qui le dit — et le vôtre le rechargera en
  chaîne. Si l'année doit être un `int`, il faut la convertir à l'écriture (ou à la
  lecture), sinon un tri par année comparera du texte.

**Points à retenir.**

- `json.dump` / `json.load` travaillent sur un objet fichier, `json.dumps` / `json.loads`
  sur une chaîne.
- Le `try` autour du chargement n'est pas un ornement : sans lui, le premier lancement
  du programme s'arrête sur un fichier qui n'a aucune raison d'exister encore.
- Une liste d'objets Python se sérialise en une **liste de dictionnaires** : c'est le
  pont entre votre modèle et le format.
- `isinstance(livre, LivreEmpruntable)` teste le **type** d'un objet ; ici il protège
  les méthodes d'emprunt contre une classe qui ne sait pas les gérer.

</details>

### Exercice 2 — Bonus : Texte RPG (hors temps)

Cet exercice est un **bonus** : il va plus loin que les 55 minutes du chapitre et se
poursuivre pendant le TP ou à la maison. Il mobilise tout le cours — héritage,
abstraction, encapsulation, factory, exceptions, fichiers, JSON.

> [!INFO] MVP
> **MVP** (Minimum Viable Product, produit minimal viable) : il faut rendre au plus vite
> le MVP au client, puis itérer sur le code pour ajouter des fonctionnalités et corriger
> les bugs.

> [!TIP] Méthodologie de travail
> Avant de commencer, faites une première représentation en pseudo-UML (Unified Modeling
> Language) afin de structurer votre pensée, et donc votre code.

![Représentation pseudo-UML du jeu Texte RPG](assets/uml-texte-rpg.png)

**MVP.**

1. Créez un jeu en ligne de commande avec un personnage et un ennemi.
2. Le personnage a un nom, des points de vie (PV) et peut attaquer.
3. L'ennemi a un nom, des PV et peut attaquer.
4. Le jeu débute avec le personnage qui affronte un ennemi.
5. Affichez les informations sur le personnage et l'ennemi, et permettez au joueur de
   choisir d'attaquer l'ennemi.

**Ajouts potentiels.**

6. Améliorez le jeu en ajoutant une fonctionnalité qui permet à l'ennemi d'attaquer le
   personnage.
7. Introduisez des statistiques pour le personnage, telles que des dégâts supplémentaires,
   des points de vie supplémentaires, et les points d'expérience (XP).
8. Introduisez un système de niveau pour le personnage.
9. Permettez au personnage de gagner de l'expérience à la fin de chaque combat gagné
   contre un ennemi, et de monter en niveau.
10. Dans le cas où le combat est perdu, le personnage perd un niveau.

**Fonctionnalités premium.**

11. Ajoutez un inventaire pour le personnage.
12. Introduisez des objets, tels que des potions de soin qui restaurent les points de
    vie du personnage.
13. Permettez au personnage d'équiper des articles, tels que des armes ou des armures,
    pour améliorer ses statistiques.
14. Limitez le personnage à un type d'équipement (casque, armure, arme, etc.) par
    emplacement, offrant un choix stratégique au joueur.
15. Implémentez un système de sauvegarde et de chargement de la partie, permettant au
    joueur de revenir à sa progression précédente.

> [!INFO] Objet et équipement
> Ils sont lâchés aléatoirement par les monstres à leur mort.

<details>
<summary>Voir une piste de correction</summary>

**Le MVP, d'abord.** Deux classes et une boucle de jeu, sans héritage ni abstraction —
c'est volontaire, c'est la première itération :

```python
import random

class Personnage:
    def __init__(self, nom, points_de_vie, points_attaque):
        self.nom = nom
        self.points_de_vie = points_de_vie
        self.points_attaque = points_attaque

    def attaquer(self, cible):
        degats = random.randint(0, self.points_attaque)
        cible.points_de_vie -= degats
        print(f"{self.nom} attaque {cible.nom} et lui inflige {degats} points de dégâts."
              f" Il lui reste {cible.points_de_vie if cible.points_de_vie > 0 else 0} HP")


class Ennemi:
    def __init__(self, nom, points_de_vie):
        self.nom = nom
        self.points_de_vie = points_de_vie


joueur = Personnage("Joueur", 100, 20)

while True:
    ennemi = Ennemi("Sac à patate", 50)
    print(f"L'ennemi {ennemi.nom} est apparu !\n{ennemi.nom} a {ennemi.points_de_vie} HP")
    while ennemi.points_de_vie > 0:
        joueur.attaquer(ennemi)
    print(f"{ennemi.nom} est vaincu.")

    continuer = input("Voulez-vous continuer le jeu ? (O/N): ")
    if continuer.upper() != 'O':
        break

print("Fin du jeu.")
```

**Une seule borne à poser tout de suite.** `points_de_vie` vaut `-7` après un coup de
trop : l'affichage corrige le chiffre, mais la donnée reste fausse. Le setter du
chapitre 03 règle le problème à la racine :

```python
@points_de_vie.setter
def points_de_vie(self, valeur: int) -> None:
    if valeur <= 0:
        self._points_de_vie = 0
    elif valeur >= self._points_de_vie_max:
        self._points_de_vie = self._points_de_vie_max
    else:
        self._points_de_vie = valeur
```

Le garde-fou haut (`points_de_vie_max`) prend tout son sens avec les potions de soin de
l'étape 12 : soigner au-delà du maximum ne doit pas rendre le personnage plus solide
qu'il ne l'était.

**La deuxième itération, en une phrase par étape.** Quand le MVP tourne, les étapes 6 à
10 se posent sur une classe abstraite commune au joueur et aux monstres — `Entity(ABC)`
(**ABC** — Abstract Base Classes),
qui porte `points_de_vie`, `points_attaque`, la méthode `attaquer(cible)` et une méthode
abstraite propre à chaque créature (un `bruit()`) ; `Player` et `Monstre` en dérivent,
et `Goblin` / `Dragon` dérivent de `Monstre`. Le nom de chaque créature se déduit de
`self.__class__.__name__`, ce qui évite de le ressaisir à chaque constructeur. Les
étapes 11 à 14 ajoutent une classe `Objet` et un inventaire porté par `Player` ; les
étapes 15 (sauvegarde / chargement) ne sont rien d'autre que le `to_dict` /
`from_dict` de la section V, appliqué à l'inventaire et aux statistiques.

**Points à retenir.**

- Rendre le MVP **avant** d'abstraire : on ne sait pas encore quelles méthodes seront
  communes aux deux classes avant de les avoir écrites une première fois.
- Un setter est le bon endroit pour une borne de valeur : la règle tient quel que soit
  l'appelant.
- Une classe abstraite apparaît quand **deux** classes se répètent — pas avant.

</details>

---

## Points clés

- Le JSON est un format **léger, imbriquable, universel** : il représente un modèle,
  pas seulement un tableau.
- `dumps` / `loads` sur une **chaîne**, `dump` / `load` sur un **fichier** ; `indent=4`
  rend le fichier lisible.
- Huit types Python traversent le JSON sans rien faire ; `set`, `complex`, `datetime`,
  `Decimal`, `bytes` et **vos classes** lèvent une `TypeError` sans conversion de votre
  part.
- Un tuple devient une liste, une clé entière devient du texte : le JSON ne retient pas
  vos types.
- Pour persister une classe, on écrit **`to_dict`** et **`from_dict`** : le JSON ne
  sérialise que des dictionnaires.
- Le fichier de sortie est l'**entrée** du prochain lancement : traitez l'absence du
  fichier, et tolérez une clé manquante.

---

## 🧠 Vérifiez vos acquis

*Formatif, jamais noté. Répondez sans relire le chapitre. Les réponses se déplient juste après le séparateur : ce qui compte est de repérer où vous vacillez, pas de faire 5 sur 5.*

**1.** Vous voulez écrire un dictionnaire dans un fichier JSON. Quelle méthode utilisez-vous ?

- A. `json.dumps()`, car c'est la méthode de sérialisation, puis on referme le fichier
- B. `json.dump()`, car sans le `s` la méthode prend en charge l'objet fichier ouvert
- C. `json.loads()`, car le fichier contient déjà du texte à convertir
- D. `json.dump(data)`, qui crée le fichier tout seul, chemin compris

**2.** `json.dumps({"a": (1, 2), "b": {1: "x"}})` puis `json.loads(...)` sur le résultat. Que retrouve-t-on ?

- A. Exactement la même structure, le JSON conservant les types d'origine
- B. Une liste à la place du tuple, et la clé `"1"` en texte au lieu de l'entier 1
- C. Une `TypeError`, le tuple n'étant pas un type sérialisable
- D. Une liste à la place du tuple, mais la clé entière restaurée telle quelle

**3.** Un programme qui démarre appelle `json.load()` sur son fichier de configuration, qui n'a jamais été créé. Que se passe-t-il ?

- A. Un dictionnaire vide est retourné, le fichier étant considéré comme vide
- B. Une `FileNotFoundError` est levée, qu'il faut donc capturer au démarrage
- C. Le fichier est créé automatiquement, prêt à recevoir la première sauvegarde
- D. Une `JSONDecodeError`, le fichier absent étant illisible par définition

**4.** Pourquoi une classe comme `Livre` ne se sérialise-t-elle pas directement en JSON ?

- A. Parce que le JSON ne représente pas les méthodes, et ne connaît que ses propres types
- B. Parce que les attributs d'instance sont privés et donc illisibles depuis `json`
- C. Parce qu'il faut d'abord décorer la classe avec un `@dataclass`
- D. Parce que `json.dump` refuse toute classe qui n'est pas définie dans le module principal

**5.** *Question ouverte (4 lignes).* Votre bibliothèque enregistre ses livres dans `bibliotheque.json`. Vous renommez la clé `annee_publication` en `parution` dans le code, sans toucher au fichier existant. Décrivez ce qui se passe au chargement, puis ce que vous écririez pour que le programme survive aux deux formats, et nommez la méthode JSON qui lit une clé qui pourrait manquer.

---

<details>
<summary>Vérifier ses réponses</summary>

### Réponses

**1. B.** `dump` (sans `s`) prend un objet fichier ouvert et y écrit le JSON ; `dumps` produit une chaîne qu'il faudrait ensuite écrire soi-même.
**Pourquoi :** le `s` signifie *string* ; `dump` ne crée pas le fichier, c'est `open()` qui le fait, d'où le `with` du chapitre.

**2. B.** Le tuple ressort en **liste** (le JSON n'a pas de tuple) et les clés de dictionnaire sont nécessairement des **chaînes**, donc `1` devient `"1"`.
**Pourquoi :** c'est la section IV.A — le JSON ne se souvient pas du type d'origine ; seule la valeur est conservée, pas sa représentation Python.

**3. B.** `json.load` ouvre et lit : sans fichier, c'est une `FileNotFoundError` — jamais un dictionnaire vide ni une erreur de décodage.
**Pourquoi :** c'est le premier lancement, cas normal de la vie d'un programme ; d'où le `try` / `except FileNotFoundError` de `charger_bibliotheque` dans l'exercice.

**4. A.** Le JSON décrit des **données** : objets, tableaux, chaînes, nombres, booléens, `null`. Une classe porte aussi des méthodes, un type, une hiérarchie — rien de tout cela n'existe en JSON.
**Pourquoi :** d'où `to_dict` / `from_dict`, qui décrivent explicitement ce qui part et ce qui revient ; `@dataclass` ne change rien à l'affaire (`json` ne la connaît pas non plus).

**5.** Attendu : au chargement, `livre_data["annee_publication"]` lève une `KeyError` sur l'ancien fichier, car la clé n'existe plus dans le code — ou, selon le sens du renommage, `donnees["parution"]` lève une `KeyError` sur l'ancien fichier ; la parade est `donnees.get("parution", donnees.get("annee_publication", None))` (ou un `try/except KeyError`) pour accepter les deux écritures ; la méthode citée est `dict.get()`, qui retourne une valeur par défaut au lieu de lever.
**Pourquoi :** le fichier JSON est un contrat entre deux exécutions du programme ; casser un nom de clé est un changement **cassant**, et `get()` est l'outil prévu pour tolérer une clé absente.

</details>

---

[← Chapitre précédent](08-le-csv.md) · [Sommaire](Readme.md) · [Chapitre suivant →](A-Glossaire-et-ressources.md)
