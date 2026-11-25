[← Chapitre 09 — le JSON](../09-le-json.md) · [Sommaire](../Readme.md)

# 01 - TP noté — L'entreprise et ses comptes

> **Nature :** TP noté de fin de parcours · **Durée indicative :** ≈ 2 h (90 min pour les exercices exigés, 30 min pour le bonus) · **Rendu :** hors temps de présence · **Environnement :** Python 3.10 ou plus, bibliothèque standard uniquement

---

## Contexte

Vous êtes en poste dans une petite entreprise qui tient sa comptabilité dans un tableur et ses fichiers clients dans un carnet. On vous confie le premier noyau objet du futur outil :

- la **fiche de l'entreprise** elle-même, avec son numéro de SIRET (système informatique du répertoire des établissements), qui ne doit jamais être enregistré faux ;
- la **connexion à la base de données** qui hébergera les comptes, avec une façon unique et centralisée de produire la configuration de production ;
- les **clients et leurs comptes bancaires** : un client est identifié par son numéro de sécurité sociale, un compte par un identifiant interne fabriqué à partir de sa date de création.

Le dernier exercice, **optionnel**, vous fait construire une petite application de catalogue de films : c'est le seul qui écrit sur le disque, et celui qui mobilise le plus de notions du cours en même temps.

Le TP met en pratique toute la POO (programmation orientée objet) vue dans le cours, et rien d'autre. Rien n'est fourni en dehors de lui : pas de fichier de données, pas de squelette de code. Vous partez d'une page blanche, comme en entreprise.

---

## Objectifs

À l'issue de ce TP, vous serez capable de :

- **Écrire** une classe totalement encapsulée : attributs cachés, lecture par `@property`, écriture contrôlée par un setter qui **lève** une exception plutôt que d'afficher un message.
- **Construire** une dataclass avec une valeur par défaut, une propriété de classe et une **factory** en `@classmethod`.
- **Composer** des objets : un compte **contient** un client, il ne le recopie pas.
- **Fabriquer** une donnée dérivée à la construction : un identifiant fait de lettres aléatoires et d'une date reformatée.
- **Partager** un état au niveau de la classe : tenir le registre des objets créés et en faire la somme à la demande.
- **Redéfinir** une méthode magique (`__str__`, `__eq__`) et dire ce que devient la comparaison avec un objet d'un autre type.
- **Persister** (exercice optionnel) des objets dans un fichier JSON et piloter les quatre opérations de base depuis un menu de terminal.

---

## Consignes communes

Elles s'appliquent aux quatre exercices et font partie de ce qui est noté.

- **Encapsulation.** Ce TP se fait entièrement en encapsulation stricte : les données qu'une classe protège sont des attributs `__privés`, elles ne se lisent que par un `@property`, et elles ne sont modifiables que là où un setter le permet. Une valeur refusée se traite par `raise` (chapitre 05), jamais par un `print` qui laisse l'objet à moitié construit.
- **Une dataclass est un cas particulier, assumé.** Ses champs sont son API de construction : ce TP n'attend pas que les champs d'une dataclass soient privés. En revanche, une donnée sensible ne doit jamais sortir de l'objet — vous y êtes explicitement conduit à l'exercice 2.
- **Un fichier par exercice**, nommé `exercice1.py`, `exercice2.py`, `exercice3.py` (et `exercice4.py` pour le bonus), exécutable tel quel : `python exercice3.py`.
- **Une démonstration dans chaque fichier.** Écrivez les appels demandés sous un bloc `if __name__ == "__main__":`, dans l'ordre, pour que la lecture de votre fichier suffise à valoir la démonstration.
- **Conservez les noms imposés** (classes, attributs, méthodes) : ils sont indiqués en `code` dans les consignes. Un rendu qui les change n'est pas faux en soi, mais le nom imposé est celui qui est vérifié.
- Fichiers enregistrés en **UTF-8**, accents compris. Aucun module extérieur à la bibliothèque standard.

---

## Déroulé

