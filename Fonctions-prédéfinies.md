Plusieurs fonctions sont définies pour faciliter la création des modèles.

### terme(a)

* `terme(0)` => `0`
* `terme(3)` => `3`
* `terme(-4)` => `-4`

Exemple d'utilisation dans des calculs sur les relatifs :

```
\begin{itemize}
%% for i in range(0,3)
  \item $<<nZ[i]>> <<terme(mZ[i])>>=\ldots$
%% endfor
\end{itemize}
```
Le signe sera systématiquement explicite pour les nombres mZ[i], ce qui est souhaitable pour une addition de relatifs. Ce code génèrera des questions de la forme `3 - 4 = ...`.

### facteur(a)

* `facteur(3)` => `3`
* `facteur(-4)` => `(-4)`
* `facteur(0)` => `0`

Exemple d'utilisation dans des calculs sur les relatifs :

```
\begin{itemize}
%% for i in range(4,8)
  \item $<<nZ[i]>>\times<<facteur(mZ[i])>>=\ldots$
%% endfor
\end{itemize}
```
Les parenthèses seront ajoutées, uniquement si mZ[i] est négatif. Ce code génèrera des questions de la forme `-3  × (- 4) = ...` ou `-5 × 3=...`, etc...

### prix(a)

Affiche le nombre entier (s'il est entier) ou (s'il est décimal) avec deux décimales et la virgule en séparateur décimale.

Attention, le résultat est de type string

* `prix(54)`=> 54
* `prix(54.3)` => 54,30

### HMS(h,m,s)

Affiche la durée en mode mathématique au format HMS.

`HMS(2,31,15)` => `$2~\text{h}~31~\text{min}~15~\text{s}$`

### ecriture_decimale(d,type)

Renvoie le nombre décimale, une fraction décimale ou la somme de la partie entière et d'une fraction décimale.

* `ecriture_decimale(3.57)` ou `ecriture_decimale(3.57,1)` => `\nombre{3.57}`
* `ecriture_decimale(3.57,2)` => `\dfrac{\nombre{357}}{\nombre{100}}`
* `ecriture_decimale(3.57,3)` => `3+\dfrac{\nombre{57}}{\nombre{100}}`

### rearrangement(n)

Fournit une liste des n premiers nombres entiers dans un ordre aléatoire

Exemple : `rearrangement(4)` => `(3,2,4,1)`


### melanger(liste)

Mélange aléatoirement une liste et renvoit un chaine de caractère avec tous les éléments concaténés.

```
<<melanger(('La variable a est '~var['a'],'La variable b est '~var['b']))>>
```
Qui pourra donner comme résultat : `La variable a est 3 La variable b est 5` ou `La variable est 5 La variable b est 3\\`

Remarques : 
* Il faut 2 parenthèses ouvrantes est fermantes car l'argument de melanger est de type liste.
* Le ~ permet de concaténer tous les éléments sous la forme d'une chaine de caractère.
* Il faut doubler tous les slashs. On écrira `\\hfill` pour obtenir `\hfill` et `\\\\` pour obtenir `\\`.

### melangeritemize(liste)

Mélange aléatoirement une liste et renvoie un environnement _itemize_ avec tous les éléments.

```
<<melangeritemize(('La variable a est '~var['a'],'La variable b est '~var['b']))>>
```

pourra donner

```
\begin{itemize}
    \item La variable b est 5
    \item La variable a est 3
\end{itemize} 
```

### melangeritemize(liste)

Mélange aléatoirement une liste et renvoie un environnement _enumerate_ avec tous les éléments.

```
<<melangerenumerate(('La variable a est '~var['a'],'La variable b est '~var['b']))>>
```

pourra donner

```
\begin{enumerate}
    \item La variable b est 5
    \item La variable a est 3
\end{enumerate} 
```

### melangernewline(liste)

Mélange aléatoirement une liste et renvoie chaque élément sur une nouvelle ligne.

```
<<melanger(('La variable a est '~var['a'],'La variable b est '~var['b']))>>
```

pourra donner

```
La variable b est 5\\
La variable a est 3
```

### melangerhfill(liste)

Mélange aléatoirement une liste et renvoie tous les éléments séparés par _hfill_.

```
<<melanger(('La variable a est '~var['a'],'La variable b est '~var['b']))>>
```

pourra donner

```
La variable b est 5 \hfill La variable a est 3
```

