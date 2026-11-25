[← Chapitre précédent](06-les-design-pattern.md) · [Sommaire](Readme.md) · [Chapitre suivant →](08-le-csv.md)

# 07 - Les fichiers

> Tant que les données vivent dans une variable, elles meurent avec le programme. Ce
> chapitre donne les gestes de base : ouvrir, lire, écrire, refermer — et surtout
> comprendre comment un fichier est réellement stocké, pour ne plus être surpris par
> un retour à la ligne.

**Durée** ≈ 60 min (lecture ≈ 25 min + atelier 30 min) · **Prérequis** : [chapitre 05 — les exceptions](05-les-exceptions.md)

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

---

## Objectifs

À l'issue de ce chapitre, vous serez capable de :

- **Ouvrir** un fichier avec le bon mode et savoir ce que chaque lettre du mode change.
- **Garantir** la fermeture d'un fichier avec `with`.
- **Déplacer** le curseur avec `seek()` et `tell()`, et lire ligne par ligne.
- **Expliquer** l'encodage et la gestion universelle des fins de ligne.

---

## I. Ouvrir un fichier

Le **file object** est une instance de la classe `io`, qui permet de manipuler un
fichier en Python. Elle dispose de plusieurs méthodes et attributs, dont la plupart ne
sont disponibles que si le fichier a été ouvert selon le bon mode.

La méthode `open()` nous renvoie une instance de `io`, et se paramètre de la façon
suivante :

```python
fichier = open("fichier.txt", "r")
```

Le chemin est relatif ou absolu, selon votre besoin (voir la section III).

### A. L'alias

L'alias est une variable qui référence l'objet de la classe `io` afin de pouvoir
utiliser ses méthodes et attributs. Il doit être évocateur. Exemples :
`alias_texte_rapide`, `alias_ecriture`, `alias_lecture_ligne`.

> [!TIP] À retenir
> Il ne faut surtout pas oublier le `.close()` ou le `with`.

### B. Les paramètres

- **file** : chemin, nom du fichier, ou les deux ;
- **mode** : mode d'ouverture et de fermeture ;
- **buffering** : le buffer (zone mémoire tampon) ;
- **encoding** : l'encodage utilisé pour lire et écrire ;
- **errors** : comment gérer les erreurs d'encodage ;
- **newline** : comment gérer les fins de ligne lors de la lecture ;
- **closefd** : si `False`, le descripteur (un identifiant numérique du fichier côté système) doit être fermé manuellement (déconseillé) ;
- **opener** : fonction personnalisée qui ouvre le fichier, doit retourner un descripteur de fichier ouvert.

---

## II. Fermer un fichier

Ne jamais oublier de **fermer les fichiers** après les avoir utilisés est une
excellente pratique, et est une source fréquente de bugs : les fichiers ouverts ne
sont pas automatiquement fermés par Python si vous ne le faites pas vous-même, et un
programme qui tourne en boucle finit par manquer de descripteurs disponibles.

### A. `.close()`

Fermer un fichier **vide le buffer** : tout ce qui n'a pas encore été écrit sur le
disque **y est écrit**, et le **descripteur de fichier est fermé**.

```python
fichier = open("chemin", "r")
# Traitement
fichier.close()
```

### B. Le `with … as`

Le mot-clé `with` permet de **s'occuper lui-même de la fermeture du fichier**, dès que
l'on sort du bloc. C'est la méthode recommandée : il n'y a plus de `.close()` à
oublier, et la fermeture a lieu même si une exception est levée dans le bloc.

```python
with open("chemin", "r") as fichier:
    # Traitement
    pass
# Le fichier est fermé ici, même si une exception a été levée dans le bloc
```

C'est l'association de `try/finally` en plus court : le `with` joue le rôle du
`finally` (chapitre 05), et le bloc est délimité par l'indentation.

---

## III. Contexte du fichier

Vous pouvez ouvrir un fichier avec un **chemin complet** (absolu), ou avec un **chemin
relatif au script qui l'appelle**.

Attention : le chemin relatif est relatif au script qui tourne. Avec un
`main.py` qui lance un autre module, il est donc possible d'être amené à écrire `"../"`
dans le chemin du fichier, parce que le programme n'est pas lancé depuis le dossier de
votre module.

L'astuce pour retrouver le dossier du fichier en cours, même lorsqu'il est importé
depuis ailleurs :

```python
import os

os.path.dirname(os.path.abspath(__file__))
```

---

## IV. Les modes d'ouverture

### A. Les modes de base

Le mode **`w`** ouvre un fichier en écriture. Si le fichier n'existe pas, il est créé ;
sinon, **il est vidé** avant l'écriture. Si le chemin n'existe pas, une
`FileNotFoundError` est levée.

