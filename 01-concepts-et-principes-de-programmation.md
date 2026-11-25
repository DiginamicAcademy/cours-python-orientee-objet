[Sommaire](Readme.md) · [Chapitre suivant →](02-poo-introduction.md)

# 01 - Concepts et principes de programmation

> Vous savez déjà écrire des programmes à l'impérative : des variables, des fonctions,
> des conditions. Ce cours change de point de vue. Avant d'ouvrir l'éditeur, on
> regarde **ce qui rend un code facile à faire vivre** — et ce que la programmation
> orientée objet apporte pour y parvenir.

**Durée** ≈ 30 min (lecture ≈ 18 min + atelier 6 min + réflexion) · **Prérequis** : cours Python impératif (variables, types, fonctions, structures de contrôle)

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

---

## Objectifs

À l'issue de ce chapitre, vous serez capable de :

- **Définir** la **POO** (programmation orientée objet) et ce qu'elle modélise.
- **Justifier** le choix de la POO par rapport à une écriture purement impérative.
- **Nommer** les cinq principes SOLID et les résumer en une phrase chacun.
- **Reconnaître** les principes **KISS** (Keep It Simple, Stupid), **DRY** (Don't Repeat Yourself), **YAGNI** (You Aren't Gonna Need It) et la loi de Demeter dans un code existant.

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

## 🧠 Vérifiez vos acquis

*Formatif, jamais noté. Répondez sans relire le chapitre. Les réponses se déplient juste après le séparateur : ce qui compte est de repérer où vous vacillez, pas de faire 4 sur 4.*

**1.** Qu'est-ce qui distingue fondamentalement une écriture orientée objet d'une écriture impérative ?

- A. Le découpage du programme par objets portant données et comportements, au lieu d'une suite d'instructions sur un état
- B. L'usage obligatoire de bibliothèques externes et de fichiers de configuration séparés
- C. Le remplacement des variables par des constantes globales partagées entre tous les modules
- D. Une vitesse d'exécution supérieure, parce que le code objet est compilé avant d'être lancé

**2.** Une classe `Utilisateur` contient la logique de création du compte **et** l'écriture de logs dans un fichier. Quel principe SOLID est ici mis à mal ?

- A. Le principe O (Open/Closed), parce que la classe pourrait être étendue sans être modifiée
- B. Le principe D (Dependency Inversion), parce que la classe dépend d'une abstraction
- C. Le principe S (Single Responsibility), parce que la classe cumule deux rôles distincts
- D. Le principe I (Interface Segregation), parce que la classe n'implémente aucune interface

**3.** Un collègue ajoute « pour la suite » un paramètre, deux branches conditionnelles et une classe utilitaire que rien n'utilise aujourd'hui. Quel principe est visé ?

- A. KISS, parce que la simplicité est une force
- B. YAGNI, parce qu'il n'ajoutez que ce qui est nécessaire
- C. DRY, parce qu'il ne faut pas répéter du code identique
- D. La loi de Demeter, parce qu'une classe ne parle qu'à ses proches

**4.** Pourquoi la loi de Demeter recommande-t-elle de ne parler qu'à ses proches collaborateurs ?

- A. Pour réduire le couplage entre composants et rendre le système plus robuste
- B. Pour accélérer l'exécution en évitant les appels de méthode trop profonds
- C. Pour rendre le code plus court et donc plus simple à relire le lendemain
- D. Pour empêcher les classes filles d'écraser les méthodes héritées

**5.** *Question ouverte (3-4 lignes).* Reprenez le script impératif auquel vous avez pensé dans l'atelier du début du chapitre. Nommez deux entités pertinentes à extraire en classes, et dites pour chacune une donnée et un comportement. Justifiez brièvement pourquoi ce découpage vous paraît naturel.

---

<details>
<summary>Vérifier ses réponses</summary>

### Réponses

**1. A.** La différence de fond est l'axe de découpage : par objets (données + comportements) plutôt que par instructions successives sur un état.
**Pourquoi :** le chapitre oppose le raisonnement en verbes (impératif) au raisonnement en noms (objet) ; les deux paradigmes cohabitent, seule l'organisation logique change.

**2. C.** Le principe S (Single Responsibility) est violé : la classe a deux raisons de changer, la gestion du compte et la stratégie de log.
**Pourquoi :** « une classe ne doit avoir qu'un seul rôle » ; séparer les deux permet de faire évoluer l'une sans toucher l'autre.

**3. B.** YAGNI : on n'ajoute pas ce dont on n'a pas encore besoin.
**Pourquoi :** anticiper des fonctionnalités hypothétiques ajoute de la complexité et rend le code plus fragile — même si le code « ne gêne personne » en apparence.

**4. A.** La loi de Demeter limite le couplage : une chaîne d'appels longue casse dès qu'un maillon intermédiaire change.
**Pourquoi :** le chapitre la présente comme un moyen de diminuer le couplage entre les composants et de renforcer la robustesse du système, pas comme une question de performance.

**5.** Attendu : deux entités nommées par des noms (pas des verbes), chacune décrite par une donnée portée et un comportement disponible, avec un critère de découpage explicite — ce qui change ensemble est regroupé, ce qui change séparément est séparé.
**Pourquoi :** c'est la traduction concrète du passage des verbes aux noms ; un découpage se justifie par la responsabilité de chaque entité, pas par le nombre de lignes.

</details>

---

[Sommaire](Readme.md) · [Chapitre suivant →](02-poo-introduction.md)
