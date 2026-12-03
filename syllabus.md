# Syllabus — Python orienté objet

## 1. Fiche signalétique

| Champ | Valeur |
| --- | --- |
| Intitulé | Python orienté objet |
| Titre RNCP | RNCP37873 — TP - Concepteur développeur d'applications (niveau 6) |
| Bloc visé | Aucun bloc optionnel déclaré |
| Durée | 2 jours, soit 14 heures |
| Version du support | v0.2 du cours public (commit `d74c51c`) |
| Mise à jour | 3 décembre 2026 |

## 2. Public visé

Ce module s'adresse aux apprenants inscrits au titre **RNCP37873 — TP - Concepteur
développeur d'applications (niveau 6)**. Il y constitue le module de programmation
orientée objet en Python. Aucun bloc optionnel du titre n'est spécifiquement visé par
la déclaration du cours.

## 3. Prérequis

- Avoir suivi le cours **Python impératif**, ou disposer de l'équivalent : variables et
  types, fonctions, listes, dictionnaires, conditions et boucles.
- Aucune connaissance préalable de la programmation orientée objet n'est supposée : le
  chapitre 01 part de zéro.
- **Python 3.10 ou plus récent.** Le TP s'appuie sur des écritures apparues à cette
  version (`match` / `case`, `X | None`).
- Un poste avec Python et un éditeur installés, vus dans le cours impératif.

## 4. Objectifs pédagogiques et contribution au bloc

### Objectifs pédagogiques

À l'issue du module, les apprenants seront capables de :

- **Justifier** la programmation orientée objet face à une écriture purement impérative,
  et nommer les principes qui rendent un code facile à faire vivre.
- **Écrire** une classe Python : constructeur `__init__`, propriétés d'instance,
  méthodes d'instance, statiques et de classe, affichage et comparaison avec `__str__`
  et `__eq__`.
- **Encapsuler** une valeur sensible : niveaux de visibilité, lecture par `@property`,
  écriture contrôlée.
- **Organiser** des classes en hiérarchie : héritage, `super()`, surcharge d'une méthode
  héritée, classe abstraite avec le module `abc`.
- **Écrire** une dataclass annotée, avec une valeur par défaut, un `__post_init__` et une
  factory en `@classmethod`.
- **Lever** et **capturer** une exception au bon endroit, jusqu'à l'exception
  personnalisée que le métier exige.
- **Reconnaître** et **utiliser** trois design patterns : Singleton, State, Factory
  Method.
- **Lire et écrire** des fichiers, du CSV et du JSON, et persister une classe écrite
  dans le module.

### Contribution au titre RNCP37873

Le module travaille les compétences suivantes du référentiel :

- **BC01 — Développer une application sécurisée : Développer des composants métier.**
  Les apprenants écrivent des classes métier complètes, encapsulent les données
  sensibles, contrôlent les valeurs à la création comme à la modification, composent des
  objets et implémentent les méthodes magiques attendues.
- **BC02 — Concevoir et développer une application sécurisée organisée en couches :
  Définir l'architecture logicielle d'une application.** Les apprenants appliquent les
  principes SOLID, KISS, DRY, YAGNI et la loi de Demeter, organisent des classes en
  hiérarchies, définissent des abstractions et mettent en œuvre les design patterns
  Singleton, State et Factory Method.

## 5. Programme minuté

Le découpage en deux journées est un **parcours conseillé, pas un horaire imposé** : les
supports restent ouverts après la formation et chacun avance à son rythme. Les durées
sont celles annoncées en tête de chaque chapitre — lecture, atelier et réflexion
compris.

### Journée 1 — poser les bases de l'objet (300 min)

| # | Chapitre | Contenu | Durée |
| --- | --- | --- | --- |
| 01 | Concepts et principes de programmation | POO et impératif, principes SOLID, KISS, DRY, YAGNI, loi de Demeter | 30 min |
| 02 | Programmation orientée objet : les briques de base | classe, constructeur, propriétés, méthodes d'instance, statiques et de classe, `__str__`, `__eq__` ; exercice de la classe `Animal` (50 min) | 95 min |
| 03 | Programmation orientée objet : concepts avancés | héritage, `super()`, visibilité, encapsulation, `@property`, surcharge, abstraction avec `abc` ; atelier de reprise de l'exercice `Animal` (20 min) | 65 min |
| 04 | Les dataclasses | champs annotés, `ClassVar`, `__post_init__`, combinaison avec l'encapsulation ; exercice de gestion de contacts (25 min) | 45 min |
| 05 | Les exceptions | `try`, `except`, `raise`, `finally`, hiérarchie des exceptions, exception personnalisée ; exercices calculatrice et exception personnalisée (35 min) | 65 min |
| | **Total journée 1** | | **300 min** |

### Journée 2 — faire vivre et faire durer (205 min)

