[← Chapitre précédent](04-les-dataclasses.md) · [Sommaire](Readme.md) · [Chapitre suivant →](06-les-design-pattern.md)

# 05 - Les exceptions

> Une division par zéro, un fichier absent, une saisie au lieu d'un nombre : le
> programme ne doit pas mourir là-dessus, et il ne doit pas le cacher non plus.
> Ce chapitre donne le vocabulaire et la mécanique pour traiter l'erreur imprévue
> comme un cas normal du programme.

**Durée** ≈ 65 min (lecture ≈ 25 min + atelier 35 min + réflexion) · **Prérequis** : [chapitre 03 — encapsulation et validation](03-poo-concepts-avances.md)

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

---

## Objectifs

À l'issue de ce chapitre, vous serez capable de :

- **Reconnaître** une exception et savoir qu'elle est un objet d'une classe dédiée.
- **Capturer** une exception avec `try` / `except`, avec ou sans message.
- **Lever** une exception explicite avec `raise` au bon moment.
- **Garantir** une libération de ressource avec `finally` et **nommer** les exceptions usuelles.

---

## I. Définition

Une exception en programmation est un **événement inattendu** ou une **erreur** qui
interrompt le cours normal de l'exécution d'un programme. Ce peut être une erreur de
syntaxe, une division par zéro, une tentative d'accès à une ressource indisponible,
etc.

Les exceptions sont **destinées à gérer des erreurs imprévues** qui peuvent survenir
pendant l'exécution d'un programme. Une exception non gérée se propage vers le haut
jusqu'à ce qu'elle soit **capturée ou que le programme s'arrête**.

La gestion des exceptions est une partie essentielle de la programmation. Elle permet
de **gérer les erreurs** de manière propre et de **s'assurer que le programme continue
de fonctionner** malgré les problèmes rencontrés.

---

## II. Les exceptions sont des classes

En Python, les exceptions sont représentées par des **classes**, qui héritent toutes
de la classe de base `Exception`.

`Exception` hérite elle-même de `BaseException`. Il est donc recommandé de capturer une
exception qui hérite de `Exception` plutôt que `BaseException` : cette dernière est la
classe de base de **toutes** les exceptions, y compris celles qui signalent qu'il faut
**arrêter** l'interpréteur (interruption clavier, demande de sortie).

Il est aussi recommandé d'utiliser l'exception **la plus spécifique** possible.
Capturer `Exception` revient à attraper tout et n'importe quoi : on masque les erreurs
que l'on n'avait pas prévues, et on rend le débogage plus difficile.

---

## III. Capturer une exception

### A. Le bloc `try` / `except`

Le bloc `try` et `except` est la structure la plus couramment utilisée pour gérer les
exceptions.

Les instructions placées dans le bloc `try` sont exécutées les premières. Si une
exception est levée pendant leur exécution, le reste du bloc est **ignoré** et le bloc
`except` est exécuté.

```python
try:
    resultat = 10 / 0
except ZeroDivisionError:
    print("Une erreur s'est produite : division par zéro.")
```

### B. `except ... as` — récupérer le message

Le bloc `except as` capture l'exception et l'associe à une variable (nom libre, par
convention un nom court qui la nomme), afin de pouvoir afficher son message.

```python
try:
    resultat = 10 / 0
except ZeroDivisionError as e:
    print("Une erreur s'est produite :", e)
```

### C. Lever une exception

Pour lever une exception **délibérément**, on utilise l'instruction `raise`. On
l'utilise pour signaler une erreur ou un cas d'erreur spécifique dans son propre code.

```python
def diviser(a, b):
    if b == 0:
        raise ValueError("Le dénominateur ne peut pas être zéro.")
    return a / b
```

Là où `try` / `except` **réagit** à une erreur, `raise` la **provoque** — et c'est ce
qui permet à une fonction de refuser brutalement des arguments invalides plutôt que de
retourner une valeur douteuse.

### D. Le bloc `finally`

Le bloc `finally` contient des instructions exécutées **quelle que soit la suite des
événements**, qu'une exception ait été levée ou non.

Il est généralement utilisé pour le **nettoyage des ressources** : fermetures de
fichiers, déconnexions de bases de données, libérations mémoire.