Le mode **`r`** ouvre un fichier en lecture. Si le fichier n'existe pas, une
`FileNotFoundError` est levée.

> [!TIP] Un `with` n'écrase pas un `with`
> Un fichier ouvert en mode `w` dans un bloc `with` sera vidé. Un autre bloc `with`
> ouvert plus tard sur le même fichier ne le videra pas si le premier est déjà fermé :
> ce qui écrase, c'est le mode, pas le `with`.

```python
with open("chemin", "w") as fichier:
    # On écrase tout le fichier
    pass

with open("chemin", "r") as fichier:
    # Lecture du fichier
    pass

fichier = open("chemin", "w")  # On écrase tout le fichier
fichier.close()                # Pensez à le fermer, sinon le buffer peut ne pas s'écrire
```

### B. Ajouter du texte

Le mode **`a`** ouvre un fichier en écriture, mais ne l'écrase pas : le curseur est
placé **à la fin du fichier**, et tout ce que vous écrivez est **ajouté à la fin**. Le
fichier est créé s'il n'existe pas.

### C. Le signe `+`

Le signe `+` ajoute la capacité **inverse** au mode choisi. Avec `r+` on peut lire et
écrire, mais on ne peut pas ajouter de texte à la fin sans déplacer le curseur (pas de
création non plus) ; `w+` écrase le contenu puis permet de lire ce qu'on vient
d'écrire ; `a+` ajoute à la fin et permet de lire, avec création si nécessaire.

```python
with open("chemin", "w+") as fichier:
    fichier.write("Hello !")
    fichier.seek(0)      # Le curseur revient au début du fichier
    print(fichier.read())  # Hello !
```

Le mode `w+` permet ici de lire **et** écrire dans le fichier, et comme le contenu est
écrasé à l'ouverture, il ne reste que `Hello !`.

### D. Les autres modes

- **`rb`** : lecture binaire (à n'importe quel mode, vous pouvez ajouter un `b`).
  Un fichier est en réalité stocké sous forme de **bits** (des `0` et des `1`). Le mode
  texte, lui, est **encodé** : des bits interprétés comme du texte selon un encodage
  (voir la section VII).
- **`xb`** : mode exclusif, qui permet de créer un fichier et d'y écrire, **mais ne
  l'écrase pas**.
- **`wt`** : mode texte (le `t` est le comportement par défaut).

---

## V. Les outils de l'objet fichier

### A. Connaître son fichier

- `.filemode()` : renvoie le mode d'ouverture du fichier ;
- `.closed` : `True` si le fichier est fermé ;
- `.writable()` : `True` si le fichier est inscriptible ;
- `.readable()` : `True` si le fichier est en lecture ;
- `.seekable()` : `True` si l'on peut bouger le curseur.

```python
with open("chemin", "r") as fichier:
    print(fichier.filemode())  # 'r'
    print(fichier.closed)      # False — on est dans le bloc
    print(fichier.writable())  # False — mode r : pas d'écriture
    print(fichier.readable())  # True
    print(fichier.seekable())  # True
```

Ces valeurs sont très utiles pour **éviter des traitements inutiles** : vérifier
`.readable()` avant de lire, par exemple, plutôt que de laisser l'opération échouer.

### B. Lire

- `.readline()` : lit **une ligne**, et déplace le curseur à la ligne suivante ;
- `.readlines()` : retourne une **liste de chaînes de caractères**, chaque chaîne étant
  une ligne.

```python
with open("chemin", "r") as fichier:
    line = fichier.readline()
    # Le curseur est désormais positionné sur la deuxième ligne.

# Afficher les caractères après "Bonjour : "
with open("chemin", "r") as fichier:
    fichier.readline()      # on consomme la première ligne
    for char in fichier.read():  # puis on lit tout le reste
        print(char, end="")

# Afficher les lignes une à une
with open("chemin", "r") as fichier:
    for line in fichier.readlines():
        print(line, end="")
```

Chaque chaîne renvoyée par `readlines()` **conserve son `\n`** : si on l'affiche avec
un `print()` sans `end=""`, chaque ligne est suivie d'une ligne vide. C'est le détail
le plus fréquent quand on « lit des lignes » pour la première fois.

### C. Se déplacer

- `.seek()` : déplace le curseur dans le fichier ;
- `.tell()` : renvoie la position courante du curseur.

```python
with open("chemin", "r") as fichier:
    # Fichier contenant :
    # "J'aime la programmation
    # en Python
    # Je mange une banane"

    fichier.readline()
    fichier.readline()
    fichier.readline()

    print(fichier.tell())  # position en fin de fichier
    fichier.seek(0)        # Le curseur est désormais au début du fichier
```

La position renvoyée par `tell()` se compte en **octets** depuis le début du fichier,
retours à la ligne compris : la valeur exacte dépend donc de la façon dont le fichier a
été enregistré. Le geste important est `seek(0)` : sans lui, on ne peut pas relire un
fichier que l'on vient de parcourir.

### D. Écrire plusieurs lignes d'un coup

`.writelines()` permet d'écrire le contenu d'une **itérable de chaînes** d'un seul
appel. Attention : elle n'ajoute **aucun** retour à la ligne — c'est à vous de les
écrire dans les chaînes.

```python
ma_liste = ["1\n", "2\n", "3\n"]

file = open("foo.txt", "w")
file.writelines(ma_liste)
file.close()  # sans fermeture, le buffer n'est pas garanti écrit

file = open("foo.txt", "r")
for line in file.readlines():
    print(line, end="")  # 1 2 3 sur trois lignes
file.close()
```

Sans le `\n` dans les chaînes, le fichier contiendrait `123` sur une seule ligne.

---

## VI. Encodage

L'**encodage** est une méthode de représentation de caractères via un code numérique.
Pour écrire et lire ces caractères, il faut utiliser **le même encodage** dans les deux
sens.

L'encodage par défaut de Python est `locale.getpreferredencoding(False)`. Il est donc
possible qu'il diffère selon le système où tourne le script.

**Toujours préciser son encodage** avec `encoding=`, par exemple `utf-8`, pour
garantir un encodage commun. Dans le cas contraire, l'erreur typique est un
`UnicodeDecodeError` qui n'apparaît que sur la machine d'un autre :

```
UnicodeDecodeError: 'charmap' codec can't decode byte 0x81 in position 12: character maps to <undefined>
```

---

## VII. Séparation de ligne

Un fichier est **une suite d'octets**, avec plusieurs balises invisibles (retours à la
ligne, tabulations, fin de fichier). Selon les systèmes, la balise de fin de ligne
utilise soit `\n` (Linux, macOS), soit `\r\n` (Windows).

