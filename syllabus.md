# Syllabus du module Python orienté objet

## 1. Fiche signalétique

| Champ | Valeur |
| --- | --- |
| Intitulé | Python orienté objet |
| Titre RNCP | RNCP37873, TP - Concepteur développeur d'applications |
| Niveau | Niveau 6 |
| Certificateur | Ministère du Travail et des Solidarités |
| Blocs travaillés | Aucun bloc optionnel n'est déclaré. Le module contribue aux blocs RNCP37873BC01, Développer une application sécurisée, et RNCP37873BC02, Concevoir et développer une application sécurisée organisée en couches. |
| Durée | 2 jours, soit 14 heures |
| Mode de déroulement | Mixte : la formation peut se dérouler en présentiel, en distanciel ou en mode mixte |
| Encadrement | Formateur ou formatrice |

## 2. Public visé

Ce module s'adresse aux apprenants inscrits au titre RNCP37873, TP - Concepteur développeur d'applications, niveau 6, délivré par le Ministère du Travail et des Solidarités. Il constitue le module de programmation orientée objet en Python. Aucun bloc optionnel n'est déclaré ; le module contribue aux blocs RNCP37873BC01 et RNCP37873BC02.

## 3. Prérequis

- Avoir suivi le cours Python impératif, ou disposer de l'équivalent : variables et types, fonctions, listes, dictionnaires, conditions et boucles.
- Aucune connaissance préalable de la programmation orientée objet n'est supposée : le chapitre 01 part de zéro.
- Python 3.10 ou plus récent. Le TP s'appuie sur des écritures apparues à cette version (`match` / `case`, `X | None`).
- Un poste avec Python et un éditeur installés, comme dans le cours impératif.

## 4. Objectifs pédagogiques et contribution aux blocs

### Objectifs pédagogiques

À l'issue du module, les apprenants seront capables de :

1. **Justifier** la programmation orientée objet face à une écriture purement impérative, et nommer les principes qui rendent un code facile à faire vivre.
2. **Écrire** une classe Python : constructeur `__init__`, attributs d'instance, méthodes d'instance, statiques et de classe, affichage et comparaison avec `__str__` et `__eq__`.
3. **Encapsuler** une valeur sensible : trois niveaux de visibilité, lecture par `@property`, écriture contrôlée.
4. **Organiser** des classes en hiérarchie : héritage, `super()`, surcharge d'une méthode héritée, classe abstraite avec le module `abc`.
5. **Écrire** une dataclass annotée, avec une valeur par défaut, un `__post_init__` et une factory en `@classmethod` (chapitre 04, facultatif).
6. **Lever** et **capturer** une exception au bon endroit, jusqu'à l'exception personnalisée que le métier exige.
7. **Reconnaître** et **utiliser** les design patterns Singleton et Strategy.
8. **Lire et écrire** des fichiers, du CSV et du JSON, et persister une classe qu'ils ont écrite.

### Contribution aux blocs RNCP37873BC01 et RNCP37873BC02

Le module travaille les compétences suivantes du référentiel :

- **RNCP37873BC01, Développer une application sécurisée : Développer des composants métier.** Les apprenants écrivent des classes métier complètes, encapsulent les données sensibles, contrôlent les valeurs à la création comme à la modification, composent des objets et implémentent les méthodes magiques attendues.
- **RNCP37873BC02, Concevoir et développer une application sécurisée organisée en couches : Définir l'architecture logicielle d'une application.** Les apprenants appliquent les principes SOLID, KISS, DRY, YAGNI et la loi de Demeter, organisent des classes en hiérarchies, définissent des abstractions et mettent en œuvre les design patterns Singleton et Strategy, ainsi que la factory présentée au chapitre 02.

Les autres blocs et compétences du titre ne sont pas travaillés par ce module.

## 5. Programme minuté

Les deux journées se déroulent de 9h00 à 12h30 et de 13h30 à 17h00, avec une pause déjeuner de 12h30 à 13h30. Les durées des chapitres reprennent le calibrage du cours ; les temps d'atelier accompagné servent à reprendre les exercices et à préparer le TP, dont le rendu se fait hors temps de présence.

### Journée 1, poser les bases de l'objet

