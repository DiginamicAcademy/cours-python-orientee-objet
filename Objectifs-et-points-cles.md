# Objectifs et points clés

Ce fichier rassemble, chapitre par chapitre, les objectifs et les points clés
du cours. Il n'entre pas dans le support PDF : il reste à consulter en ligne.

Chaque chapitre du support n'en porte plus que le renvoi.

## 01 - Concepts et principes de programmation

À l'issue de ce chapitre, vous serez capable de :

- **Définir** la **POO** (programmation orientée objet) et ce qu'elle modélise.
- **Justifier** le choix de la POO par rapport à une écriture purement impérative.
- **Nommer** les cinq principes SOLID et les résumer en une phrase chacun.
- **Reconnaître** les principes **KISS** (Keep It Simple, Stupid), **DRY** (Don't Repeat Yourself), **YAGNI** (You Aren't Gonna Need It) et la loi de Demeter dans un code existant.

### Points clés

- La POO découpe un programme par **objets** (données + comportements), l'impératif
  par **fonctions** (instructions sur un état).
- Une classe est un **patron**, un objet en est une **instance**.
- **SOLID** : une responsabilité par classe, extensible sans modification,
  substitution cohérente, petites interfaces, dépendance aux abstractions.
- **KISS**, **DRY**, **YAGNI** et la **loi de Demeter** se repèrent dans un code
  existant : ce sont des diagnostics, pas des dogmes.
- Un programme qui marche n'est pas un programme réussi : il doit rester
  **compréhensible et modifiable**.

## 02 - Programmation orientée objet : les briques de base

À l'issue de ce chapitre, vous serez capable de :

- **Écrire** une classe Python avec un constructeur `__init__` et des méthodes.
- **Distinguer** une propriété d'instance, une propriété statique et un attribut de classe.
- **Choisir** entre méthode d'instance, méthode statique (`@staticmethod`) et méthode de classe (`@classmethod`).
- **Personnaliser** l'affichage et la comparaison d'un objet avec les méthodes magiques `__str__` et `__eq__`.

### Points clés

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

## 03 - Programmation orientée objet : concepts avancés

À l'issue de ce chapitre, vous serez capable de :

- **Organiser** des classes en hiérarchie mère/fille et réutiliser un constructeur avec `super()`.
- **Appliquer** les trois niveaux de visibilité et écrire une classe encapsulée avec `@property`.
- **Surcharger** une méthode héritée pour adapter son comportement.
- **Déclarer** une classe abstraite avec le module `abc` et distinguer abstraction et surcharge.

### Points clés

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

## 04 - Les dataclasses

À l'issue de ce chapitre, vous serez capable de :

- **Reconnaître** le cas d'usage d'une dataclass : une classe portée par ses données.
- **Écrire** une dataclass annotée, avec une valeur par défaut et une propriété de classe.
- **Utiliser** `__post_init__` pour exécuter un traitement à la construction.
- **Combiner** dataclass et encapsulation quand une valeur doit être contrôlée.

### Points clés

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

## 05 - Les exceptions

À l'issue de ce chapitre, vous serez capable de :

- **Reconnaître** une exception et savoir qu'elle est un objet d'une classe dédiée.
- **Capturer** une exception avec `try` / `except`, avec ou sans message.
- **Lever** une exception explicite avec `raise` au bon moment.
- **Garantir** une libération de ressource avec `finally` et **nommer** les exceptions usuelles.

### Points clés

- Une exception est un **événement inattendu** qui interrompt le cours normal du
  programme ; **non gérée, elle se propage** jusqu'à l'arrêt du programme.
- En Python, une exception est un **objet** d'une classe héritant d'`Exception`,
  elle-même héritant de `BaseException`.
- `try` encercle le code à risque, `except` réagit ; `as` donne accès au message ;
  `finally` s'exécute **dans tous les cas**.