```python
fichier = open("inexistant.txt", "w")
try:
    fichier.write("Hello!")
finally:
    fichier.close()
```

### E. Le filet de sécurité

> [!WARNING] À manier avec précaution
> Vous pouvez utiliser `try/except` avec `Exception` pour agir comme un filet de
> sécurité, pour rattraper une exception qui pourrait ne pas avoir été prévue.
>
> Il faut dans ce cas la logger afin de **notifier le développeur**, sinon vous cachez
> un problème qui peut en engendrer d'autres par la suite, et le débogage est plus
> difficile.

---

## IV. Où placer le `try` ?

Le mot-clé `try` permet d'**encercler** la portion de code qui peut soulever une
exception. Une exception arrête l'exécution du bloc `try` et passe le flambeau au bloc
`except` : il faut donc que le `try` couvre **le moins de lignes possible**, pour ne
pas capturer l'erreur d'une ligne voisine qui n'avait rien à voir.

Si aucun `except` ne correspond au type de l'exception levée, le bloc `except` est
ignoré et l'exception se propage à l'appelant.

---

## V. La hiérarchie des exceptions

La classe mère de toutes les exceptions est `BaseException`. Les principales
sous-classes directes :

- `SystemExit` : élevée par `sys.exit()` ;
- `KeyboardInterrupt` : élevée lors d'une interruption clavier ;
- `GeneratorExit` : élevée lorsque le ramasse-miettes veut supprimer un générateur ;
- `Exception` : la classe de base des exceptions « normales ».

Les exceptions qui nous concernent au quotidien héritent de `Exception`. Les connaître
évite de les réinventer et aide à choisir le `except` le plus précis possible.

