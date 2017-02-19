Un modèle est un fichier LaTeX contenant des balises qui seront remplacés dans le document final. Plusieurs modèles sont déjà définis dans le répertoire `modele` du programme.

# Syntaxe générale

Le code interprété par TexAlea doit être balisé de la manière suivante : 

* Bloc : `## Bloc ##`
* Variables et calculs `<< N >>`
* Commande sur une ligne : `%% Commande`
* Commentaire sur plusieurs lignes : `\#{ Commentaire }`
* Commentaire court : `%# Commentaire`

# En-tête du fichier LaTeX

Il ne faut pas écrire `\begin{document}` (ni `\end{document}`), le script va automatiquement insérer : 

```
\documentclass[a4paper,11pt,fleqn]{article}
\input{preambule}
\begin{document}
\pagestyle{empty}
```

Lorsqu'on souhaite personnaliser le fichier LaTeX, on peut écrire un fichier `preambule-perso.tex` qui sera inséré au début du document.

# Question
Pour générer des questions aléatoires, on peut commencer par utiliser des [[variables prédifinies|Variables prédifinies]] n et m dans le document exemple.tex :

`Calculer : $<<n[0]>> \times <<m[0]>> = \ldots$`

# Correction
Pour générer une correction au fichier exemple.tex, créer un fichier exemple-cor.tex avec le contenu :

`Le résultat est : $<<n[0]>> \times <<m[0]>> = <<n[0]*m[0]>>$`


# Boucle

On peut transformer la question précédente pour générer quatre questions (de 0 à 3) aléatoires.

```
\begin{itemize}
%% for i in range(0,3)
  \item Calculer : $<<n[i]>> \times <<m[i]>> = \ldots$
%% endfor
\end{itemize}
```

Le corrigé est alors adapté en conséquence :

```
\begin{itemize}
%% for i in range(0,3)
  \item Le résultat est : $<<n[i]>> \times <<m[i]>> = <<n[i]*m[i]>>$
%% endfor
\end{itemize}
```

# Test

```
%% if i==1
	blabla
%% elif i==2
	blibli
%% else
	blublu
%% endif
```

# Affectation

```
%% set titre = 'Mon Titre'
```

# Variables et fonctions prédéfinies

Pour faciliter l'écriture des modèles, des [[variables prédéfinies|Variables prédéfinies]] et des [[fonctions prédéfinies|Fonctions prédéfinies]] sont disponibles.

# Pour aller plus loin

TexAlea utilise le moteur de template Jinja2 dont [documentation](http://jinja.pocoo.org/docs/2.9/templates/) vous permettra d'aller plus loin.

