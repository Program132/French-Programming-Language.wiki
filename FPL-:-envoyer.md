# _**envoyer**_

En FPL, on utilise que des mots français ! Par conséquent, nous devrons utiliser un autre mot que _print_ en FPL.

Pour envoyer un message dans la console, on utilisera _**envoyer**_ ! Pourquoi : print veut dire imprimer, mais pour rendre cela plus compréhensible, le langage utilisera _envoyer_, et on n'imprime pas quelque chose avec notre imprimante.

## Le format à suivre

En FPL, chaque instruction à un format à suivre. Pour _envoyer_ : `envoyer [MESSAGE]`

Ici, si on ne met rien comme argument on obtiendra rien. Si vous souhaitez envoyer un message, vous devez OBLIGATOIREMENT compléter l'argument.

Par exemple, une conversation pourrait être : 

```
envoyer Salut, comment vas-tu ?

envoyer Tres bien et toi?
envoyer Ca va, ca va.
```

Dans la console on obtiendra :

```
Salut, comment vas-tu ?
Tres bien et toi?
Ca va, ca va.
```


Vous remarquerez qu'aucune des phrases ci-dessus a des caractères spéciaux. Pourquoi : les ordinateurs. Si vous mettez des caractères spéciaux comme: é, #, @ ou encore à vous obtiendrez des caractères complètement étrange. De plus, constatez que l'espace vide dans l'exemple n'est pas dans le résultat dans la console.


## Le retour à la ligne

Depuis la V0.16, dans l'instruction _envoyer_ vous pouvez dès maintenant faire des retour à la ligne avec le symbole: _**/n**_
Pourquoi sous cette forme? Le / fait référence au saut de ligne en Français à l'écrit (dans la citation de poème dans un vers par exemple) et le _n_ fait référence au \n qui est sensé être le véritable symbole pour les sauts de lignes. 

Petit exemple simple et efficace: 

```
envoyer Salut /n comment vas-tu ?
```

Dans la console: 

```
Salut
comment vas-tu ?
```


On peut faire une accumulation de ce symbole comme : `/n /n /n Salut` ou autre !