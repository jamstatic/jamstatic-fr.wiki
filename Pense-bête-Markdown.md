# Pense-bête pour Markdown

Ce document montre quelques exemples de référence de la syntaxe Markdown, il devrait vous suffire pour commencer.
Consultez ce [guide pour bien commencer avec Markdown](http://blog.wax-o.com/2014/04/tutoriel-un-guide-pour-bien-commencer-avec-markdown/) si vous voulez en savoir plus.

En anglais, on se reportera à la [documentation originale de John Gruber](http://daringfireball.net/projects/markdown/) et à la page d'information sur l'extension à la syntaxe [Markdown façon GitHub(GFM en abrégé)](http://github.github.com/github-flavored-markdown/) mais qui n'est pas supportée partout.


### Table des matières
[Titres](#titres)
[Emphase](#emphasis)
[Listes](#listes)
[Liens](#liens)
[Images](#images)
[Code et coloration syntaxique](#code)
[Tableaux](#tableaux)
[Citations](#citations)
[HTML en ligne](#html)
[Séparateur horizontal](#separateur)
[Retours à la ligne](#retours)

<a name="titres"/>
## Titres

Facile, il suffit d'insérer un signe `#` par niveau de titre.

```markdown
# Titre de niveau 1
## Titre de niveau 2
### Titre de niveau 3
#### Titre de niveau 4
##### Titre de niveau 5
###### Titre de niveau 6
```

Le rendu est équivalent à l'utilisation des balises HTML `h1` à `h6` :

# Titre de niveau 1
## Titre de niveau 2
### Titre de niveau 3
#### Titre de niveau 4
##### Titre de niveau 5
###### Titre de niveau 6

<a name="emphase"/>
## Emphase

Rien de plus simple, il vous suffit d'entourer le texte à mettre en emphase avec des signes `*` ou `_` :

```
L'emphase simple ou italique, se fait à l'aide d’*asterisques* ou de _traits de soulignement_.

L'emphase forte ou mise en gras se fait à l'aide d’**astérisques** ou de __traits de soulignement__.

L'emphase combinée mélange les **astérisques et les _traits de soulignement_**.

Pour barrer du texte, on entoure le texte avec deux tildes ~~texte barré~~.
```

L'emphase simple ou italique, se fait à l'aide d’*asterisques* ou de _traits de soulignement_.

L'emphase forte ou mise en gras se fait à l'aide d’**astérisques** ou de __traits de soulignement__.

L'emphase combinée mélange les **astérisques et les _traits de soulignement_**.

Pour barrer du texte, on entoure le texte avec deux tildes ~~texte barré~~.


<a name="listes"/>
## Listes

(Dans cet exemple, les espaces de début et de fin sont matérialisés avec des points : ⋅)

```
1. Premier élément de liste ordonnée
2. Autre élément
⋅⋅* Sous-liste non ordonnée.
1. La valeur des chiffres n'a pas d'importance, c'est juste un nombre
⋅⋅1. Sous-liste ordonnée
4. Et encore un élément.

⋅⋅⋅Vous pouvez insérer des paragraphes correctement indentés dans des éléments de liste. Notez bien le saut de ligne au dessus et l'espace de début (il en faut au moins un, mais nous en utilisons trois ici pour en profiter pour aligner le texte brut en Markdown).

⋅⋅⋅Pour insérer un retour à la ligne sans créer de paragraphe, il faut insérer deux espaces de fin.⋅⋅
⋅⋅⋅Vous remarquez qu'il y a un retour à la ligne mais dans la même paragraphe.⋅⋅
⋅⋅⋅(Contrairement à la syntaxe GFM typique pour insérer un retour à la ligne qui ne demande pas d'insérer les deux espaces de fin.)

* Les listes non-ordonnées peuvent utiliser des astérisques
- des signes moins
+ des signes plus
. ou des points
```

1. Premier élément de liste ordonnée
2. Autre élément
⋅⋅* Sous-liste non ordonnée.
1. La valeur des chiffres n'a pas d'importance, c'est juste un nombre
⋅⋅1. Sous-liste ordonnée
4. Et encore un élément.

   Vous pouvez insérer des paragraphes correctement indentés dans des éléments de liste. Notez bien le saut de ligne au dessus et l'espace de début (il en faut au moins un, mais nous en utilisons trois ici pour en profiter pour aligner le texte brut en Markdown).

   Pour insérer un retour à la ligne sans créer de paragraphe, il faut insérer deux espaces de fin.
   Vous remarquez qu'il y a un retour à la ligne mais dans la même paragraphe.
   (Contrairement à la syntaxe GFM typique pour insérer un retour à la ligne qui ne demande pas d'insérer les deux espaces de fin.)

* Les listes non-ordonnées peuvent utiliser des astérisques
- des signes moins
+ des signes plus
. ou des points

<a name="liens"/>
## Liens

Il y a deux manières de créer des liens.

```markdown
[Je suis un lien de type en ligne](https://www.google.com)

[Je suis un lien avec un titre](https://www.google.com "Page d'accueil de Google")

[Je suis un lien de type référence][Texte de référence non sensible à la casse]

[Je suis une référence relative à un fichier](../blob/master/LICENSE)

[Vous pouvvez utiliser des chiffres pour définir des liens de type référence][1]

Ou bien ne rien mettre pour utiliser le texte même comme lien [Lier le texte même].

Les URLs et les URLs entre chevrons seront automatiquement transformées en liens.
http://www.example.com ou <http://www.example.com> et parfois
example.com.

Encore un peu de texte pour montrer que les liens de références peuvent se trouver plus bas.

[texte de référence non sensible à la casse]: https://www.mozilla.org
[1]: http://slashdot.org
[Lier le texte même]: http://www.reddit.com
```

[Je suis un lien](https://www.google.com)

[Je suis un lien avec un titre](https://www.google.com "Page d'accueil de Google")

[Je suis un lien de type référence][Texte de référence non sensible à la casse]

[Je suis une référence relative à un fichier](../blob/master/LICENSE)

[Vous pouvvez utiliser des chiffres pour définir des liens de type référence][1]

Ou bien ne rien mettre pour utiliser le texte même comme lien [Lier le texte même].

Les URLs et les URLs entre chevrons seront automatiquement transformées en liens.
http://www.example.com ou <http://www.example.com> et parfois
example.com.

Encore un peu de texte pour montrer que les liens de références peuvent se trouver plus bas.

[texte de référence non sensible à la casse]: https://www.mozilla.org
[1]: http://slashdot.org
[Lier le texte même]: http://www.reddit.com

<a name="images"/>
## Images

```markdown
Voici notre logo (le titre apparaît au survol de l'image):

au format lien en ligne:
![texte alternatif](https://avatars2.githubusercontent.com/u/17439288?v=3&s=200 "Texte 1 du titre du Logo")

au format référence:
![texte alternatif][logo]

[logo]: https://avatars2.githubusercontent.com/u/17439288?v=3&s=200 "Texte 2 du titre du Logo"
```

Voici notre logo (le titre apparaît au survol de l'image):

au format lien en ligne :
![texte alternatif](https://upload.wikimedia.org/wikipedia/commons/thumb/4/48/Markdown-mark.svg/208px-Markdown-mark.svg.png "Texte 1 du titre du Logo")

au format référence :
![texte alternatif][logo]

[logo]: https://upload.wikimedia.org/wikipedia/commons/thumb/4/48/Markdown-mark.svg/208px-Markdown-mark.svg.png "Texte 2 du titre du Logo"

<a name="code"/>
## Code et coloration syntaxique

Les extraits de code sont supportés nativement en Markdown mais la coloration syntaxique elle ne l'est pas. Toutefois beaucoup de moteurs de rendu (celui de Github et d'autres) offrent un support de la coloration syntaxique. Les langages supportés et les noms de langage à utiliser varient cependant d'un moteur à l'autre.

```markdown```markdown
Le `code` en ligne est entouré par des `apostrophes inversées`.
```

Le `code` en ligne est entouré par des `apostrophes inversées`.

Les extraits de code sont soit entourées par des lignes avec trois apostrophes inversées <code>```</code>, soit identés avec quatre espaces. Il est recommandé de délimiter les blocs de code -- ils sont plus facilement identifiables et permettent de spécifier le langage à utiiser pour la coloration syntaxique.

<pre lang="no-highlight"><code>```javascript
var s = "Coloration syntaxique en JavaScript";
alert(s);
```

```python
s = "Coloration syntaxique en Python"
print s
```

```
Pas de langage indiqué, coloration syntaxique par défaut.
Insérons néanmoins une &lt;b&gt;balise&lt;/b&gt;.
```
</code></pre>



```javascript
var s = "Coloration syntaxique en JavaScript";
alert(s);
```

```python
s = "Coloration syntaxique en Python"
print s
```

```
Pas de langage indiqué, coloration syntaxique par défaut.
Insérons néanmoins une <b>balise</b>.
```


<a name="tables"/>
## Tables

Les tableaux ne font pas partie de la spécification d'origine de Markdown, mais sont souvent supportés en GFM notamment. C'est un moyen simple d'ajouter des tableaux dans votre email en texte brut sans avoir recours à un copier-coller depuis une autre application.

```markdown
Les caractères `:` peuvent être utilisés pour aligner les colonnes.

| Les tableaux  | C'est            | Cool  |
| ------------- |:----------------:| -----:|
| 3e colonne est| alignée à droite | 1600€ |
| 2e colonne est| centrée          |   12€ |
| zebra stripes | are neat         |    1€ |

Vous devez utiliser au moins 3 tirets pour séparer chaque entête de tableau.
Les séparateurs verticaux `|` extérieurs sont facultatifs et il n'est pas
nécessaire d'aligner harmonieusement le texte brut en Markdown.
Vous pouvez utiliser des syntaxes Markdown dans les cellules de tableau.


Markdown | Moins | Joli
--- | --- | ---
*Toujours* | `affiché` | **correctement**
1 | 2 | 3
```

Les caractères `:` peuvent être utilisés pour aligner les colonnes.

| Les tableaux  | C'est            | Cool  |
| ------------- |:----------------:| -----:|
| 3e colonne est| alignée à droite | 1600€ |
| 2e colonne est| centrée          |   12€ |
| Les zébrures  | c'est classe     |    1€ |

Vous devez utiliser au moins 3 tirets pour séparer chaque entête de tableau.
Les séparateurs verticaux `|` extérieurs sont facultatifs et il n'est pas
nécessaire d'aligner harmonieusement le texte brut en Markdown.
Vous pouvez utiliser des syntaxes Markdown en ligne  dans les cellules de tableau.


Markdown | Moins | Joli
--- | --- | ---
*Toujours* | `affiché` | **correctement**
1 | 2 | 3

<a name="citations"/>
## Citations

```
> Les citations sont très pratiques dans les mails pour indiquer le texte auquel on répond.
> Cette ligne fait partie de la même citation.

Interruption de la citation.

> Ceci est une très longue ligne de texte qui sera affichée correctement lorsqu'elle reviendra à la ligne. Continuons d'écrire pour être sur que ce soit assez long pour que le texte revienne à la ligne pour tout le monde. Ha et vous pouvez *insérer* de la syntaxe **Markdown**  dans une citation.
```

> Les citations sont très pratiques dans les mails pour indiquer le texte auquel on répond.
> Cette ligne fait partie de la même citation.

Interruption de la citation.

> Ceci est une très longue ligne de texte qui sera affichée correctement lorsqu'elle reviendra à la ligne. Continuons d'écrire pour être sur que ce soit assez long pour que le texte revienne à la ligne pour tout le monde. Ha et vous pouvez *insérer* de la syntaxe **Markdown**  dans une citation.

<a name="html"/>
## Insertion de HTML

Vous pouvez aussi insérer du code HTML dans votre Markdown, et ça devrait plutôt bien marcher.

```html
<dl>
  <dt>Une liste de définition</dt>
  <dd>Est parfois utilisée.</dd>

  <dt>Du Markdown dans du HTML</dt>
  <dd>Cela *ne* marche **pas** bien. Utilisez des <em>balises</em> HTML.</dd>
</dl>
```

<dl>
  <dt>Une liste de définition</dt>
  <dd>Est parfois utilisée.</dd>

  <dt>Du Markdown dans du HTML</dt>
  <dd>Cela *ne* marche **pas** bien. Utilisez des <em>balises</em> HTML.</dd>
</dl>

<a name="separateur"/>
## Séparateur horizontal

```
Insérez trois occurences ou plus de ces caractères...

---

Tirets

******

Astérisques

___

Traits de soulignement
```

Insérez trois occurences ou plus de ces caractères...

---

Tirets

******

Astérisques

___

Traits de soulignement

<a name="retours"/>
## Retours à la ligne

Les comportements diffèrent selon que l'on insérer un ou plusieurs retours chariot. Voyons ce que ça change :

```
Voici une première ligne pour commencer.

Cette ligne est séparée de la précédente par deux retours à la ligne, ce sera donc un *paragraphe distinct*.

Cette ligne est également un paragraphe distinct, mais...
Cette ligne n'est séparée que par un seul retour à la ligne, c'est donc un retour à la ligne dans le *même paragraphe*.
```

Voici une première ligne pour commencer.

Cette ligne est séparée de la précédente par deux retours à la ligne, ce sera donc un *paragraphe distinct*.

Cette ligne est également un paragraphe distinct, mais...
Cette ligne n'est séparée que par un seul retour à la ligne, c'est donc un retour à la ligne dans le *même paragraphe*.

---

[Version originale de ce document en anglais](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
License: [CC-BY](https://creativecommons.org/licenses/by/3.0/)
