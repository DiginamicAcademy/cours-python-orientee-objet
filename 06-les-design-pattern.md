---

[← Chapitre précédent](05-les-exceptions.md) · [Sommaire](Readme.md) · [Chapitre suivant →](07-les-fichiers.md)

# 06 - Les design patterns

## 0. Introduction

Un design pattern n'est pas une bibliothèque à installer : c'est une réponse déjà
nommée à un problème que d'autres ont rencontré avant vous. Ce chapitre en ouvre
trois — Singleton, Strategy, Factory Method — et l'exercice vous fait construire le
dernier, pas à pas ou entièrement seul.
dernier, pas à pas ou entièrement seul.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

Au programme :

- [I. C'est quoi un design pattern ?](#06-i-cest-quoi-un-design-pattern)
- [II. Singleton](#06-ii-singleton)
- [III. Strategy](#06-iii-strategy)
- [IV. Factory Method](#06-iv-factory-method)
- [V. Exercice](#06-v-exercice)

<a id="06-i-cest-quoi-un-design-pattern"></a>

## I. C'est quoi un design pattern ?

En ingénierie du logiciel, un **design pattern** (patrons de conception) est une
réponse générique à un problème récurrent dans un contexte donné, une **solution
réutilisable** à un problème qui se produit souvent dans la conception logicielle.

Le concept de design pattern est apparu pour la première fois dans les années 1960,
dans le domaine de l'architecture. Un architecte a constaté qu'il y avait des modèles
récurrents dans la conception de bâtiments, de villes et de communautés, et il a tenté
de les formaliser en **15 patterns** appelés « the grammar of architecture » (la
grammaire des architectures).

Dans les années 1980-1990, ce concept a été emprunté à l'architecture et adapté au
génie logiciel. Il a gagné en notoriété après la publication d'un livre de **23
design patterns**, souvent appelé le **GoF** (du nom de ses quatre auteurs, *Gang of
Four*), qui a formalisé et documenté des solutions éprouvées à des problèmes de
conception récurrents en programmation orientée objet.

En résumé, un design pattern est une **solution éprouvée et documentée** à un problème
récurrent dans la conception logicielle, offrant un langage commun aux développeurs
pour résoudre des problèmes de manière efficace et cohérente.

Un pattern n'est pas un morceau de code à copier : il décrit une **structure** et un
**rôle**. Deux implémentations du même pattern peuvent se ressembler peu, pourvu
qu'elles rendent le même service. Le catalogue en ligne
[refactoring.guru](https://refactoring.guru/fr/design-patterns) est une référence
pratique pour les explorer ; il n'exige pas de compte et se lit pattern par pattern.

<a id="06-ii-singleton"></a>

## II. Singleton

Le **Singleton** est un design pattern créateur qui consiste à rendre une classe
responsable de la création d'une seule de ses instances, tout en maintenant cette
unique instance dans une variable globale (statique).

Le Singleton garantit qu'une classe ne possède qu'une seule instance et offre un point
d'accès global à cette instance. Il est souvent utilisé pour gérer des ressources
partagées, telles que des connexions à une base de données ou des fichiers de
configuration.

```python
class SingletonClass:
    _instance = None

    def __new__(cls) -> "SingletonClass":
        if cls._instance is None:
            cls._instance = super(SingletonClass, cls).__new__(cls)
        return cls._instance
```

L'astuce tient tout entière dans `__new__` : c'est la méthode qui **fabrique** l'objet
avant que `__init__` ne le remplisse. En la contrôlant, on décide de créer un objet
neuf ou de retourner celui qui existe déjà.

Conséquence directe : deux « créations » successives renvoient **le même objet**. Un
`a is b` y vaut `True`, et une modification faite par l'un est visible par l'autre —
c'est le service attendu d'une ressource partagée, et c'est aussi ce qui rend le
pattern délicat dès qu'un test veut repartir de zéro.

<a id="06-iii-strategy"></a>

## III. Strategy

Le pattern **Strategy** (stratégie) est un patron de conception comportemental : il
permet de **choisir un algorithme à l'exécution**, sans que le client ait à savoir
lequel il emploie. Les algorithmes sont interchangeables parce qu'ils répondent au
même contrat, et le contexte délègue à celui qu'on lui a donné.

Le principe : un **contrat commun** (classe abstraite, chapitre 03) déclare ce que la
famille sait faire ; chaque **stratégie concrète** l'implémente à sa manière ; le
**contexte** en détient une et lui délègue le travail. Le client choisit la stratégie,
le contexte ne connaît que le contrat.

L'exemple : les frais de port d'un panier. Sans le pattern, la classe `Panier` empile
les cas, et chaque transporteur ajouté la modifie encore :

```python
def frais_de_port(self, poids: float) -> float:
    if self.transporteur == "colissimo":
        return 4.90 + poids * 0.5
    elif self.transporteur == "mondial-relay":
        return 3.50 if poids < 5 else 6.00
    elif self.transporteur == "retrait":
        return 0.00
```

C'est exactement ce que le chapitre 01 demande d'éviter : la classe ouverte à chaque
nouveau cas métier.

Le contrat commun s'écrit avec une classe abstraite :

```python
from abc import ABC, abstractmethod

class Livraison(ABC):
    """Contrat commun à toutes les livraisons."""

    @abstractmethod
    def cout(self, poids: float) -> float:
        pass
```

Chaque stratégie concrète implémente le calcul à sa manière :

```python
class Colissimo(Livraison):
    def cout(self, poids: float) -> float:
        return 4.90 + poids * 0.5


class RetraitMagasin(Livraison):
    def cout(self, poids: float) -> float:
        return 0.00
```

Le contexte, enfin, ne fait plus aucun calcul : il délègue.

```python
class Panier:
    def __init__(self, livraison: Livraison) -> None:
        self.livraison = livraison

    def total(self, poids: float) -> float:
        return self.livraison.cout(poids)  # délégation : la stratégie décide


panier = Panier(Colissimo())
print(panier.total(2))        # 5.90

panier.livraison = RetraitMagasin()  # on change d'algorithme, pas de classe
print(panier.total(2))        # 0.00
```

Ajouter un transporteur, c'est ajouter une classe : `Panier` ne bouge pas, et aucune
branche conditionnelle ne s'allonge. C'est tout l'intérêt du pattern.

Une précaution, qui vaut pour tous les patterns : si le choix tient en deux cas
stables, un `if` reste plus simple (KISS, chapitre 01). Le pattern se justifie quand
la famille s'étend, ou quand le choix doit être fait à l'exécution.

---

[← Chapitre précédent](05-les-exceptions.md) · [Sommaire](Readme.md) · [Chapitre suivant →](07-les-fichiers.md)