| Horaire | Phase | Durée | Contenu |
| --- | --- | --- | --- |
| 9h00 à 9h30 | Chapitre 01, Concepts et principes de programmation | 30 min | POO et impératif, principes SOLID, KISS, DRY, YAGNI, loi de Demeter ; exercice rapide de réflexion |
| 9h30 à 11h05 | Chapitre 02, Programmation orientée objet : les briques de base | 95 min | classe, constructeur, attributs d'instance et de classe, méthodes d'instance, statiques et de classe, `__str__`, `__eq__`, factory en `@classmethod` ; exercice de la classe `Animal`, étapes 1 à 6 |
| 11h05 à 11h15 | Pause | 10 min | |
| 11h15 à 12h20 | Chapitre 03, Programmation orientée objet : concepts avancés | 65 min | héritage, `super()`, visibilité, encapsulation, `@property`, surcharge, abstraction avec `abc` ; exercice `Animal`, étapes 7 à 11 |
| 12h20 à 12h30 | Bilan de la matinée et questions | 10 min | |
| 12h30 à 13h30 | Pause déjeuner | 60 min | |
| 13h30 à 14h15 | Chapitre 04, Les dataclasses (facultatif) | 45 min | champs annotés, `ClassVar`, `__post_init__`, dataclass et encapsulation ; exercice de gestion de contacts |
| 14h15 à 15h20 | Chapitre 05, Les exceptions | 65 min | `try`, `except`, `raise`, `finally`, hiérarchie des exceptions, exception personnalisée ; exercices calculatrice et exception personnalisée |
| 15h20 à 15h35 | Pause | 15 min | |
| 15h35 à 17h00 | Atelier de consolidation et préparation du TP | 85 min | reprise des exercices et des points clés des chapitres 01 à 05, questions et préparation du TP |

### Journée 2, faire vivre et faire durer

| Horaire | Phase | Durée | Contenu |
| --- | --- | --- | --- |
| 9h00 à 10h00 | Chapitre 06, Les design patterns | 60 min | définition d'un pattern, Singleton et Strategy ; la factory a été vue au chapitre 02 |
| 10h00 à 10h05 | Pause | 5 min | |
| 10h05 à 11h05 | Chapitre 07, Les fichiers | 60 min | modes d'ouverture, `with`, `seek()` et `tell()`, encodage, fins de ligne ; manipulations |
| 11h05 à 11h35 | Chapitre 08, Le CSV | 30 min | règles du format, `csv.reader`, `csv.DictReader`, `csv.writer`, `csv.DictWriter`, `delimiter`, `quotechar`, `newline` ; manipulations de lecture et d'écriture |
| 11h35 à 12h30 | Chapitre 09, Le JSON | 55 min | `dumps` / `loads`, `dump` / `load`, types, `to_dict` / `from_dict` ; exercice de bibliothèque persistée et bonus Texte RPG |
| 12h30 à 13h30 | Pause déjeuner | 60 min | |
| 13h30 à 13h55 | QCM évaluatif | 25 min | 15 items sur les neuf chapitres |
| 13h55 à 15h25 | Atelier de consolidation | 90 min | reprise des manipulations et exercices des chapitres 07 à 09, questions sur le chapitre 06 |
| 15h25 à 15h40 | Pause | 15 min | |
| 15h40 à 17h00 | Préparation du TP et révisions | 80 min | préparation du TP, révisions et questions ; le rendu du TP se fait hors temps de présence |

Le chapitre 04 est facultatif : s'il n'est pas suivi en séance, le temps correspondant est consacré à la consolidation et à la préparation du TP. L'exercice 2 du TP s'appuie toutefois sur une dataclass, que les apprenants peuvent découvrir en autonomie s'ils sautent ce chapitre.

Les neuf chapitres totalisent 505 minutes lorsqu'ils sont tous suivis, soit environ 8 h 25. Le TP noté ajoute environ 2 heures, hors temps de présence. Le QCM évaluatif dure 25 minutes.

## 6. Méthodes pédagogiques

- Chaque chapitre développe une notion. Les chapitres 02 à 05 et 07 à 09 proposent un ou plusieurs exercices ou manipulations ; le chapitre 01 comporte un exercice rapide de réflexion, sans correction, et le chapitre 06 ne comporte pas d'exercice. Les objectifs et les points clés du cours sont rassemblés dans la fiche Objectifs et points clés.
- Les exercices sont intégrés aux chapitres, à l'endroit où la notion est enseignée. Dans les chapitres 02, 04, 05 et 09, leur correction se déplie sous l'énoncé ; le chapitre 03 reprend les étapes 7 à 11 de l'exercice du chapitre 02 et renvoie à sa correction ; les chapitres 07 et 08 proposent des manipulations avec une liste de vérification ; les chapitres 02 et 04 proposent en outre des points de contrôle à vérifier avant d'ouvrir la correction. Le chapitre 06 ne comporte pas d'exercice.
- Le chapitre 04 est facultatif ; son exercice est repris à l'étape 5 de l'exercice du chapitre 08, qui se saute avec lui.
- La progression part de la lecture et d'exercices guidés, puis conduit à des exercices autonomes et à un TP réalisé depuis une page blanche, sans squelette ni données fournies.
- Le TP de clôture applique l'ensemble du programme à un seul contexte ; le QCM évaluatif porte sur les neuf chapitres.
- Des temps d'atelier accompagné permettent de reprendre les exercices et de préparer le TP.
- Un diaporama de projection accompagne les chapitres en séance, avec les énoncés d'exercices.
- Le programme répartit les chapitres sur deux journées ; les supports restent ouverts après la formation, pour revenir sur chaque notion à son rythme.
- La formation est animée par un formateur ou une formatrice, qui peut intervenir en présentiel ou à distance.