Les trois premiers exercices sont **exigés**, le quatrième est un **bonus**. La répartition des points entre les exercices est communiquée par le formateur au moment du rendu.

| Exercice | Ce qu'il mobilise | Durée indicative | Statut |
| --- | --- | --- | --- |
| I — La fiche de l'entreprise | chapitres 02, 03, 05 | 20 min | exigé |
| II — La connexion à la base | chapitres 04, 06 | 25 min | exigé |
| III — Clients et comptes bancaires | chapitres 02, 03, 04, 05 | 45 min | exigé |
| IV — Catalogue de films et terminal | chapitres 07, 09 | 30 min | bonus |

Les durées sont indicatives : le TP se déroule hors temps de présence, vous organisez ces deux heures comme vous voulez.

---

## Boîte à outils

Les exercices ne demandent que des notions du cours. Quatre rappels de bibliothèque, qui ne relèvent pas de la POO, sont donnés ici pour que rien ne vous arrête sur un détail d'API.

- `datetime.date.fromisoformat("2022-06-27")` construit un objet `date` à partir d'une chaîne écrite au format ISO 8601, la norme internationale d'écriture des dates (`YYYY-MM-DD`, soit année-mois-jour) ; `.strftime("%d%m%Y")` écrit cette même date en `27062022`.
- `random.choices(string.ascii_uppercase, k=4)` tire quatre lettres majuscules au hasard ; `"".join(...)` en fait une chaîne.
- `os.path.dirname(os.path.abspath(__file__))` ancre un chemin sur le dossier du **script**, et non sur l'endroit d'où vous lancez Python (chapitre 07).
- `json.dump(objet, fichier, indent=2, ensure_ascii=False)` écrit un JSON indenté et conserve les accents tels quels ; `dataclasses.asdict(objet)` transforme une dataclass en dictionnaire dont les clés reprennent les noms des champs (chapitre 09).

---

## I. Exercice 1 — La fiche de l'entreprise

Créez une classe `Entreprise` possédant un nom, une adresse et un numéro de SIRET composé de 14 chiffres.

- Le SIRET est conservé en **chaîne de caractères**, pas en nombre : un numéro peut commencer par `0`, et un `int` perdrait ce chiffre de tête.
- Un SIRET qui ne compte pas exactement 14 chiffres doit être **refusé**, à la création comme à toute modification ultérieure.
- Nom, adresse et SIRET ne se lisent que par des propriétés ; seul le SIRET a le droit d'être modifié.
- Afficher un objet doit produire exactement la phrase suivante, au deux-points près et sans ponctuation supplémentaire :

```text
L'entreprise {nom}, ayant son siège social au {adresse}, possède le numéro de SIRET {siret}
```

**Démonstration attendue.** Dans le bloc `if __name__ == "__main__":` de votre fichier :

1. créez une entreprise avec les valeurs de votre choix — par exemple `Diginamic`, `40 rue Louis Lépine - 34470 Pérols`, `81824197800050` ;
2. affichez l'objet ;
3. affichez le nom de l'entreprise ;
4. changez le SIRET, par exemple en `12345678901234`, puis affichez **à nouveau l'objet entier** (et non le seul SIRET).

Avec les valeurs ci-dessus, la sortie est :

```text
L'entreprise Diginamic, ayant son siège social au 40 rue Louis Lépine - 34470 Pérols, possède le numéro de SIRET 81824197800050
Diginamic
L'entreprise Diginamic, ayant son siège social au 40 rue Louis Lépine - 34470 Pérols, possède le numéro de SIRET 12345678901234
```

**Ce qui est regardé :** la phrase d'affichage exacte, le contrôle du SIRET à la création **et** en modification, l'impossibilité d'écrire directement un attribut, et le fait qu'un SIRET invalide ne laisse jamais naître un objet bancal.

**Pour aller plus loin (non noté).** Testez en console `entreprise.nom = "Autre nom"` : le message d'erreur de Python dit très précisément ce qu'est l'encapsulation. Essayez aussi de créer une entreprise avec un SIRET de 13 chiffres et regardez ce qui se passe — puis ce qui se passerait si le setter affichait simplement un message au lieu de lever une exception.