| Exception | Déclencheur |
|---|---|
| `Exception` | Classe de base de toutes les exceptions « normales ». |
| `StopIteration` | Signalée par `next()` quand un itérateur est épuisé. |
| `StopAsyncIteration` | Signalée par `await` quand un itérateur asynchrone est épuisé. |
| `ArithmeticError` | Classe de base des erreurs arithmétiques. |
| `OverflowError` | Résultat arithmétique trop grand pour être représenté. |
| `ZeroDivisionError` | Division euclidienne ou modulo par zéro. |
| `FloatingPointError` | Échec d'une opération en virgule flottante. |
| `AssertionError` | Instruction `assert` évaluée à `False`. |
| `AttributeError` | Attribution ou référence d'attribut invalide. |
| `BufferError` | Échec d'une opération sur un buffer. |
| `EOFError` | Pas d'entrée disponible interne. |
| `ImportError` | Instruction `import` qui échoue. |
| `ModuleNotFoundError` | Module introuvable. |
| `NameError` | Variable ou nom local inconnu. |
| `UnboundLocalError` | Variable locale référencée avant affectation. |
| `OSError` | Erreur système (regroupe de nombreuses erreurs d'entrée-sortie). |
| `EnvironmentError` | Exception fusionnée avec `OSError`. |
| `IOError` | Exception fusionnée avec `OSError`. |
| `WindowsError` | Erreur système spécifique à Windows, fusionnée avec `OSError`. |
| `FileExistsError` | Création d'un fichier ou dossier déjà existant. |
| `FileNotFoundError` | Fichier ou dossier absent. |
| `IsADirectoryError` | Opération demandée sur un dossier. |
| `NotADirectoryError` | Opération demandée sur un fichier. |
| `PermissionError` | Manque de permission pour réaliser la tâche. |
| `ProcessLookupError` | Identifiant de processus inconnu. |
| `TimeoutError` | Dépassement du délai système. |
| `KeyboardInterrupt` | L'utilisateur appuie sur Ctrl+C. |
| `GeneratorExit` | Demande de fermeture d'un générateur. |
| `SystemExit` | Demande de sortie du programme. |
| `RuntimeError` | Erreur détectée à l'exécution, sans catégorie plus précise. |
| `RecursionError` | Profondeur maximale de récursion dépassée. |
| `NotImplementedError` | Méthode associative à implémenter plus tard. |
| `SyntaxError` | Erreur dans le code source. |
| `IndentationError` | Indentation invalide. |
| `TabError` | Indentation incohérente entre onglets et espaces. |
| `SystemError` | Erreur interne de l'interpréteur. |
| `ReferenceError` | Référence faible utilisée pour un objet détruit. |
| `TypeError` | Opération ou fonction appliquée à un objet du mauvais type. |
| `IndexError` | Index de séquence hors plage. |
| `KeyError` | Clé absente du dictionnaire. |
| `ValueError` | Valeur non correcte pour le contexte. |
| `UnicodeError` | Erreur liée à l'encodage unicode (dérivée de `ValueError`). |
| `UnicodeDecodeError` | Échec du décodage unicode. |
| `UnicodeEncodeError` | Échec de l'encodage unicode. |
| `UnicodeTranslateError` | Échec de la traduction unicode. |
| `LookupError` | Clé ou index de recherche invalide (classe de base de `KeyError` et `IndexError`). |

---

## VI. Ateliers

### Exercice 1 — Une calculatrice qui ne plante pas (15 min)

1. Créez une fonction appelée `calculatrice` qui prend trois arguments : `nombre1`
   (un nombre), `nombre2` (un nombre), et `operation` (une chaîne de caractères
   représentant l'opération à effectuer, par exemple "+", "-", "*", "/").
2. À l'intérieur de la fonction, utilisez une instruction `try` pour gérer les
   exceptions qui pourraient se produire lors de l'opération.
3. Dans le bloc `try`, effectuez l'opération demandée (addition, soustraction,
   multiplication ou division) en fonction de la valeur de `operation`. Assurez-vous de
   retourner le résultat de l'opération.
4. Si une exception se produit, capturez-la et retournez un message d'erreur
   approprié. Par exemple, si une division par zéro se produit, retournez
   "Division par zéro impossible.".
5. En dehors du bloc `try`, appelez la fonction `calculatrice` avec différentes
   valeurs pour `nombre1`, `nombre2` et `operation` pour tester la gestion des
   exceptions.
6. Affichez le résultat ou le message d'erreur retourné par la fonction.

Voici un exemple d'utilisation de la fonction `calculatrice` :

```python
resultat = calculatrice(5, 2, "+")  # Résultat attendu : 7
print(resultat)

resultat = calculatrice(10, 0, "/")  # Résultat attendu : "Division par zéro impossible."
print(resultat)
```

### Exercice 2 — Une exception personnalisée (20 min)

L'objectif est de créer une exception personnalisée appelée `ValeurNegativeException`,
levée chaque fois qu'une valeur négative est rencontrée. Les étapes :

1. Créez une classe `ValeurNegativeException` qui hérite de la classe de base
   `Exception`.
2. Définissez un constructeur pour cette classe qui prend un message en argument et
   appelle le constructeur de la classe de base avec ce message.
3. Dans le constructeur, assurez-vous que le message contient une description claire de
   l'erreur, par exemple : "La valeur ne peut pas être négative.".
4. Créez une fonction appelée `verifier_valeur` qui prend un nombre en argument.
5. À l'intérieur de cette fonction, vérifiez si le nombre est négatif. Si c'est le cas,
   levez une instance de `ValeurNegativeException` en passant le message approprié.
6. Si le nombre est positif ou nul, affichez un message indiquant que la valeur est
   valide.
7. En dehors de la fonction `verifier_valeur`, appelez-la avec différentes valeurs pour
   tester la levée de l'exception personnalisée.
8. Capturez l'exception levée et affichez le message d'erreur.

Voici un exemple d'utilisation de l'exception personnalisée `ValeurNegativeException` :

```python
try:
    verifier_valeur(10)  # Valeur valide
    verifier_valeur(-5)  # Cette ligne devrait lever une exception
except ValeurNegativeException as e:
    print(e)  # Affiche "La valeur ne peut pas être négative."
```

**Avant d'ouvrir la correction**, vérifiez que :

- [ ] Ma calculatrice retourne bien un résultat, et n'affiche pas seulement un message.
- [ ] Une division par zéro ne fait pas s'arrêter le programme.
- [ ] Une opération inconnue (`"%"`) est signalée au lieu d'être ignorée en silence.
- [ ] Une saisie non numérique (`"abc"`) est capturée par un `except` explicite.
- [ ] Ma classe `ValeurNegativeException` hérite de `Exception` et transmet son message.
- [ ] Le `print(e)` affiche la phrase demandée, et non un message générique.
- [ ] `verifier_valeur(-5)` interrompt le `try` : la ligne suivante n'est pas exécutée.

<details>
<summary>Voir une correction possible</summary>

**Un chemin possible, pas le seul.**

**Exercice 1 — la calculatrice.** Un fichier, avec la fonction puis son utilisation
interactive :

```python
def calculatrice(a: float, b: float, operator: str) -> float | None:
    try:
        if operator == "+":
            return a + b
        elif operator == "-":
            return a - b
        elif operator == "*":
            return a * b
        elif operator == "/":
            return a / b  # lève ZeroDivisionError si b == 0
        else:
            print("Erreur : Veuillez entrer une opération valide.")
    except ZeroDivisionError as zero_division_exception:
        print(zero_division_exception)

try:
    nombre1 = float(input("Entrez le premier nombre : "))
    nombre2 = float(input("Entrez le deuxième nombre : "))
    operator = str(input("Entrez le signe du nombre : "))
    resultat = calculatrice(nombre1, nombre2, operator)
    if resultat:
        print(f"Le résultat de {nombre1} {operator} {nombre2} = {resultat}")
except ValueError:
    print("Erreur : Veuillez entrer des paramètres valides.\nLes nombres sont des floats ou des int.")
```

Trois lectures à en tirer :

- la division par zéro n'est **pas** testée à la main : on laisse `a / b` lever
  `ZeroDivisionError`, et on la capture. Tester `if b == 0` avant répéterait une règle
  déjà écrite dans l'`except` ;
- `float(input(...))` est l'autre source d'erreur du programme : une saisie non
  numérique lève une `ValueError`, capturée par le second bloc ;
- **le piège de `if resultat:`** : si le résultat est `0` (par exemple `5 - 5`), la
  condition est fausse et rien n'est affiché. Écrivez `if resultat is not None:` pour
  distinguer « pas de résultat » de « résultat nul ».

**Exercice 2 — l'exception personnalisée.**

```python
class ValeurNegativeException(Exception):
    def __init__(self, message="Une erreur personnalisée s'est produite."):
        super().__init__(message)


def verifier_valeur(valeur):
    if valeur < 0:
        raise ValeurNegativeException()
    else:
        print(valeur)  # affiche la valeur valide


try:
    verifier_valeur(10)  # valeur valide
    verifier_valeur(-5)  # cette ligne devrait lever une exception
except ValeurNegativeException as alias_exception:
    print(alias_exception)
```

**Ce que cette correction ne fait pas, et que l'énoncé demandait.** L'énoncé veut le
message "La valeur ne peut pas être négative." ; ici, le message **par défaut** est
"Une erreur personnalisée s'est produite." et la levée n'en passe aucun. Deux
corrections équivalentes :

```python
raise ValeurNegativeException("La valeur ne peut pas être négative.")
```

ou, en changeant la valeur par défaut du constructeur :

```python
def __init__(self, message="La valeur ne peut pas être négative."):
```

**Points à retenir.**

- Une exception personnalisée est une classe qui hérite de `Exception` ; le
  constructeur transmet le message à `super().__init__(message)`.
- `raise` interrompt immédiatement le bloc `try` : le `else` de `verifier_valeur` n'est
  jamais atteint sur une valeur négative, et la ligne suivante du `try` non plus.
- Sans message pertinent, une exception est difficile à diagnostiquer : le message fait
  partie de l'API de l'exception.

</details>

---

## Points clés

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

---

## 🧠 Vérifiez vos acquis

*Formatif, jamais noté. Répondez sans relire le chapitre. Les réponses se déplient juste après le séparateur : ce qui compte est de repérer où vous vacillez, pas de faire 5 sur 5.*

**1.** Un bloc `try` de cinq lignes lève une exception à la troisième. Que devient l'exécution ?

- A. Les lignes 4 et 5 sont exécutées, puis le bloc `except` correspondant
- B. Les lignes 4 et 5 sont ignorées et le bloc `except` du type correspondant est exécuté
- C. Le programme s'arrête immédiatement, quel que soit le `except` écrit ensuite
- D. Python rejoue le bloc `try` depuis le début, avec la correction apportée par l'`except`

**2.** Pourquoi écrire `except FileNotFoundError` plutôt que `except Exception` autour d'un `open()` ?

- A. Parce que `Exception` est une classe abstraite qu'il est interdit de capturer directement
- B. Parce qu'un `except` large avale aussi les erreurs voisines non prévues et masque les vrais bugs
- C. Parce que `FileNotFoundError` est la seule exception qu'un `open()` puisse jamais lever
- D. Parce qu'un `except` précis est exécuté plus vite qu'un `except` général, ce qui compte en boucle

**3.** Un bloc `finally` est présent autour d'un traitement de fichier. Quand ses instructions s'exécutent-elles ?

- A. Uniquement quand une exception a été levée dans le `try`
- B. Uniquement quand aucune exception n'a été levée dans le `try`
- C. Dans tous les cas, qu'il y ait eu une exception, qu'elle ait été capturée ou non
- D. Seulement si le bloc `except` s'est exécuté avec succès lui aussi

**4.** Une classe `ValeurNegativeException` est déclarée sans hériter d'`Exception`. Que se passe-t-il au `raise` ?

- A. Rien de particulier : Python accepte de lever n'importe quelle classe
- B. Une `TypeError` est levée, car on ne peut lever que des instances dérivant de `BaseException`
- C. Le `except ValeurNegativeException` la capture quand même, l'héritage n'étant qu'une convention
- D. Une `SyntaxError` empêche le module d'être importé, la classe étant mal déclarée

**5.** *Question ouverte (4 lignes).* Vous écrivez `lire_config(chemin)` qui lit un fichier JSON de configuration. Indiquez, en les nommant, les trois erreurs distinctes que l'appelant peut vouloir traiter différemment, et dites pour chacune quel `except` vous écririez. Terminez par ce que vous feriez du fichier ouvert, et avec quel bloc.

---

<details>
<summary>Vérifier ses réponses</summary>

### Réponses

**1. B.** Dès l'exception, le bloc `try` est abandonné : les lignes suivantes ne s'exécutent pas, et la main passe au `except` du type correspondant.
**Pourquoi :** « les instructions placées dans le bloc `try` sont exécutées les premières. Si une exception est levée, le reste du bloc est ignoré et le bloc `except` est exécuté ».

**2. B.** Un `except Exception` capture tout, y compris les `TypeError` et `NameError` d'à côté : le programme continue avec un état faux et le débogage devient difficile.
**Pourquoi :** le chapitre recommande l'exception la plus spécifique possible, et ne permet le filet de sécurité que s'il **loggue** l'exception imprévue.

**3. C.** Le bloc `finally` s'exécute quelle que soit la suite des événements — c'est précisément pour cela qu'on y met le nettoyage des ressources (`fichier.close()`).
**Pourquoi :** un `except` n'est pas déclenché si aucune exception n'est levée ; seul `finally` garantit le passage, y compris quand l'exception se propage plus haut.

**4. B.** `raise` n'accepte que des instances de classes dérivant de `BaseException` ; une classe qui n'en dérive pas provoque une `TypeError` au moment du `raise`.
**Pourquoi :** toutes les exceptions héritent de `BaseException` ; c'est ce lien qui leur permet d'être levées et capturées par `except`.

**5.** Attendu, avec des noms d'exceptions exactes et des traitements distincts : `FileNotFoundError` si le chemin est absent (créer un fichier par défaut, ou prévenir l'utilisateur) ; `json.JSONDecodeError` si le contenu n'est pas du JSON valide (signaler que le fichier est corrompu plutôt que de repartir de zéro) ; `PermissionError` si la lecture est refusée (demander l'accès, ne pas écraser). Pour le fichier ouvert : le refermer dans un bloc `finally`, ou — meilleure pratique vue au chapitre 07 — utiliser `with open(...)`, qui s'en charge.
**Pourquoi :** ces trois échecs ont trois remédiations différentes ; les fondre dans un `except Exception` unique supprimerait le choix. Le `finally` est le bloc qui garantit la fermeture, `with` en est la forme condensée.

</details>

---

[← Chapitre précédent](04-les-dataclasses.md) · [Sommaire](Readme.md) · [Chapitre suivant →](06-les-design-pattern.md)
