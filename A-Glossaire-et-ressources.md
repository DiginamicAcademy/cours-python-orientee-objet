[← Chapitre précédent](09-le-json.md) · [Sommaire](Readme.md)

# Glossaire et ressources

> **Nature :** annexe de référence · **Usage :** tout au cours

Cette page rassemble les acronymes et les termes techniques du cours, deux
tableaux de méthodes à garder sous la main, et la documentation de référence —
que des liens vérifiés.

---

## Acronymes

| Sigle | Signification | En clair |
| --- | --- | --- |
| **ABC** | Abstract Base Class (classe de base abstraite) | la classe `ABC` du module `abc` : une classe qui en hérite ne s'instancie que si ses méthodes abstraites sont implémentées (chapitres 03 et 06) |
| **API** | Application Programming Interface | tout ce qu'un composant expose et sur quoi l'on peut s'appuyer : ses méthodes, ses messages d'exception |
| **CSV** | Comma-Separated Values (valeurs séparées par des virgules) | format de fichier tabulaire, une ligne par enregistrement, un délimiteur entre les champs (chapitre 08) |
| **DRY** | Don't Repeat Yourself | une information a une seule source : on réutilise au lieu de copier-coller (chapitre 01) |
| **JSON** | JavaScript Object Notation | format de données léger : objets, tableaux, chaînes, nombres, booléens, `null` (chapitre 09) |
| **KISS** | Keep It Simple, Stupid | la simplicité est une force : on évite les trouvailles inutiles (chapitre 01) |
| **MVP** | Minimum Viable Product (produit minimal viable) | la plus petite version fonctionnelle qu'on livre vite, puis on itère (chapitre 09) |
| **POO** | programmation orientée objet | paradigme qui modélise le programme en objets portant données et comportements |
| **PV** | points de vie | le compteur de vie du jeu du bonus du chapitre 09 ; son code l'affiche `HP` |
| **RPG** | Role-Playing Game (jeu de rôle) | le genre du jeu « Texte RPG » du bonus du chapitre 09 |
| **SOLID** | Single responsibility, Open/closed, Liskov substitution, Interface segregation, Dependency inversion | les cinq principes de conception, une lettre chacun — détaillés dans les termes ci-dessous (chapitre 01) |
| **TP** | travaux pratiques | le projet de fin de cours : tout le cours appliqué de bout en bout |
| **UML** | Unified Modeling Language | le langage de diagrammes pour dessiner les classes et leurs relations (chapitres 06 et 09) |
| **XP** | points d'expérience | les points qui font monter de niveau le personnage du bonus du chapitre 09 |
| **YAGNI** | You Aren't Gonna Need It | on ne code pas la fonctionnalité hypothétique : on fait ce qui sert aujourd'hui (chapitre 01) |

---

## Termes techniques clés

- **Abstraction** — ne retenir que ce que fait un objet et cacher comment il le
  fait ; en Python, une classe abstraite hérite de `ABC` et impose des méthodes
  `@abstractmethod`.
- **Attribut** — la variable portée par une classe ou par une instance : les
  données d'un objet.
- **Attribut de classe (statique)** — un attribut qui appartient à la classe et
  que toutes les instances partagent ; dans une dataclass, on l'annonce avec
  `ClassVar`.
- **Classe** — le modèle d'après lequel les objets sont fabriqués : elle définit
  attributs et méthodes communs.
- **Classe abstraite** — classe qui ne peut pas être instanciée telle quelle et
  exige des classes filles qu'elles implémentent ses méthodes abstraites
  (`ABC` + `@abstractmethod`).
- **Classe mère, classe fille** — la mère transmet ses attributs et méthodes, la
  fille les reçoit et les étend ; on dit que la fille dérive de la mère, et
  `super()` désigne la mère dans le code.
- **Constructeur** — la méthode `__init__`, appelée à chaque instanciation pour
  donner leurs valeurs initiales aux attributs de l'objet.
- **Couplage** — le degré de dépendance entre composants : plus il est faible,
  plus on modifie une partie sans casser les autres.
- **Dataclass** — classe décorée par `@dataclass`, dédiée au stockage de données
 : Python génère `__init__`, `__repr__` et `__eq__` à votre place.
- **Décorateur** — une fonction qui en habille une autre (`@dataclass`,
  `@property`, `@classmethod`) : elle lui donne un comportement sans la
  réécrire.
- **Délimiteur** — le caractère qui sépare les champs dans un fichier CSV
  (le paramètre `delimiter` du module `csv`).