- `raise` provoque une exception délibérée — c'est l'outil d'une fonction qui refuse
  des arguments invalides.
- Capturer **le type le plus précis possible** : `except Exception` est un filet de
  sécurité qui ne se pose qu'en loggeant l'erreur.
- Distinguer « pas de résultat » d'un « résultat nul » : `if resultat is not None:`
  plutôt que `if resultat:`.

## 06 - Les design patterns

À l'issue de ce chapitre, vous serez capable de :

- **Définir** un design pattern et dire ce qu'il n'est pas (une bibliothèque, une recette).
- **Reconnaître** le Singleton et le pattern State dans du code existant.
- **Écrire** une factory avec `@classmethod` qui refuse les paramètres invalides.
- **Choisir** entre instancier une classe directement et passer par une méthode de création.

### Points clés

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

## 07 - Les fichiers

À l'issue de ce chapitre, vous serez capable de :

- **Ouvrir** un fichier avec le bon mode et savoir ce que chaque lettre du mode change.
- **Garantir** la fermeture d'un fichier avec `with`.
- **Déplacer** le curseur avec `seek()` et `tell()`, et lire ligne par ligne.
- **Expliquer** l'encodage et la gestion universelle des fins de ligne.

### Points clés

- `open()` renvoie un **objet fichier** (classe `io`) ; on le manipule via un alias
  évocateur, et on le **referme**.
- `with … as` ferme le fichier automatiquement, **y compris en cas d'exception** :
  c'est la forme recommandée.
- Le mode décide de tout : `r` lit, `w` **vide puis écrit**, `a` ajoute à la fin, `x`
  crée sans écraser, `+` ajoute la capacité inverse, `b` passe en binaire.
- `readline()` consomme une ligne, `readlines()` retourne une liste de lignes **avec**
  leur `\n` ; `seek()` déplace, `tell()` informe.
- `writelines()` n'ajoute **aucun** saut de ligne : les `\n` sont à écrire dans les
  chaînes.
- Un fichier n'est que des octets : **précisez l'encodage**, et sachez que Python
  convertit les fins de ligne sauf si vous posez `newline=""`.

## 08 - Le CSV

À l'issue de ce chapitre, vous serez capable de :

- **Énoncer** les règles qui font qu'un fichier est (ou n'est pas) un CSV valide.
- **Lire** un CSV avec `csv.reader` et avec `csv.DictReader`, et choisir l'un ou l'autre.
- **Écrire** un CSV avec `csv.writer` et `csv.DictWriter`, en-tête compris.
- **Poser** `delimiter`, `quotechar` et `newline` au bon moment.

### Points clés

- Un CSV est du **texte brut tabulaire** : des enregistrements, des champs, un
  délimiteur, une ligne d'en-tête facultative mais attendue.
- Les règles d'or (une ligne = des données, pas de texte avant/après, virgule =
  séparateur) sont la raison d'être du module `csv` : il gère ce que `split()` rate.
- `csv.reader` donne des **listes indexées**, `csv.DictReader` des **dictionnaires
  indexés par l'en-tête** ; seul `DictReader` consomme l'en-tête tout seul.
- À l'écriture, `csv.writer` ajoute `\r\n` et gère les guillemets ; posez `newline`
  pour garder la main sur les fins de ligne.
- Le CSV ne transporte **aucun type** : tout est chaîne. Au-delà du tableau de
  valeurs, on passe au JSON.

## 09 - Le JSON

À l'issue de ce chapitre, vous serez capable de :

- **Lire et écrire** du JSON depuis une chaîne (`dumps` / `loads`) et depuis un fichier (`dump` / `load`).
- **Nommer** les correspondances de types entre Python et JSON, et leurs limites.
- **Sérialiser** une classe que vous avez écrite, avec un `to_dict` et un `from_dict`.
- **Enchaîner** chargement en début de programme et sauvegarde à chaque modification.

### Points clés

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
