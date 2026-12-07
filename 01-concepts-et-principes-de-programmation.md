[Sommaire](Readme.md) · [Chapitre suivant →](02-poo-introduction.md)

# 01 - Concepts et principes de programmation

## Objectifs

Vous savez déjà écrire des programmes à l'impérative : des variables, des fonctions,
des conditions. Ce cours change de point de vue. Avant d'ouvrir l'éditeur, on
regarde **ce qui rend un code facile à faire vivre** — et ce que la programmation
orientée objet apporte pour y parvenir.

À l'issue de ce chapitre, vous serez capable de :

- **Définir** la **POO** (programmation orientée objet) et ce qu'elle modélise.
- **Justifier** le choix de la POO par rapport à une écriture purement impérative.
- **Nommer** les cinq principes SOLID et les résumer en une phrase chacun.
- **Reconnaître** les principes **KISS** (Keep It Simple, Stupid), **DRY** (Don't Repeat Yourself), **YAGNI** (You Aren't Gonna Need It) et la loi de Demeter dans un code existant.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

---

## I. Deux manières de découper un programme

Rappel du cours impératif : un programme impératif est une **suite d'instructions**
qui transforment un état. On raisonne en verbes — *lire*, *calculer*, *afficher* —
et le découpage se fait par **fonctions**.

La POO est un **paradigme de programmation** qui modélise un système en s'inspirant
du monde réel. Elle repose sur la notion d'**objets** : des entités qui possèdent des
**caractéristiques** (des données) et des **comportements** (des méthodes). On raisonne
en noms — *un utilisateur*, *une facture*, *une connexion* — et le découpage se fait
par **objets**.

Les deux paradigmes cohabitent très bien : une fonction Python reste une fonction,
et un programme orienté objet passe par des fonctions pour exister. Ce qui change,
c'est **l'organisation logique** du code : au lieu de demander « dans quel ordre ? »,
on demande « qui est responsable de quoi ? ».

---

## II. Pourquoi utiliser la POO ?

- Facilite la **réutilisation** de code à travers des classes et de l'héritage ;
- Permet une meilleure **lisibilité** grâce à une structure plus naturelle ;
- Offre une **évolutivité** accrue via l'extension contrôlée des fonctionnalités ;
- Assure une meilleure **maintenance**, en réduisant les dépendances excessives.

Elle permet aussi de mettre en œuvre des **bonnes pratiques de conception
logicielle**, essentielles pour créer du code propre, clair, évolutif et maintenable.

Un programme qui « marche » n'est pas un programme réussi. La question qu'un
développeur se pose après chaque modification est : *est-ce que je peux encore
comprendre, étendre et corriger ce code sans tout casser ?*

> 🧪 **Atelier rapide (6 min)**
>
> Pensez à un script que vous avez écrit en cours impératif (une calculatrice, un
> gestionnaire de notes, un jeu de devinettes). Sans ouvrir l'éditeur, répondez en
> trois lignes :
>
> - quelles **entités** ce programme manipule-t-il ?
> - quelles **données** chaque entité porte-t-elle ?
> - qu'est-ce qu'elle **sait faire** ?
>
> Vous venez de faire le premier pas de la conception objet : passer des verbes
> aux noms.

---

## III. Les principes SOLID

Le paradigme objet n'est pas seulement une technique : c'est aussi une **philosophie**,
guidée par des principes de conception bien établis. Les cinq règles fondamentales
favorisant un code modulaire et flexible sont regroupées sous l'acronyme
**SOLID** (une initiale par principe, en anglais).

- **S — Single Responsibility Principle** (principe de responsabilité unique) : une
  classe ne doit avoir **qu'un seul rôle**. Par exemple, une classe qui gère les
  utilisateurs ne devrait pas aussi écrire dans des fichiers.
- **O — Open/Closed Principle** (principe ouvert/fermé) : le code doit pouvoir être
  **étendu** sans avoir à être **modifié**. On ajoute de nouvelles fonctionnalités
  sans casser l'existant.