- **Dependency Inversion Principle** (principe d'inversion des dépendances) — on
  dépend des abstractions, pas des détails concrets (chapitre 01).
- **Design pattern** (patron de conception) — une solution générique à un
  problème de conception récurrent ; le cours en travaille trois : Singleton,
  State et Factory Method (chapitre 06).
- **Encapsulation** — rendre les données privées (`__attribut`) et n'y permettre
  l'accès que par des méthodes contrôlées : getters et setters.
- **Encodage** — la correspondance octets-caractères d'un fichier texte ; on le
  déclare explicitement (`encoding="utf-8"`) au lieu de subir celui du système.
- **En-tête** — la première ligne d'un CSV, qui nomme les colonnes ;
  `DictReader` s'en sert pour adresser les champs par nom.
- **Exception** — un objet erreur levé pendant l'exécution ; on la lève avec
  `raise`, on la capture avec `try`/`except` ; toutes héritent de
  `BaseException`.
- **Factory Method** — patron créateur : une méthode unique (ici `from_factory`)
  choisit quelle classe instancier selon le contexte.
- **Fin de ligne** — `\r\n` sous Windows, `\n` sous Linux ; `open()` les
  convertit en lecture, `newline=` reprend la main (indispensable en CSV).
- **getter, setter** — les méthodes qui lisent et qui écrivent un attribut
  privé ; en Python le décorateur `@property` les utilise comme de simples
  attributs.
- **Héritage** — une classe fille reçoit les attributs et méthodes d'une classe
  mère : réutiliser sans recopier.
- **Instancier** — créer un objet à partir d'une classe ; l'objet obtenu est une
  instance.
- **Interface** — un contrat entièrement abstrait que les implémenteurs doivent
  honorer ; Python n'a pas de mot-clé `interface`, on l'imite avec une classe
  abstraite.
- **Liskov Substitution Principle** (principe de substitution de Liskov) — une
  classe fille doit pouvoir remplacer sa mère sans altérer le programme.
- **Loi de Demeter** — une classe ne parle qu'à ses proches collaborateurs :
  pas de chaîne d'appels qui traverse quatre objets pour récupérer une valeur.
- **Name mangling** — le renommage que Python applique aux attributs préfixés
  `__` (`_Classe__attribut`) : ils restent accessibles, mais on n'y touche pas.
- **Objet** — un exemplaire concret créé depuis une classe, avec ses propres
  valeurs d'attributs.
- **Open/Closed Principle** (principe ouvert/fermé) — on étend le code sans le
  modifier : on ajoute, on ne réécrit pas l'existant.
- **Paradigme** — une façon de concevoir les programmes : impératif (des actions
  en séquence) ou objet (des objets qui collaborent).
- **Polymorphisme** — un même appel répondu différemment selon l'objet :
  `dessiner()` ne dessine pas pareil sur un carré et sur un rond.
- **Propriété (`@property`)** — une méthode qui s'utilise comme un attribut :
  le getter en lecture, le décorateur `@nom.setter` en écriture validée.
- **Ramasse-miettes** (garbage collector) — le mécanisme qui récupère la mémoire
  des objets qui ne sont plus référencés.
- **self, cls** — `self` désigne l'objet en cours dans une méthode d'instance,
  `cls` la classe dans une méthode de classe ; on les déclare, on ne les passe
  jamais soi-même.
- **Sérialisation / désérialisation** — transformer des données en un format
  stockable ou transportable (ici JSON), et l'opération inverse au retour.
- **Single Responsibility Principle** (principe de responsabilité unique) — un
  seul rôle par classe : celle qui gère les utilisateurs n'écrit pas non plus
  dans les fichiers.
- **Singleton** — patron créateur qui garantit un seul exemplaire d'une classe,
  avec un point d'accès global (chapitre 06).
- **State** — patron de comportement : l'objet change de comportement en
  échangeant l'objet d'état auquel il délègue, au lieu d'empiler des `if`.
- **Surcharge (redéfinition)** — redéfinir dans la classe fille une méthode
  héritée de la mère pour en modifier le comportement.
- **Visibilité (public, protected, private)** — public : accessible partout ;
  `_protégé` : convention de la classe et de ses héritières ; `__privé` :
  réservé à la classe. Seul le double tiret bas est effectif en Python.
- **with (instruction)** — ouvrir une ressource et la refermer à la sortie du
  bloc, même si une exception traverse le bloc : on n'écrit plus `close()`.

---

## Trois sortes de méthodes, un tableau

La distinction vue aux chapitres 02 et 06, à retrouver en dix secondes :

| | Méthode d'instance | Méthode de classe (`@classmethod`) | Méthode statique (`@staticmethod`) |
| --- | --- | --- | --- |
| Premier paramètre | `self` (l'objet) | `cls` (la classe) | aucun implicite |
| Appel usuel | `objet.methode()` | `Classe.methode()` | `Classe.methode()` |
| Attributs d'instance | accessibles via `self` | non | non |
| Attributs de classe | accessibles | accessibles via `cls` | non |
| Usage typique | le comportement quotidien | les usines à objets (`from_factory`) | les fonctions utilitaires liées à la classe |

---

## Les méthodes magiques à garder sous la main

Les méthodes entourées de doubles tirets bas sont appelées par Python à votre
place, derrière un mot-clé ou une fonction. Le cours n'en manipule qu'une
poignée : les voici, avec les autres autour pour situer le territoire.
L'inventaire exhaustif est dans la documentation officielle (lien plus bas).

### Créer et vivre

| Méthode | Ce qu'elle personnalise | Où la voir |
| --- | --- | --- |
| `__new__` | la création de l'instance elle-même, avant `__init__` | chapitre 06, au Singleton |
| `__init__` | l'initialisation de l'objet qui vient de naître | partout dès le chapitre 02 |
| `__post_init__` | la fin de construction d'une dataclass, après `__init__` | chapitre 04 |
| `__del__` | le nettoyage juste avant qu'un objet ne disparaisse | mentionnée aux chapitres 01 et 06 |

### Se montrer

| Méthode | Ce qu'elle personnalise | Où la voir |
| --- | --- | --- |
| `__str__` | le texte de `print(objet)` et `str(objet)` | chapitre 02, générée en `__repr__` par la dataclass du 04 |
| `__repr__` | la représentation sans ambiguïté, côté débogage | chapitre 04 |
| `__eq__` | le test d'égalité `==` | chapitres 02 et 04 |
| `__bool__`, `__len__` | `bool(objet)` et `len(objet)` | à garder sous la main |

### Comparer et calculer

| Méthode | Ce qu'elle personnalise |
| --- | --- |
| `__lt__`, `__le__`, `__gt__`, `__ge__`, `__ne__` | les autres comparaisons : `<`, `<=`, `>`, `>=`, `!=` |
| `__add__`, `__sub__`, `__mul__`, `__truediv__`, `__floordiv__`, `__mod__`, `__pow__` | les arithmétiques `+`, `-`, `*`, `/`, `//`, `%`, `**` |
| `__and__`, `__or__`, `__xor__`, `__invert__`, `__lshift__`, `__rshift__` | les bit à bit `&`, `|`, `^`, `~`, `<<`, `>>` |
| `__contains__`, `__iter__`, `__next__` | l'appartenance `in` et l'itération dans un `for` |
| `__hash__` | l'empreinte qui rend l'objet utilisable comme clé de dictionnaire |

### Intercepter, entrer, durer

| Méthode | Ce qu'elle personnalise | Où la voir |
| --- | --- | --- |
| `__getattr__`, `__getattribute__`, `__setattr__`, `__delattr__`, `__dir__` | la lecture, l'écriture, la suppression des attributs et la liste de `dir()` | à garder sous la main |
| `__enter__`, `__exit__` | ce qui se joue derrière une instruction `with` | le mécanisme du chapitre 07 |
| `__copy__`, `__deepcopy__` | `copy.copy(objet)` et `copy.deepcopy(objet)` | à garder sous la main |
| `__reduce__`, `__setstate__` | la sérialisation maison (module `pickle`) | à garder sous la main |

> Les soulignés vus dans le code sans être des méthodes : `objet.__dict__`,
> `cls.__name__`, `__main__`, `__file__` sont des attributs ou des constantes,
> pas des comportements à personnaliser.

---

## Ressources utiles

### Documentation Python officielle

- **Les dataclasses** — <https://docs.python.org/fr/3/library/dataclasses.html> —
  toutes les options du décorateur `@dataclass`, en français.
- **Les exceptions (tutoriel)** —
  <https://docs.python.org/fr/3/tutorial/errors.html> — lever, capturer, propre.
- **Exceptions intégrées (référence)** —
  <https://docs.python.org/fr/3/library/exceptions.html> — la famille complète
  autour de `BaseException`.
- **Le module json** — <https://docs.python.org/fr/3/library/json.html> —
  `dump`, `dumps`, `load`, `loads` et leurs options.
- **Le module csv** — <https://docs.python.org/fr/3/library/csv.html> —
  `reader`, `writer`, `DictReader`, `DictWriter`, `delimiter`, `quotechar`.
- **La fonction open() et les fonctions intégrées** —
  <https://docs.python.org/fr/3/library/functions.html#open> — modes
  d'ouverture, `encoding`, `newline`.
- **Le module abc** — <https://docs.python.org/fr/3/library/abc.html> —
  classes et méthodes abstraites.
- **Le modèle de données (méthodes magiques)** —
  <https://docs.python.org/fr/3/reference/datamodel.html> — l'inventaire
  exhaustif de tout ce que `__...__` peut personnaliser.

### Patrons de conception

- **Le catalogue Refactoring.Guru** —
  <https://refactoring.guru/fr/design-patterns/catalog> — les design pattern
  expliqués en français, avec des exemples dans plusieurs langages.

---

## Dans ce cours

- Les exercices de chaque chapitre sont **intégrés aux chapitres 01 à 09**,
  avec leur correction formative à déplier en fin de chapitre ; l'auto-évaluation
  « Vérifiez vos acquis » clôture chaque chapitre.
- Le **TP de fin de cours** est un rendu à part entière : il attend dans le
  dossier `tp/` du dépôt et mobilise tout le programme — héritage,
  encapsulation, design pattern, exceptions et JSON.

---

[← Chapitre précédent](09-le-json.md) · [Sommaire](Readme.md)