---

## II. Exercice 2 — La connexion à la base de données

À l'aide d'une `dataclass`, créez une classe `DatabaseConnection` qui décrit une connexion à une base de données.

- Quatre champs, tous de type `str`, **déclarés dans cet ordre** : `type_de_bdd` (par exemple `mysql`, `mariadb`, `postgresql`), `utilisateur`, `mot_de_passe`, `hote`.
- Le champ `hote` a une valeur par défaut : `localhost`, si rien n'est précisé.
- **Le mot de passe ne doit jamais apparaître dans la représentation de l'objet.** Un `print` de connexion, une trace dans un journal, un message d'erreur : dans tous ces cas, ce que Python affiche, c'est le `repr` de l'objet. Un mot de passe qui y figure est un mot de passe diffusé.
- La classe possède une propriété de classe `nb_instance`, qui s'incrémente à chaque création d'objet. Elle ne doit **pas** devenir un champ : le constructeur ne doit pas demander de compteur. Le chapitre 04, section III.A, donne l'annotation qui règle l'affaire.
- La classe possède une méthode **statique** `rapport()` qui renvoie la phrase :

```text
La classe DatabaseConnection possède actuellement {x} instance(s).
```

- La classe possède une méthode **de classe** `factory_production()` qui renvoie une instance toute prête pour l'environnement de production : type `mariadb`, hôte `76.287.872.12`, utilisateur `root`, mot de passe `1234`. Une seule façon d'obtenir cette configuration, écrite à un seul endroit : c'est le pattern **factory** du chapitre 06. Vous pouvez en écrire d'autres (recette, développement), seule celle-là est demandée.

**Démonstration attendue**, dans cet ordre :

1. créez une connexion `DatabaseConnection("postgresql", "test", "mot_de_passe")` **sans préciser l'hôte**, et affichez-la ;
2. créez une connexion en appelant votre factory, et affichez-la ;
3. affichez le rapport.

Avec ces appels, la sortie est :

```text
DatabaseConnection(type_de_bdd='postgresql', utilisateur='test', hote='localhost')
DatabaseConnection(type_de_bdd='mariadb', utilisateur='root', hote='76.287.872.12')
La classe DatabaseConnection possède actuellement 2 instance(s).
```

**Ce qui est regardé :** la valeur par défaut de l'hôte, le compteur qui n'est pas un champ et qui compte bien une seule fois par instance, la factory en `@classmethod`, la méthode statique, et l'absence du mot de passe dans les deux premières lignes.

**Pour aller plus loin (non noté).** Écrivez la même classe en classe classique, avec tous les attributs en `__privé` et un `__str__` qui ne montre jamais le mot de passe. Comparez les deux écritures : l'une expose des données, l'autre les verrouille. La question « que reste-t-il de l'intérêt d'une dataclass quand on verrouille tout ? » est une excellente question de soutenance.

---

## III. Exercice 3 — Clients et comptes bancaires

Pas besoin de dataclass ici : ce sont des classes ordinaires, et c'est l'exercice le plus dense du TP.

### A. La classe `Client`

- Un nom, un prénom et un numéro de sécurité sociale — le NIR (numéro d'inscription au répertoire national d'identification des personnes physiques) — composé de **15 chiffres**.
- Un contrôle est effectué sur le NIR **à la création** de l'objet, et à chaque modification : 15 chiffres, ou l'objet n'est pas créé. Le contrôle attendu s'arrête là.
- Nom et prénom en lecture seule ; le NIR en lecture et écriture contrôlée.
- Un affichage `__str__` de la forme : `prénom nom (NIR nir)`.

### B. La classe `CompteBancaire`