## 7. Moyens

- Neuf chapitres, une annexe Glossaire et ressources et la fiche Objectifs et points clés, en Markdown dans le dépôt public du cours.
- Support complet en PDF assemblé à chaque version du cours, dans la section des versions publiées du dépôt public ; la fiche Objectifs et points clés reste consultable en ligne.
- Diaporama de projection pour les séances, reprenant les notions et les énoncés d'exercices.
- Exercices et corrections formatives intégrés aux chapitres ; sujet du TP, L'entreprise et ses comptes, distribué avec le cours.
- Python 3.10 ou plus récent et un éditeur ; les exercices et le TP n'utilisent que la bibliothèque standard.
- Outil d'évaluation en ligne / LMS pour le QCM évaluatif.
- Un formateur ou une formatrice anime les séances ; le mode mixte permet de les tenir en présentiel, à distance ou selon une combinaison des deux.

## 8. Modalités d'évaluation

### Exercices formatifs

Les exercices des chapitres ne sont jamais notés. Leur correction se déplie sous l'énoncé dans les chapitres 02, 04, 05 et 09 ; le chapitre 03 renvoie à la correction de l'exercice du chapitre 02, et les chapitres 07 et 08 proposent une liste de vérification. Les points de contrôle des chapitres 02 et 04 ne sont pas notés. Le chapitre 01 comporte un exercice rapide de réflexion, non corrigé, et le chapitre 06 ne comporte pas d'exercice. Le sujet du TP comporte une auto-évaluation à cocher avant le rendu, elle non plus notée.

### TP noté, L'entreprise et ses comptes

Trois exercices exigés et un exercice bonus, rendus sous forme d'un fichier par exercice, exécutables avec Python 3.10 ou plus. Le TP se fait hors temps de présence, en environ 2 heures. La répartition des points entre les exercices est communiquée par le formateur ou la formatrice au moment du rendu ; le bonus peut apporter des points, la note restant plafonnée à 20. La correction du TP n'est pas publiée.

### QCM évaluatif

Le QCM compte 15 items et dure 25 minutes, à raison d'un point par item. Le seuil de réussite est de 0,7, soit 11 bonnes réponses sur 15. La note sur 20 s'obtient en multipliant le nombre de bonnes réponses par 4/3. Aucun item n'est éliminatoire et une réponse fausse ne retire pas de point. Le QCM est administré par l'outil d'évaluation en ligne / LMS.

### Choix de la note

Le formateur ou la formatrice choisit, au moment de saisir les notes, celle du TP ou celle du QCM à remonter au bulletin.

## 9. Accessibilité

Le support de cours est disponible en Markdown dans le dépôt public et en PDF dans la section des versions publiées ; le PDF se lit hors connexion. Les exercices et le TP s'exécutent avec Python 3.10 ou plus récent et la bibliothèque standard, sans dépendance externe. La formation peut se dérouler en présentiel, en distanciel ou en mode mixte ; l'encadrement est assuré par un formateur ou une formatrice. Les supports restent ouverts après la formation.

## 10. Ressources

Les chapitres sont numérotés dans l'ordre de progression ; l'annexe porte un `A-`. Chaque ressource est reliée aux objectifs pédagogiques numérotés de la section 4.

