## variables_perso.py

Le fichier `variables_perso.py`permet de créer des variables ou fonctions personnelles supplémentaires

Exemple de fichier `variables_perso.py` :

```
classe="6ème B"
eleves=["Thibault", "Aude", "Christophe", "Olivier"]
```
Utilisation dans un fichier tex : 

```
Fiche d'exercices \no <<version>> pour <<eleves[version]>>} de {<<classe>>}
```

## Fichier compagnon .py

Si un fichier .py a le même nom qu'un modèle .tex alors les fonctions déclarées dans ce fichier compagnon pourront être utilisées dans le modèle.