- Le constructeur accepte exactement trois paramètres : une date de création en `str` au format `YYYY-MM-DD`, un client de type `Client`, un solde de type `float`.
- La classe a quatre propriétés, toutes en lecture au minimum :
  - `date_creation`, conservée sous forme d'objet `date` (et non de chaîne) ;
  - `client`, de type `Client` : le compte **contient** le client, il n'en fait pas une copie ;
  - `id_interne`, identifiant fabriqué à la construction : quatre lettres majuscules tirées au hasard, suivies de la date de création du compte au format `DDMMYYYY` — jour, puis mois, puis année, deux chiffres chacun (exemple : `IYSQ26052020`) ;
  - `solde`, en écriture contrôlée : on peut modifier un solde, mais uniquement par la propriété, et uniquement avec un nombre.
- La classe tient, au niveau de la **classe**, le registre de tous les comptes créés. Un compte ne connaît pas les autres ; la classe, oui.
- La classe expose une méthode de classe `solde_total()` qui renvoie la somme des soldes de **tous** les comptes créés à ce moment-là. Un solde modifié doit être immédiatement reflété par `solde_total()`.
- Deux comptes sont considérés comme **égaux** lorsque leurs soldes sont égaux (`__eq__`). Comparer un compte à autre chose qu'un compte ne doit pas faire planter le programme.

### C. Démonstration attendue

Utilisez un client fictif, par exemple le nom `Dupont`, le prénom `Marie` et le NIR `123456789012345` — une suite de test, pas un vrai numéro. Puis :

1. créez un premier compte, ouvert le `2022-06-27`, pour ce client, avec un solde de `1200.50` ;
2. créez un second compte, ouvert le `2021-12-03`, pour le même client, avec le même solde de `1200.50` ;
3. affichez l'identifiant interne de chaque compte, puis le résultat de leur comparaison ;
4. affichez le solde total de tous les comptes créés ;
5. passez le solde du second compte à `900.25` par la propriété, puis affichez à nouveau le résultat de la comparaison et le solde total ;
6. affichez le client du premier compte.

Avec ces valeurs, voici une exécution possible. Les quatre lettres sont tirées au hasard et changeront d'une exécution à l'autre ; les suffixes de date, eux, sont attendus tels quels :

```text
QMZX27062022
TBKF03122021
True
2401.0
False
2100.75
Marie Dupont (NIR 123456789012345)
```

**Ce qui est regardé :** le contrôle du NIR à la création, les deux formats de la même date (lu en ISO, écrit en `DDMMYYYY`), la composition du compte et du client, le solde qui ne s'ouvre que par la propriété, la somme qui suit les modifications, l'égalité fondée sur le solde, et une comparaison qui ne lève pas d'erreur sur un objet d'un autre type.

**Pour aller plus loin (non noté).**

- Que devient `compte_1 == "pareil"` dans votre code ? Écrivez la ligne et observez.
- Un tirage aléatoire peut produire quatre lettres identiques (`AAAA`) : c'est accepté ici. Quelle fonction auriez-vous utilisée pour exiger quatre lettres **distinctes** ?
- Définir `__eq__` a une conséquence sur l'utilisation des comptes dans un `set` ou comme clé de `dict`. Observez, et expliquez.
- Le contrôle du NIR s'arrête à « 15 chiffres ». Pour les curieux : la clé de contrôle des 13 premiers chiffres vaut `97 - (nir mod 97)`. Implémentez-la et vérifiez que l'exemple de ce TP n'est pas un NIR valide.

---

## IV. Exercice 4 (bonus) — Catalogue de films et menu de terminal

Exercice **optionnel** : il ne compte que comme bonus, mais c'est le seul qui touche au disque et le plus complet du cours. Il mobilise les chapitres 07 et 09 en même temps que l'encapsulation.

### A. La classe `Movie`

Une classe `Movie` (une `dataclass` vous facilitera la vie) avec trois champs : un titre (`str`), une date de sortie (`str`) et un résumé (`str`). Les noms des champs sont imposés, ce sont les clés du fichier JSON : `titre`, `date_de_sortie`, `description`.

- À la **première** instanciation, un fichier `movies.json` est créé dans un dossier `data/` de votre projet s'il n'existe pas (le dossier est créé au besoin), et rempli de la manière suivante :

