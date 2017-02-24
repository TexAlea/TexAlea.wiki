Pour personnaliser davantage un modèle, il est possible de créer des variables qui porteront un nom choisi et qui seront sauvegardées dans un dictionnaire `var`.
Ces fonctions, si elles sont utilisées dans le modèle, doivent être effacées du corrigé (sinon de nouvelles valeurs aléatoires seront choisies).

## alea(a,b,_nom_)

Permet de définir un nombre entier aléatoire compris entre a et b qui sera sauvegardé dans `var['nom']`.

Exemple à insérer dans le modèle :
```
Nombre choisi : <<alea(11,15,'x')>>
Double du nombre choisi : <<2*var['x']>>
```

_Remarque_ : si on ne met pas de nom, le nombre n'est pas sauvegardé

## aleadecimal(nom)

Permet de définir un nombre décimal avec 1 à 3 chiffres pour la partie entière et 1 à 3 chiffres pour la partie décimale qui sera sauvegardé dans `var[nom]`.

## affectealeadecimal(nom)

Cette fonction réalise la même chose que aleadecimal sans en afficher le résultat dans le document final.

## affecte(valeur,nom)

Cette fonction permet de stocker `valeur`dans la variable `var['nom']`.  