| # | Chapitre | Contenu | Durée |
| --- | --- | --- | --- |
| 06 | Les design patterns | définition d'un pattern, Singleton, State, Factory Method ; exercice `VehiculeFactory` (30 min) | 60 min |
| 07 | Les fichiers | modes d'ouverture, `with`, `seek()` et `tell()`, encodage, fins de ligne | 60 min |
| 08 | Le CSV | règles du format, `csv.reader`, `csv.DictReader`, `csv.writer`, `csv.DictWriter`, `delimiter`, `quotechar`, `newline` | 30 min |
| 09 | Le JSON | `dumps` / `loads`, `dump` / `load`, sérialisation d'une classe ; exercice de bibliothèque persistée (30 min), bonus Texte RPG | 55 min |
| | **Total journée 2** | | **205 min** |

### TP de clôture

| Sujet | Contenu | Durée |
| --- | --- | --- |
| TP noté — L'entreprise et ses comptes | encapsulation, dataclass et factory, clients et comptes bancaires ; exercices 1 à 3 exigés (90 min), exercice 4 bonus (30 min) | ≈ 2 h, rendu hors temps de présence |

Les neuf chapitres totalisent **≈ 8 h 25** (505 min) ; le TP ajoute **≈ 2 h**, hors
temps de présence.

## 6. Méthodes pédagogiques

- Chaque chapitre s'ouvre sur ses objectifs, développe la notion, propose un ou plusieurs
  exercices avec leur correction dépliable, puis se termine par les points clés et une
  auto-évaluation formative « Vérifiez vos acquis ».
- Les exercices sont intégrés aux chapitres, à l'endroit où la notion est enseignée. Leur
  durée est indiquée dans l'énoncé.
- La progression part de la lecture et d'ateliers courts, puis conduit à des ateliers de
  20 à 50 minutes et à un TP réalisé depuis une page blanche, sans squelette ni données
  fournies.
- Le TP de clôture applique l'ensemble du programme à un seul contexte ; le QCM
  évaluatif porte sur les neuf chapitres.

## 7. Moyens

- Neuf chapitres et une annexe « Glossaire et ressources », en Markdown dans le dépôt
  public du cours.
- Support complet en PDF assemblé à chaque version du cours, dans la section *Releases*
  du dépôt public.
- Exercices et corrections formatives intégrés aux chapitres ; sujet du TP dans le
  dossier `tp/`.
- Python 3.10 ou plus récent et un éditeur ; les exercices et le TP n'utilisent que la
  bibliothèque standard.
- QCM exporté au format Moodle pour la session d'évaluation.

## 8. Modalités d'évaluation

- **Auto-évaluation formative.** Les questions « Vérifiez vos acquis » de chaque chapitre
  ne sont jamais notées ; leurs réponses se déplient après l'énoncé.
- **TP noté — L'entreprise et ses comptes.** Trois exercices exigés et un exercice bonus,
  rendus sous forme d'un fichier par exercice, exécutables avec Python 3.10 ou plus. Le
  TP se fait hors temps de présence, en environ 2 heures. Le barème prévu est de 4 points
  pour l'exercice 1, 6 points pour l'exercice 2 et 10 points pour l'exercice 3 ; le bonus
  apporte 5 points, la note étant plafonnée à 20. La correction du TP n'est pas publiée.
- **QCM évaluatif.** 15 items, 25 minutes, 1 point par item. Le seuil de réussite est de
  0,7, soit 11 bonnes réponses sur 15 (10,5/20). La note sur 20 s'obtient en multipliant
  le nombre de bonnes réponses par 4/3. Aucun item n'est éliminatoire et une réponse
  fausse ne retire pas de point.
- **Choix de la note.** Le formateur choisit, au moment de saisir les notes, celle du TP
  ou celle du QCM qu'il remonte au bulletin.

## 9. Accessibilité

Le support de cours est disponible en Markdown dans le dépôt public et en PDF dans les
*Releases* ; le PDF se lit hors connexion. Les exercices et le TP s'exécutent avec
Python 3.10 ou plus récent et la bibliothèque standard, sans dépendance externe.

## 10. Ressources

- Dépôt public du cours : <https://github.com/DiginamicAcademy/cours-python-orientee-objet>
- Glossaire et ressources du cours : annexe `A-Glossaire-et-ressources.md` du dépôt
  public.
- Fiche France Compétences du titre : <https://www.francecompetences.fr/recherche/rncp/37873/>
- Catalogue des design patterns : <https://refactoring.guru/fr/design-patterns/catalog>
- Documentation Python officielle : [dataclasses](https://docs.python.org/fr/3/library/dataclasses.html),
  [exceptions](https://docs.python.org/fr/3/tutorial/errors.html),
  [json](https://docs.python.org/fr/3/library/json.html),
  [csv](https://docs.python.org/fr/3/library/csv.html),
  [open()](https://docs.python.org/fr/3/library/functions.html#open),
  [abc](https://docs.python.org/fr/3/library/abc.html).

## 11. Mise à jour

Ce syllabus décrit la **version v0.2** du cours public (commit `d74c51c`). Il a été mis à
jour le **3 décembre 2026**. Les documents pédagogiques sont régénérés à chaque version
publiée du cours ; `RNCP.yaml` porte la date de génération correspondante.