```json
{
  "movies": [
    {
      "titre": "Le Seigneur Des Anneaux",
      "date_de_sortie": "15/12/2001",
      "description": "Une compagnie part détruire un anneau"
    }
  ]
}
```

- Ce fichier est produit par le programme. L'exemple ci-dessus est ce que l'on obtient après la création d'un film titré « le seigneur des anneaux », sorti le `15/12/2001`, résumé par « Une compagnie part détruire un anneau ».
- À chaque nouvelle instanciation, un nouvel élément est ajouté dans la liste `movies` du fichier de sauvegarde.
- Le fichier se trouve **à côté du projet**, pas là d'où vous lancez Python : le chemin ne doit pas dépendre du répertoire courant.
- Il reste lisible par un humain : indenté, et les accents écrits tels quels.
- La classe prévoit : la **suppression** d'un film de la liste, le **changement** du titre, de la date de sortie ou de la description d'un film existant, et la **consultation** de toutes les informations d'un film à partir de son titre.
- Les recherches par titre fonctionnent **avec ou sans majuscules**.
- Les titres de films sont stockés avec **une majuscule à chaque mot** — à la création comme à la modification d'un titre.

### B. L'application de terminal

Construisez une application de terminal dans laquelle l'utilisateur choisit parmi quatre commandes, plus une pour sortir : `create`, `read`, `update`, `delete`, `stop`.

- `create` — l'utilisateur renseigne un titre, une date de sortie au format `JJ/MM/AAAA`, et une description ; le script inscrit le film en sauvegarde puis **renvoie la liste complète des films**.
- `read` — l'utilisateur choisit entre lire les informations d'un film en particulier, en le recherchant par son titre, et afficher **tous** les films par ordre croissant de date de sortie.
- `update` — l'utilisateur choisit un film par son titre, puis la propriété qu'il veut modifier ; à la fin de la démarche, le script affiche **le film après modification**.
- `delete` — suppression d'un film par son titre, puis affichage de **la liste de tous les films**.
- `stop` — retour à l'invite de commande. Le menu promet une façon de sortir : elle doit exister.

Une erreur de saisie (titre vide, date mal formatée, titre inconnu, commande inconnue) se signale à l'utilisateur et **ramène au menu** : le programme ne meurt pas parce qu'une date a été mal orthographiée. Exemple d'une session, à titre d'illustration du comportement attendu :

```text
Commande (create, read, update, delete, stop) : create
Titre du film : le seigneur des anneaux
Date de sortie (JJ/MM/AAAA) : 15/12/2001
Résumé : Une compagnie part détruire un anneau
Film créé avec succès !
Le Seigneur Des Anneaux (15/12/2001) : Une compagnie part détruire un anneau
Commande (create, read, update, delete, stop) : stop
```

Les messages exacts sont libres : ce qui est vérifié, ce sont les retours demandés (la liste complète après une création et après une suppression, le film modifié après une modification), la recherche insensible à la casse, et le fait que le menu tourne jusqu'à `stop`.

**Le piège à éviter, et à raconter si vous le rencontrez.** Une recherche qui parcourt la liste des films ne doit pas conclure « introuvable » au premier élément comparé. Avec un fichier d'un seul film, le bug est invisible ; ajoutez un deuxième film, et vérifiez que vous le trouvez.

---

## Livrables

Un rendu, hors temps de présence, déposé à l'endroit indiqué par le formateur :

- `exercice1.py`, `exercice2.py`, `exercice3.py` — les trois exercices exigés ;
- `exercice4.py` — le bonus, si vous le faites ;
- chaque fichier s'exécute tel quel (`python exercice3.py`) et porte sa démonstration dans un bloc `if __name__ == "__main__":` ;
- l'exercice 4 crée lui-même son fichier `data/movies.json` : ne le joignez pas au rendu, et ne l'écrivez pas à la main.

Un fichier qui ne démarre pas ne peut pas être corrigé : lancez chaque script avant de le rendre, avec un interpréteur Python 3.10 ou plus.

---

## Critères de rendu