Python est **agnostique au système** grâce à la **gestion universelle des fins de
ligne**. Lors de la lecture d'un fichier, Python convertit automatiquement la balise
correspondant au système de lecture vers la sienne. C'est-à-dire que si un fichier est
écrit sous Windows, Python le lira et interprétera la balise `\r\n` comme `\n`, et
n'affichera que `\n`.

Pour empêcher cette conversion automatique, utilisez `newline=""`.

```python
with open("chemin", "r", newline="") as fichier:
    print(repr(fichier.read()))
```

Sortie obtenue :

- sur Windows : `Bonjour:\r\nBienvenue au CFA\r\n...`
- sur Linux : `Bonjour:\nBienvenue au CFA\n...`

Le mode d'écriture utilise `\n` par défaut.

---

## VIII. Atelier

Trois manipulations courtes, dans un même fichier de votre création, à faire dans
l'ordre — chacune réutilise ce que la précédente a écrit.

1. **Écrire.** Ouvrez un fichier `notes.txt` en mode écriture et écrivez-y trois
   phrases, une par ligne (avec `writelines`, ou trois appels à `write`). Refermez-le.
2. **Relire.** Relisez le fichier de deux façons : avec `readline()` dans une boucle,
   puis avec `readlines()`. Affichez la liste renvoyée par `readlines()` avec `repr()`
 : que contiennent les fins de chaîne ?
3. **Revenir en arrière.** Sans refermer le fichier, affichez `tell()`, puis
   `seek(0)`, puis `read(5)`. Expliquez en une phrase pourquoi `read(5)` renvoie bien
   les cinq premiers caractères et non un morceau du milieu.
4. **Ajouter.** Ajoutez une quatrième ligne **sans écraser** les trois premières. Quel
   mode avez-vous choisi, et que se passerait-il avec `w` ?
5. **Interroger l'objet.** Pour chacun des modes utilisés (`r`, `w`, `a`), affichez
   `readable()`, `writable()` et `closed` une fois sorti du bloc `with`.

**Avant de passer au chapitre suivant**, vérifiez que :

- [ ] Mon fichier contient bien quatre lignes distinctes à la fin de l'atelier.
- [ ] J'ai observé un `\n` en fin de chaque chaîne renvoyée par `readlines()`.
- [ ] Je sais dire ce que `read(5)` renvoie, et pourquoi il a fallu un `seek(0)`.
- [ ] J'ai utilisé le mode `a`, pas `w`, pour l'ajout — et je sais ce que `w` aurait fait.
- [ ] Tous mes fichiers sont ouverts avec un `with`, ou fermés explicitement.
- [ ] J'ai précisé `encoding="utf-8"` quelque part au moins une fois, et je sais pourquoi.

---

## Points clés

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

---

## 🧠 Vérifiez vos acquis

*Formatif, jamais noté. Répondez sans relire le chapitre. Les réponses se déplient juste après le séparateur : ce qui compte est de repérer où vous vacillez, pas de faire 5 sur 5.*