- **L — Liskov Substitution Principle** (principe de substitution de Liskov) : une
  **classe fille doit pouvoir remplacer sa classe mère** sans altérer le comportement
  du programme. Cela garantit que les héritages restent cohérents.
- **I — Interface Segregation Principle** (principe de ségrégation des interfaces) :
  il vaut mieux **plusieurs petites interfaces** qu'une grosse avec des méthodes
  inutiles. Une classe ne devrait jamais être forcée d'implémenter ce qu'elle
  n'utilise pas.
- **D — Dependency Inversion Principle** (principe d'inversion des dépendances) : on
  **dépend des abstractions**, pas des détails. Cela réduit l'impact des changements
  en isolant les composants.

Ces cinq principes ne s'appliquent pas d'un coup, et ils ne s'appliquent pas au
détriment de la lisibilité. Ils servent de boussole quand un code commence à
résister aux modifications.

---

## IV. Quatre autres principes essentiels

### A. KISS — Keep It Simple, Stupid

La **simplicité est une force**. Un code simple est plus facile à comprendre, à
maintenir et à faire évoluer. Il faut éviter les solutions inutiles ou trop complexes.

### B. DRY — Don't Repeat Yourself

**Ne pas répéter du code** identique. On privilégie la réutilisation par des
fonctions, classes ou modules communs, ce qui limite les erreurs et facilite les
modifications : une correction se fait à un seul endroit.

### C. YAGNI — You Aren't Gonna Need It

**N'ajoutez que ce qui est nécessaire**. Il est inutile d'anticiper des
fonctionnalités hypothétiques : cela ajoute de la complexité inutile et rend le code
plus fragile.

### D. La loi de Demeter

Une classe ne devrait **parler qu'à ses proches collaborateurs**, et non à toute la
chaîne d'objets. Cela diminue le couplage entre les composants et renforce la
robustesse du système.

Ces quatre principes se repèrent à l'œil dans un code : une ligne recopiée trois
fois (DRY), un paramètre jamais lu (YAGNI), une méthode qui traverse quatre objets
pour récupérer une valeur (Demeter), une fonction de 200 lignes (KISS).

---

## V. Ce que vous allez apprendre dans ce cours

Les chapitres qui suivent prennent les fondements de la POO un par un :

- **classes et objets** : la base de tout système orienté objet ;
- **attributs et méthodes** : les données internes et le comportement ;
- **propriétés statiques, méthodes statiques et méthodes de classe** ;
- **méthodes magiques** : `__init__`, `__str__`, `__eq__`, `__del__` ;
- **héritage, encapsulation, surcharge, abstraction** : spécialiser, protéger,
  redéfinir, imposer un contrat ;
- **les dataclasses** : des classes de données sans écriture répétitive ;
- **les exceptions** : anticiper et gérer les erreurs avec élégance ;
- **les design patterns** : des solutions génériques à des problèmes récurrents ;
- **les fichiers, le CSV (Comma Separated Values) et le JSON** : faire survivre les objets hors du programme.

Ces notions seront accompagnées de cas concrets, d'exercices et d'illustrations
pratiques. Elles vous permettront de concevoir des programmes robustes, lisibles et
facilement maintenables, en appliquant les principes de qualité logicielle évoqués
dans ce chapitre.

---

## Points clés

- La POO découpe un programme par **objets** (données + comportements), l'impératif
  par **fonctions** (instructions sur un état).
- Une classe est un **patron**, un objet en est une **instance**.
- **SOLID** : une responsabilité par classe, extensible sans modification,
  substitution cohérente, petites interfaces, dépendance aux abstractions.
- **KISS**, **DRY**, **YAGNI** et la **loi de Demeter** se repèrent dans un code
  existant : ce sont des diagnostics, pas des dogmes.
- Un programme qui marche n'est pas un programme réussi : il doit rester
  **compréhensible et modifiable**.

---

[Sommaire](Readme.md) · [Chapitre suivant →](02-poo-introduction.md)