| Ce qui est regardé | Comment cela se vérifie |
| --- | --- |
| Encapsulation | Un `print` ne montre que ce que la classe accepte de montrer ; écrire directement un attribut protégé lève une `AttributeError` |
| Contrôle des données sensibles | SIRET et NIR invalides sont refusés par une exception, à la création comme à la modification |
| Noms imposés | Classes, attributs et méthodes demandés sont présents sous les noms donnés |
| Mécanique de classe | Propriété de classe, méthode statique, méthode de classe et factory sont chacune à leur place |
| Date | Une seule date en mémoire, deux écritures : lue en ISO, reformattée en `DDMMYYYY` |
| Somme partagée | `solde_total()` suit les modifications de solde |
| Méthodes magiques | `__str__` conforme à la consigne, `__eq__` fondé sur le solde et robuste |
| Sorties de démonstration | Conformes à celles attendues, hormis la part aléatoire annoncée |
| Bonus | JSON conforme à l'exemple, fichier à côté du projet, menu complet qui ne meurt pas sur une erreur de saisie |

Le TP est noté : sa correction n'est pas publiée dans ce dossier, contrairement aux exercices des chapitres.

---

## ✅ Auto-évaluation

Avant de rendre, cochez honnêtement.

- [ ] Mes trois fichiers exigés s'exécutent sans erreur, et affichent leur démonstration dans l'ordre demandé.
- [ ] Nulle part une donnée sensible ne sort de sa classe : ni le mot de passe de connexion dans l'affichage d'un objet, ni un attribut `__privé` atteint en écriture.
- [ ] Un SIRET et un NIR invalides provoquent une exception, jamais un simple message suivi d'un objet incomplet.
- [ ] Le SIRET et le NIR sont contrôlés aussi bien à la création qu'à la modification.
- [ ] Ma dataclass `DatabaseConnection` a ses quatre champs dans l'ordre demandé, son hôte par défaut, et un compteur qui n'est pas un champ de son constructeur.
- [ ] J'ai une méthode statique pour le rapport et une méthode de classe pour la factory, et je peux expliquer pourquoi pas l'inverse.
- [ ] Un `CompteBancaire` contient un objet `Client`, et son identifiant interne se termine par la date du compte en `DDMMYYYY`.
- [ ] Après avoir modifié un solde, `solde_total()` a changé ; la comparaison de deux comptes se décide sur le solde.
- [ ] Si j'ai fait le bonus : mon JSON porte les clés `titre`, `date_de_sortie` et `description`, il est lisible et accentué, il est à côté du projet, et ma recherche trouve un film ajouté en deuxième position.
- [ ] Je peux expliquer, pour chaque `@property`, `@staticmethod`, `@classmethod` et `ClassVar` que j'ai écrits, ce qu'il apporte ici.

---

## Travaux préparatoires

Ces exercices du cours préparent le TP, ils ne s'y substituent pas.

| Travail préparatoire | Ce qu'il prépare |
| --- | --- |
| [Chapitre 02](../02-poo-introduction.md) — Exercice 1, La classe Animal, pas à pas | Écrire une classe, son constructeur, ses méthodes, son `__str__` |
| [Chapitre 03](../03-poo-concepts-avances.md) — Atelier, reprenez l'exercice 1 | Visibilité, `@property`, setters qui valident |
| [Chapitre 04](../04-les-dataclasses.md) — Exercice 1, Gestion de contacts en dataclasses | Exercice 2 du TP, et la limite de la dataclass verrouillée |
| [Chapitre 05](../05-les-exceptions.md) — Exercices 1 et 2 | Refuser une valeur invalide par une exception |
| [Chapitre 06](../06-les-design-pattern.md) — Exercice 1, VehiculeFactory | La `factory_production()` de l'exercice 2 |
| [Chapitre 09](../09-le-json.md) — Exercice 1, Une bibliothèque persistée en JSON | Tout l'exercice bonus |

---

[Sommaire](../Readme.md) · [Glossaire et ressources →](../A-Glossaire-et-ressources.md)
