![AlgoIDE screenshot](screenshot.png)
# AlgoIDE

A small editor to **write and run algorithms in French pseudo-code** (*algo*), right in your browser. Made to help students practise algorithmics and prepare for exams.

**Try it live: [algo-ide.netlify.app](https://algo-ide.netlify.app)**

No install, no account, no dependencies. The whole app is a single `index.html` file.

## What you can do

- **Write and run** French pseudo-code with the **Run** button, `Ctrl+Enter` or `F5`. Use **Stop** to cancel a running program.
- **Get help while typing**: syntax highlighting, line numbers with the error line marked, auto-indentation, and suggestions (press `Tab` to accept). Turn suggestions off for revision mode.
- **Learn from examples**: pick one from the *Exemples* menu (Bonjour, Moyenne, Pair ou impair, Table, Somme).
- **Practise with challenges** (*Défis* tab): 9 exam-style exercises covering `Si`, `Pour` and `Tant que`. Read the task, write your algorithm, use the hint if you're stuck, then click **Vérifier**. Your code is run against test inputs and you see which tests pass. There is also a random-challenge button.
- **Use it anywhere**: light and dark themes, and a layout that works on phones.

## A quick example

```
Algorithme Table
Variables
  n, i : Entier
Début
  Ecrire("Table de : ")
  Lire(n)
  Pour i de 1 à 10 Faire
    Ecrire(n, " x ", i, " = ", n * i)
  FinPour
Fin
```

## Language reference

| | |
|---|---|
| Structure | `Algorithme`, `Constante`, `Variables`, `Début` ... `Fin` |
| Types | `Entier`, `Reel`, `Chaine`, `Caractere`, `Booleen` |
| Assignment | `a <- 5` (or `←`) |
| Input / output | `Lire(x)`, `Ecrire("x = ", x)` |
| Conditions | `Si ... Alors ... SinonSi ... Sinon ... FinSi` |
| Loops | `Pour i de 1 à 10 [pas 1] Faire ... FinPour`, `Tant que ... Faire ... FinTantQue` |
| Operators | `+ - * / div mod ^` |
| Comparison | `= <> < > <= >=` |
| Logic | `et`, `ou`, `non` |
| Functions | `Racine`, `Abs`, `Ent`, `Arrondi`, `Alea(n)`, `Longueur(s)` |
| Comments | `// comment` |

Capital letters and accents don't matter, so `Début` and `debut` both work.

## Privacy

AlgoIDE runs entirely in your browser. It sends nothing anywhere, uses no cookies, and doesn't store anything. Your code disappears when you close the page.

## Run it on your own computer

Download `index.html` and open it in any modern browser. It works offline.