**1.** Un fichier de dix lignes est ouvert en mode `w` dans un `with`, et rien n'y est écrit. Que devient le fichier à la sortie du bloc ?

- A. Il reste inchangé, puisqu'aucune écriture n'a eu lieu
- B. Il est vidé, car le mode `w` écrase le contenu dès l'ouverture
- C. Il est supprimé du disque, aucune écriture n'ayant validé sa présence
- D. Il est recopié dans le buffer, puis restauré à la fermeture du fichier

**2.** Pourquoi `with open(...) as f` est-il préféré à `f = open(...)` suivi de `f.close()` ?

- A. Parce qu'il ferme le fichier même si une exception est levée dans le bloc
- B. Parce qu'il évite la lecture du fichier en mémoire, ce qui le rend plus rapide
- C. Parce qu'il autorise le mode `w` sans écraser le contenu existant
- D. Parce qu'il applique automatiquement l'encodage `utf-8` à la lecture

**3.** `readlines()` sur un fichier de trois lignes renvoie…

- A. Une chaîne unique contenant tout le contenu, avec les `\n` conservés
- B. Une liste de trois chaînes, chacune se terminant par son `\n`
- C. Une liste de trois chaînes, nettoyées de leur `\n` par Python
- D. Un itérateur qui ne peut être parcouru qu'une fois, et qui renvoie des octets

**4.** On appelle `writelines(["1", "2", "3"])`. Ce que contient le fichier ensuite :

- A. Trois lignes, `writelines` ajoutant le séparateur entre les éléments
- B. Une seule ligne, `123`, car la méthode n'ajoute aucun retour à la ligne
- C. Une erreur de type, la méthode exigeant des chaînes terminant par `\n`
- D. Trois lignes, mais seulement si le fichier a été ouvert en mode `a`

**5.** *Question ouverte (4 lignes).* Un collègue vous envoie un fichier `comptes.txt` créé sous Windows ; votre script Linux lit le fichier sans `newline=""` et affiche des lignes qui semblent correctes, mais son script, lancé sur le même fichier, lève un `UnicodeDecodeError` mentionnant `charmap`. Expliquez d'où vient l'erreur, ce que vous changez dans `open()`, et si la gestion universelle des fins de ligne aurait pu quelque chose ici.

---

<details>
<summary>Vérifier ses réponses</summary>

### Réponses

**1. B.** Le mode `w` vide le fichier **à l'ouverture**, indépendamment de toute écriture : à la sortie du bloc, le fichier existe mais est vide.
**Pourquoi :** le chapitre est explicite — « si le fichier n'existe pas, il est créé ; sinon, il est vidé avant l'écriture ». Pour ne rien perdre, on ouvre en `r`, ou en `a` si on veut ajouter.

**2. A.** Le `with` joue le rôle d'un `finally` : la fermeture a lieu à la sortie du bloc, que le bloc se termine normalement ou par une exception.
**Pourquoi :** avec un `close()` à la main, la ligne est sautée dès qu'une exception remonte, et le buffer peut ne pas être écrit. Les autres réponses attribuent au `with` des effets (vitesse, encodage, préservation) qu'il n'a pas.

**3. B.** Une liste d'une chaîne par ligne, **avec** le `\n` final conservé — d'où le `end=""` dans les exemples pour éviter une ligne vide.
**Pourquoi :** c'est ce que montre la section V.B ; ce sont ces `\n` que l'on voit dans un `repr()`, et que l'on retire soi-même avec `strip()` si on ne veut que le texte.

**4. B.** `writelines` écrit les chaînes les unes après les autres, sans rien ajouter : le fichier contient `123` sur une seule ligne.
**Pourquoi :** la méthode écrit une itérable de chaînes, elle ne formatte rien ; le séparateur est à mettre **dans** les chaînes (`["1\n", "2\n", "3\n"]`).

**5.** Attendu : l'erreur vient de l'**encodage**, pas des fins de ligne — le script du collègue utilise l'encodage par défaut de son système (`charmap`, c'est-à-dire un code page Windows) sur un fichier écrit en UTF-8 ; la correction est de passer `encoding="utf-8"` (et de le faire des deux côtés) ; la gestion universelle des fins de ligne n'aurait rien changé, car elle convertit `\r\n` en `\n`, elle ne devine pas un encodage.
**Pourquoi :** le chapitre sépare les deux mécanismes : `encoding=` règle la lecture des octets en caractères, `newline=` règle la conversion des fins de ligne. Confondre les deux est l'erreur classique sur ce message.

</details>

---

[← Chapitre précédent](06-les-design-pattern.md) · [Sommaire](Readme.md) · [Chapitre suivant →](08-le-csv.md)
