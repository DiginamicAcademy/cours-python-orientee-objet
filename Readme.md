<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/Logo-diginamic-color-blk.png">
    <img src="assets/Logo-diginamic-color.svg" alt="Diginamic Formation" width="358">
  </picture>
</p>

# Python orienté objet

> Conçu pour deux journées · 9 chapitres, une annexe, un TP de fin de parcours · évalué en fin de cours.

---

## Pourquoi ce cours

Vous savez écrire à l'impérative : des variables, des fonctions, des conditions, des
boucles. Cela suffit tant qu'un programme tient dans un fichier. Le jour où le code est
repris par quelqu'un d'autre six mois plus tard, ce n'est pas la syntaxe qui manque :
c'est la structure.

Ce cours fait passer du script à la conception. On commence par ce qui rend un code
facile à faire vivre — les principes, pas les mots-clés — puis on se donne de quoi les
appliquer en Python : la classe et ses objets, l'encapsulation des valeurs sensibles,
l'héritage et l'abstraction, les dataclasses pour les classes portées par leurs
données, les exceptions pour qu'un programme rate au lieu de se taire. Le CSV
(Comma Separated Values, valeurs séparées par des virgules) et le JSON ferment la
boucle : le code produit désormais des fichiers que d'autres relisent. Trois design
patterns — Singleton, State, factory — viennent ranger tout cela du côté du code des
autres, celui qu'on doit comprendre sans en lire l'auteur.

Le cours se termine sur un TP qui reprend l'ensemble du programme sur un seul
contexte, en partant d'une page blanche.

---

## À l'issue de ce cours

Vous serez capable de :

- **Justifier** la POO (programmation orientée objet) face à une écriture purement impérative, et nommer les principes qui rendent un code facile à faire vivre.
- **Écrire** une classe Python : constructeur `__init__`, propriétés d'instance, méthodes d'instance, statiques et de classe, affichage et comparaison avec `__str__` et `__eq__`.
- **Encapsuler** une valeur sensible : trois niveaux de visibilité, lecture par `@property`, écriture contrôlée.
- **Organiser** des classes en hiérarchie : héritage, `super()`, surcharge d'une méthode héritée, classe abstraite avec le module `abc`.
- **Écrire** une dataclass annotée, avec une valeur par défaut, un `__post_init__` et une factory en `@classmethod`.
- **Lever** et **capturer** une exception au bon endroit, jusqu'à l'exception personnalisée que votre métier exige.
- **Reconnaître** et **utiliser** trois design patterns : Singleton, State, factory.
- **Lire et écrire** des fichiers, du CSV et du JSON, et persister une classe que vous avez écrite.

---

## Prérequis

- Le cours **Python impératif**, ou l'équivalent : variables et types, fonctions, listes,
  dictionnaires, conditions et boucles.
- Aucune connaissance préalable de la POO n'est supposée :
  le chapitre 01 part de zéro.
- **Python 3.10 ou plus récent.** Le TP s'appuie sur des écritures apparues à cette
  version (`match` / `case`, `X | None`) ; l'énoncé du TP le rappelle.
- Un poste avec Python et un éditeur installés, vus dans le cours impératif.

---

## Sommaire

Le découpage en deux journées est un **parcours conseillé, pas un horaire imposé** : les
supports restent ouverts après la formation et chacun avance à son rythme. Les durées
sont celles annoncées en tête de chaque chapitre — lecture, atelier et réflexion
compris.

### Journée 1 — poser les bases de l'objet (≈ 300 min)

| # | Chapitre | Durée | Ce qu'on y fait |
| --- | --- | --- | --- |
| 01 | [Concepts et principes de programmation](01-concepts-et-principes-de-programmation.md) | 30 min | pourquoi l'objet, et ce qui rend un code facile à faire vivre |
| 02 | [Programmation orientée objet : les briques de base](02-poo-introduction.md) | 95 min | classe, constructeur, propriétés, méthodes, méthodes magiques |
| 03 | [Programmation orientée objet : concepts avancés](03-poo-concepts-avances.md) | 65 min | héritage, `super()`, encapsulation, classes abstraites |
| 04 | [Les dataclasses](04-les-dataclasses.md) | 45 min | classes portées par leurs données, `__post_init__`, factory |
| 05 | [Les exceptions](05-les-exceptions.md) | 65 min | `try`, `except`, `raise`, `finally`, exception personnalisée |

Le chapitre 01 code peu : il pose le vocabulaire que les huit suivants utilisent — les
cinq principes SOLID (Single Responsibility, Open/Closed, Liskov Substitution,
Interface Segregation, Dependency Inversion), KISS (Keep It Simple, Stupid), DRY
(Don't Repeat Yourself), YAGNI (You Aren't Gonna Need It) et la loi de Demeter.

### Journée 2 — faire vivre et faire durer (≈ 205 min)

| # | Chapitre | Durée | Ce qu'on y fait |
| --- | --- | --- | --- |
| 06 | [Les design patterns](06-les-design-pattern.md) | 60 min | Singleton, State, factory : ce qu'un pattern est, et ce qu'il n'est pas |
| 07 | [Les fichiers](07-les-fichiers.md) | 60 min | modes d'ouverture, `with`, curseur, encodage et fins de ligne |
| 08 | [Le CSV](08-le-csv.md) | 30 min | lire et écrire avec `reader`, `DictReader`, `writer`, `DictWriter` |
| 09 | [Le JSON](09-le-json.md) | 55 min | `dumps` / `loads`, `dump` / `load`, sérialiser une classe |

### TP de clôture

| # | Sujet | Durée |
| --- | --- | --- |
| TP | [TP noté — L'entreprise et ses comptes](tp/TP-01-entreprise-poo.md) | ≈ 2 h, rendu hors temps de présence |

Il applique tout le programme à un seul contexte : une fiche d'entreprise, une
connexion à base de données, des clients et leurs comptes. Trois exercices sont
exigés, le quatrième compte comme bonus. Rien n'est fourni : pas de données, pas de
squelette. Vous le commencez quand la seconde journée vous laisse de la marge, ou
après — le rendu se fait hors temps de présence.

Les neuf chapitres totalisent **≈ 8 h 25** (300 min en journée 1, 205 min en journée 2),
ateliers compris ; le TP ajoute **≈ 2 h**.

---

## Organisation

- Les chapitres sont à la racine du dépôt, numérotés dans l'ordre où on les suit ;
  l'annexe porte un `A-`.
- Chaque chapitre se lit seul : objectifs en tête, **Points clés** et « Vérifiez vos
  acquis » en queue, avec un lien vers le [glossaire du cours](A-Glossaire-et-ressources.md).
- Les exercices sont **dans** les chapitres, là où la notion est enseignée, et leur
  correction se déplie sous l'énoncé.
- Le dossier `tp/` garde le TP de fin de cours : son sujet seul, à rendre. Le TP étant
  noté, sa correction n'est pas publiée dans le dépôt.
- Le support complet en PDF est assemblé à chaque version du cours : il est dans la
  section *Releases* du dépôt, et il se lit hors connexion.
