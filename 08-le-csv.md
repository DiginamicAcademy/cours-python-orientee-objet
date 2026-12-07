[← Chapitre précédent](07-les-fichiers.md) · [Sommaire](Readme.md) · [Chapitre suivant →](09-le-json.md)

# 08 - Le CSV

## Objectifs

Le CSV est le format de données le plus simple qui existe : des lignes, des
virgules, rien d'autre. C'est justement pour ça qu'il faut un module — parce que
les virgules qui ne sont pas des séparateurs, les guillemets et les fins de ligne
ont des règles, et qu'on ne les devine pas.

À l'issue de ce chapitre, vous serez capable de :

- **Énoncer** les règles qui font qu'un fichier est (ou n'est pas) un CSV valide.
- **Lire** un CSV avec `csv.reader` et avec `csv.DictReader`, et choisir l'un ou l'autre.
- **Écrire** un CSV avec `csv.writer` et `csv.DictWriter`, en-tête compris.
- **Poser** `delimiter`, `quotechar` et `newline` au bon moment.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

---

## I. C'est quoi le CSV ?

Le **CSV** (Comma Separated Values, valeurs séparées par des virgules) est un format de
fichier brut, sans balises, utilisé pour représenter des données tabulaires (un
tableau). L'extension est `.csv`. La spécification complète est accessible à l'adresse
[CSV file format](https://www.csv-sigma.sigmastyle.com.au/fr/).

Un fichier CSV est constitué d'enregistrements, chacun ayant un ou plusieurs champs
séparés par un **délimiteur** (en général une virgule), un enregistrement se terminant
par un séparateur de ligne. Les enregistrements ont en général tous le même nombre de
champs ; la première ligne d'un fichier CSV est souvent utilisée pour donner le nom des
champs, et est généralement appelée l'**en-tête** ou l'**entête**.

---

## II. Les règles d'or

- Chaque enregistrement est situé sur une ligne séparée des autres par une fin de
  ligne ;
- Une ligne ne contient que des données : **pas de texte avant, pas de texte après** ;
- Une ligne commence par une lettre ou un chiffre, jamais par un caractère spécial ;
- Une ligne de commentaires, commençant par un `#`, est autorisée ;
- Le délimiteur est la **virgule** ; si votre texte contient des virgules,
  **changez de délimiteur**.

Ces règles expliquent pourquoi on ne découpe pas un CSV à la main avec `split(",")` :
une adresse contenant une virgule, ou un texte contenant un guillemet, produit un
fichier qui se lit mal chez le voisin.

---

## III. Le module `csv`

Le module `csv` fait partie de la bibliothèque standard de Python. Il fournit des objets
permettant de lire et d'écrire des fichiers CSV (**C**omma **S**eparated **V**alues) —
des fichiers texte simple utilisés pour stocker des données tabulaires, comme des
tableaux de valeurs.

Le module `csv` fournit une classe principale, `csv.reader`, pour lire les fichiers CSV,
et une classe `csv.writer` pour écrire des fichiers CSV. Il fournit également des
classes pour lire et écrire des fichiers CSV sous forme de dictionnaires : `csv.DictReader`
et `csv.DictWriter`.

Il permet aussi de **détecter automatiquement** le délimiteur et le dialecte d'un
fichier CSV. Un **dialecte** est une série de paramètres pour un fichier CSV. Une classe
nommée `csv.Sniffer` permet de deviner le dialecte.

Les paramètres essentiels :

- **`delimiter`** : délimiteur d'une cellule à l'autre ;
- **`quotechar`** : délimiteur d'un champ contenant un délimiteur.

---

## IV. Le fichier d'exemple

Tout au long du chapitre, ce fichier sert d'exemple :

```text
Name,Department
John Doe,Sales
Jane Smith,Marketing
Mark Johnson,Engineering
```

---

## V. Lire un CSV

### A. `csv.reader` — des listes de cellules

```python
import csv

with open('data.csv', newline='') as fichier:
    lecteur = csv.reader(fichier)  # créez un objet reader pour lire le csv
    next(fichier)                  # passe l'en-tête, si nécessaire
    for ligne in lecteur:
        print(ligne)
```

Sortie :

```text
['John Doe', 'Sales']
['Jane Smith', 'Marketing']
['Mark Johnson', 'Engineering']
```

Chaque enregistrement est une **liste de chaînes** ; on y accède par index
(`ligne[0]`, `ligne[1]`). Si une ligne a besoin d'être découpée à la main, c'est que
vous avez ouvert le fichier avec `open()` seul au lieu de `csv.reader`.

### B. `csv.DictReader` — des dictionnaires

```python
import csv

with open('data.csv', mode='r', newline='') as fichier:
    lecteur = csv.DictReader(fichier)
    for ligne in lecteur:
        print(ligne)
```

Sortie :

```text
{'Name': 'John Doe', 'Department': 'Sales'}
{'Name': 'Jane Smith', 'Department': 'Marketing'}
{'Name': 'Mark Johnson', 'Department': 'Engineering'}
```

`DictReader` garde la première ligne en mémoire comme **en-tête** et l'utilise pour
transformer chaque enregistrement en dictionnaire. À privilégier dès qu'il y a plus de
trois colonnes : `ligne["Department"]` se relit mieux que `ligne[1]`.

### C. Passer l'en-tête avec `csv.reader`

`csv.reader` ne considère pas la première ligne comme un en-tête : il la lit comme les
autres.

```python
next(fichier)      # retourne la première ligne et l'incrémente
fichier.__next__() # retourne la même valeur et l'incrémente
```

`next()` **retourne** la ligne consommée et déplace le curseur. Après `next(fichier)`,
le curseur est donc **déjà** sur la deuxième ligne. On peut aussi ignorer la première
ligne en l'affectant à une variable : `en_tete = next(fichier)`.

> [!TIP] En-tête automatique
> `csv.DictReader` conserve la première ligne en mémoire pour la réutiliser comme
> en-tête.

---

## VI. Écrire un CSV

### A. `csv.writer`

```python
import csv

mes_infos = [
    ["nom", "prenom", "age"],
    ["jean", "michel", "22"]
]

with open("data.csv", mode="w", newline="\n") as fichier:
    writer = csv.writer(fichier)
    writer.writerows(mes_infos)
```

Par défaut, `csv.writer` insère `\r\n` comme séparateur de ligne et, en mode texte,
Python **convertit** ce `\n` en `\r\n` — ce qui donne des fins de ligne doubles. Dans
l'exemple ci-dessus, `newline="\n"` empêche cette conversion.

### B. `csv.DictWriter`

```python
import csv

with open('data.csv', 'w', newline='') as fichier:
    champs = ['nom', 'age', 'ville']
    writer = csv.DictWriter(fichier, fieldnames=champs)

    writer.writeheader()
    writer.writerow({'nom': 'John Doe', 'age': 30, 'ville': 'New York'})
    writer.writerow({'nom': 'Jane Smith', 'age': 25, 'ville': 'London'})
    writer.writerows([
        {'nom': 'Mark', 'age': 25, 'ville': 'Paris'},
        {'nom': 'Val', 'age': 25, 'ville': 'Lyon'},
    ])
```

Sortie :

```text
nom,age,ville
John Doe,30,New York
Jane Smith,25,London
Mark,25,Paris
Val,25,Lyon
```

`DictWriter` prend `fieldnames` explicitement : c'est vous qui décidez de l'ordre des
colonnes, et `writeheader()` écrit la ligne d'en-tête avec.

### C. Ce que le module ne sait pas faire

Le module `csv` lit et écrit des **lignes de cellules**. Il ne connaît **aucun type** :
tout ce que vous lisez est une chaîne de caractères, y compris ce qui ressemble à un
nombre. Si vous voulez stocker autre chose qu'un tableau de valeurs — des listes, des
objets imbriqués, des nombres typés —, ce n'est pas le bon format : c'est le programme
du [chapitre 09](09-le-json.md).

Un dernier point, qui tient en une règle de bon sens côté écriture : **ne changez pas
le format du fichier en cours d'écriture**. Une ligne avec trois colonnes suivie d'une
ligne avec quatre colonnes n'est pas un CSV que quelqu'un pourra relire.

---

## VII. Atelier

Huit minutes, dans la continuité de l'atelier du chapitre 07 : on passe du fichier de
notes au fichier de données.

1. Créez un fichier `contacts.csv` avec `csv.DictWriter` et trois champs : `nom`,
   `prenom`, `mail`. Écrivez l'en-tête avec `writeheader()`, puis trois contacts avec
   `writerows`.
2. Relisez ce fichier avec `csv.DictReader` et affichez, pour chaque ligne,
   `ligne["prenom"]` suivi de `ligne["mail"]`.
3. Remplacez `DictReader` par `csv.reader` et passez l'en-tête. Vos deux boucles
   doivent afficher la même information — vérifiez-le.
4. Ajoutez un contact dont le prénom contient une **virgule** (par exemple
   `Jean, dit "Jeannot"`), relisez le fichier et regardez ce que renvoie le lecteur.
5. Reprenez l'exercice 1 du [chapitre 04](04-les-dataclasses.md) : remplacez la liste
   de contacts en mémoire par ce fichier, en construisant un `Contact` par ligne lue.

**Avant de passer au chapitre suivant**, vérifiez que :

- [ ] Mon fichier `contacts.csv` s'ouvre avec une ligne d'en-tête puis trois lignes.
- [ ] Ma boucle en `DictReader` n'utilise aucun index numérique.
- [ ] Les deux lectures (`reader` et `DictReader`) affichent la même information.
- [ ] Le prénom contenant une virgule ressort en **un seul** champ, entre guillemets dans le fichier.
- [ ] Je sais dire pourquoi `newline=""` ou `newline="\n"` est nécessaire à l'écriture.

---

## Points clés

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

---

[← Chapitre précédent](07-les-fichiers.md) · [Sommaire](Readme.md) · [Chapitre suivant →](09-le-json.md)