- **Chapitre 01, Concepts et principes de programmation.** Deux manières de découper un programme, raisons de choisir la POO, principes SOLID, KISS, DRY, YAGNI et loi de Demeter, avec un exercice rapide de réflexion sans correction. Il contribue à l'objectif 1 : les apprenants justifient la POO et nomment les principes qui rendent un code facile à faire vivre ; il fournit aussi le vocabulaire utilisé par les chapitres suivants.
- **Chapitre 02, Programmation orientée objet : les briques de base.** Classe, constructeur `__init__`, attributs d'instance et attributs de classe, méthodes d'instance, statiques et de classe, `__str__` et `__eq__` ; factory en `@classmethod`, qui présente Factory Method ; exercice de la classe `Animal` en onze étapes, dont les étapes 1 à 6 sont travaillées ici, avec quatre points de contrôle avant la correction. Il contribue à l'objectif 2 : les apprenants écrivent une classe complète, avec ses méthodes et ses méthodes magiques ; l'exercice se poursuit au chapitre 03 pour l'objectif 4, et la factory illustre la méthode de classe de l'objectif 2 tout en préparant l'objectif 5.
- **Chapitre 03, Programmation orientée objet : concepts avancés.** Héritage, `super()`, visibilité, encapsulation avec `@property`, surcharge et classes abstraites avec `abc` ; reprise de l'exercice `Animal`, étapes 7 à 11. Il contribue aux objectifs 3 et 4 : les apprenants encapsulent une valeur sensible et organisent des classes en hiérarchie, jusqu'à la classe abstraite.
- **Chapitre 04, Les dataclasses.** Champs annotés, `ClassVar`, `__post_init__` et combinaison avec l'encapsulation ; exercice de gestion de contacts, avec trois points à vérifier avant la correction. Chapitre facultatif, il contribue à l'objectif 5 et prolonge l'objectif 3 : les apprenants écrivent une dataclass annotée et mesurent ce qu'une dataclass ne protège pas.
- **Chapitre 05, Les exceptions.** `try`, `except`, `raise`, `finally`, hiérarchie des exceptions et exception personnalisée ; exercices calculatrice et exception personnalisée, et conséquence d'une exception qui n'hérite pas d'`Exception`. Il contribue à l'objectif 6 : les apprenants lèvent et capturent une exception au bon endroit, jusqu'à l'exception personnalisée.
- **Chapitre 06, Les design patterns.** Définition d'un pattern, Singleton et Strategy, avec l'exemple des frais de port pour Strategy ; la factory, ou Factory Method, a été vue au chapitre 02 avec la méthode de classe, et le chapitre ne comporte pas d'exercice. Il contribue à l'objectif 7 et mobilise l'objectif 4 : les apprenants reconnaissent et utilisent deux patterns sur des hiérarchies de classes.
- **Chapitre 07, Les fichiers.** Modes d'ouverture, `with`, `seek()` et `tell()`, encodage et fins de ligne ; manipulations et liste de vérification. Il contribue à l'objectif 8 : les apprenants lisent et écrivent des fichiers, en choisissant le mode et l'encodage.
- **Chapitre 08, Le CSV.** Règles du format, `reader`, `DictReader`, `writer`, `DictWriter`, `delimiter`, `quotechar` et `newline` ; manipulations et liste de vérification. Il contribue à l'objectif 8 : les apprenants lisent et écrivent du CSV avec le module `csv` ; son étape 5 reprend l'exercice du chapitre 04, facultatif.
- **Chapitre 09, Le JSON.** `dumps` / `loads`, `dump` / `load`, correspondances de types et `to_dict` / `from_dict` ; exercice de bibliothèque persistée et bonus Texte RPG. Il contribue à l'objectif 8 et remobilise les objectifs 2, 4 et 6 : les apprenants sérialisent une classe qu'ils ont écrite ; le bonus Texte RPG mobilise en plus l'objectif 3.
- **TP noté, L'entreprise et ses comptes.** Trois exercices exigés (fiche d'entreprise, connexion à la base, clients et comptes) et un bonus (catalogue de films et terminal). Il mobilise les objectifs 2, 3, 5, 6 et 8, en particulier l'encapsulation, les dataclasses, la factory, les exceptions et le JSON.
- **Annexe, Glossaire et ressources.** Acronymes, termes techniques, tableaux des méthodes et documentation de référence. Elle sert tous les objectifs en donnant le vocabulaire et les références du cours.
- **Objectifs et points clés.** Fiche qui rassemble, chapitre par chapitre, les objectifs et les points clés du cours ; elle reste à consulter en ligne et n'entre pas dans le support PDF. Elle sert tous les objectifs en donnant les repères de révision.

### Références

- Fiche France Compétences du titre : https://www.francecompetences.fr/recherche/rncp/37873/
- Dépôt public du cours : https://github.com/DiginamicAcademy/cours-python-orientee-objet
- Documentation Python officielle : https://docs.python.org/fr/3/library/dataclasses.html, https://docs.python.org/fr/3/tutorial/errors.html, https://docs.python.org/fr/3/library/json.html, https://docs.python.org/fr/3/library/csv.html, https://docs.python.org/fr/3/library/functions.html#open, https://docs.python.org/fr/3/library/abc.html
- Catalogue des design patterns : https://refactoring.guru/fr/design-patterns/catalog

## 11. Mise à jour

- Dernière mise à jour du syllabus : 11 décembre 2026.
- Version du cours : v1.0.6.
- Référentiel RNCP consulté le 11 décembre 2026 : https://www.francecompetences.fr/recherche/rncp/37873/.
