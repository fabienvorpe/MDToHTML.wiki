# MDtoHTML 
Guillaume Chacun, Fabien Vorpe & Noah Graells INF3dlm-a
Cours de Compilateur, 2018-2019
Rendu le 13.01.2019

# Introduction
L'objectif de ce projet est de réaliser un convertisseur de documents rédigés en Markdown en HTML. Les fonctionnalités principales sont les différents styles ainsi que les listes et les titres.

MDtoHTML peut également convertir des exemples de code et fournit des fonctionnalités spécifiques tel que la possibilité de créer des boucles et afficher des images.

# Description de l'implémentation
Ce chapitre détaille l'implémentation de MDtoHTML par la description des tokens et des règles de grammaire définis.

## Lexer
Le tableau ci-dessous présente les tokens décrits dans le fichier `lex.py`.

| Element            | Token                       | Regex                                      | Valeur retournée |
| ------------------ | --------------------------- | ------------------------------------------ | ---------------- |
| Titre              | `TITLE`                     | `"\#+[ ].+"`                               | Inchangée |
| Liste non-ordonnée | `UNORDERED_LIST_IDENTIFIER` | `"(- )"`                                   | Inchangée |
| Liste ordonnée     | `ORDERED_LIST_INDEX`        | `"\d+\."`                                  | Inchangée |
| Texte gras         | `BOLD_IDENTIFIER`           | `"\*\*"`                                   | Inchangée |
| Texte italic       | `ITALIC_IDENTIFIER`         | `"\*"`                                     | Inchangée |
| Texte tracé        | `CROSSED_IDENTIFIER`        | `"\~\~"`                                   | Inchangée |
| Texte souligné     | `UNDERLINED_IDENTIFIER`     | `"\_\_"`                                   | Inchangée |
| Code               | `CODE_SAMPLE`               | `"```[\s\S][^(```)]+```"`                  | Valeur sans les backticks |
| Fin de ligne       | `EOL`                       | `"\n"`                                     | Inchangée |
| Boucles            | `LOOP`                      | `"(!boucle!\[.+\])"`                       | Inchangée |
| Figures            | `FIGURE`                    | `"(!figure!\[.+\])"`                       | Inchangée |
| Texte simple       | `TEXT`                      | `"[^(\n)(\*\*)(\*)(\~\~)(\_\_)(\{)(\})]+"` | Inchangée |

## Parser
Ce chapitre détaille les règles de grammaire de MDtoHTML. Ces dernières sont spécifiées dans le fichier `parser.py` et utilisent les tokens détaillés dans le chapitre précédent.

### Programme
```
programme : statement 
    | statement programme
```
Un programme peut correspondre à un statement ou à un statement suivi d'un nouveau programme (base de yacc).

### Statement
```
statement : title
    | simple_text
    | unordered_list
    | ordered_list
    | code_sample
    | loop
    | loop EOL
    | figure
    | simple_eol
```
Statement peut correspondre à tous les différents éléments de notre langage, il redirige vers l'élément en question.

### Titre
```
title : TITLE 
    | TITLE EOL
```
Il s'agit de la grammaire permettant de consommer les titres. Le niveau du titre est déterminé par le nombre de `#` (6 au maximum). L'élément retourné est une balise `<h></h>` contenant le texte qui suivait les `#`.

### Texte simple
```
simple_text : simple_style
    | TEXT
    | special_character
```
Il s'agit d'une règle permettant d'englober tout ce qui est lié au texte : élément de style (bold, italic etc...), texte et charactères spéciaux.

### Texte complexe
```
complex_text : simple_text
    | complex_text complex_text
```
Cette règle permet de chainer différents éléments de simple_text`.

### Styles simples
```
simple_style : bold_text
    | italic_text
    | crossed_text
    | underlined_text
    | simple_style TEXT
```
`simple_style` englobe tous les différents éléments de style. Cela nous permet d'alléger la grammaire. Nous avons également introduit le fait qu'un `simple_style` peut être suivi par du texte. Cet ajout permet l'imbrication de différents éléments de style combinés à du texte par exemple ` **__gras-souligné__ gras** `.

### Style "gras"
```
bold_text : BOLD_IDENTIFIER simple_style BOLD_IDENTIFIER
    | BOLD_IDENTIFIER TEXT BOLD_IDENTIFIER
```
Cette règle introduit une récursion (`bold_text` venant lui-même d'un `simple_style`), afin de permettre l'imbriquage de style au sein d'un texte en gras. L'élément retourné est le code HTML définissant du texte en gras.

### Style "italique"
```
italic_text : ITALIC_IDENTIFIER simple_style ITALIC_IDENTIFIER
    | ITALIC_IDENTIFIER TEXT ITALIC_IDENTIFIER
```
Cette règle introduit une récursion (`italic_text` venant lui-même d'un `simple_style`), afin de permettre l'imbriquage de style au sein d'un texte en italique. L'élément retourné est le code HTML définissant du texte en italique.

### Style "tracé"
```
crossed_text : CROSSED_IDENTIFIER simple_style CROSSED_IDENTIFIER
    | CROSSED_IDENTIFIER TEXT CROSSED_IDENTIFIER
```
Cette règle introduit une récursion (`crossed_text` venant lui-même d'un `simple_style`), afin de permettre l'imbriquage de style au sein d'un texte en tracé. L'élément retourné est le code HTML définissant du texte tracé.

### Style "souligné"
```
underlined_text : UNDERLINED_IDENTIFIER simple_style UNDERLINED_IDENTIFIER
    | UNDERLINED_IDENTIFIER TEXT UNDERLINED_IDENTIFIER
```
Cette règle introduit une récursion (`underlined_text` venant lui-même d'un `simple_style`), afin de permettre l'imbriquage de style au sein d'un texte en souligné. L'élément retourné est le code HTML définissant du texte souligné.

### Liste non-ordonnée
```
unordered_list : UNORDERED_LIST_IDENTIFIER complex_text EOL unordered_list
    | UNORDERED_LIST_IDENTIFIER complex_text
    | UNORDERED_LIST_IDENTIFIER complex_text EOL
```
Cette règle permet la gestion des listes non-ordonnées (liste à puces). Ici encore, nous avons une récursion, qui nous permet de lire l'entier des lignes d'une liste non ordonnées dès la rencontre de la première ligne afin d'entourer chaque ligne d'une balise `<li> </li>` et d'encadrer l'entier de la liste dans une balise `<ul> </ul>`.

### Liste ordonnée
```
ordered_list : ORDERED_LIST_INDEX complex_text EOL ordered_list
    | ORDERED_LIST_INDEX complex_text 
    | ORDERED_LIST_INDEX complex_text EOL
```
Principe similaire à la liste non-ordonnée avec un identifiant différent.

### Échantillon de code
```
code_sample : CODE_SAMPLE 
    | CODE_SAMPLE EOL
```
Cette règle permet simplement de détecter un bloc de code. Les retours à la ligne et les tabulations à l'intérieur du code sont remplacés par leur balise équivalente en HTML. Le reste du contenu n'est pas interprété et est retourné tel quel entouré des balises HTML identifiant un échantillon de code.

### Boucle
```
loop : LOOP EOL '{' EOL loop_content '}' 
    | LOOP EOL '{' EOL loop_content EOL '}'
```
Cette règle décrit la structure d'une boucle valide. `loop_content` représente le contenu qui sera dupliqué par la boucle (règle décrite ci-dessous). La syntaxe pour l'utilisation des arguments de la boucle est la suivante : 
- `:index:` : l'indice de la boucle
- `:element:` : l'élément sur lequel itère la boucle
Les arguments de la boucle sont récupérés de la signature de la méthode. La ligne à répéter est interprétée et duppliquée. La concaténation de toutes ces lignes est retournée au format HTML.

### Contenu des boucles
```
loop_content : title
    | simple_text
    | unordered_list
```
Cette règle englobe tous les éléments pouvant être contenu dans une boucle.

### Images
```
figure : FIGURE 
    | FIGURE EOL
```
Cette règle gère les appels à la fonction figure. Le nom de l'image et sa légende sont récupérés de la signature de la méthode et ajoutés au code HTML retourné. L'image est copiée du dossier "resources" dans le dossier "generated".

### Caractères spéciaux
```
special_character : BOLD_IDENTIFIER
    | BOLD_IDENTIFIER simple_text
    | ITALIC_IDENTIFIER
    | ITALIC_IDENTIFIER simple_text
    | CROSSED_IDENTIFIER
    | CROSSED_IDENTIFIER simple_text
    | UNDERLINED_IDENTIFIER
    | UNDERLINED_IDENTIFIER simple_text
    | '{'
    | '{' simple_text
    | '}'
    | '}' simple_text
    | '_'
    | '_' simple_text
    | '~'
    | '~' simple_text
```
Cette règle permet de gérer les charactères dit "spéciaux" (qui sont utilisé comme identifiant pour d'autre fonctionnalité). Cette grammaire clarifie l'utilisation de ces charactères pour savoir s'ils doivent être interpretés comme identifiant ou s'il sont juste utilisé en tant que charactère au sein d'un texte. Un élément détecté comme étant un caractère spécial est retourné sans être interprété.

### Retours à la ligne
```
simple_eol : EOL
```
Cette règle permet d'identifier les retours à la ligne isolés et de retourner leur équivalent en HTML (la balise `<br/>`).

## Écriture du fichier HTML
L'écriture du résultat s'est fait depuis une class Python que nous avons développée. Cette dernière reçoit l'arbre généré par le parser et le parcourt. Pour chaque node, elle extrait sa valeur. Étant donné notre pré-traitement effectué dans la gestion des règles de grammaire, chaque noeud de l'arbre contient déjà son contenu traduit en HTML. La classe HTMLWriter n'a ainsi qu'à insérer le code dans un fichier HTML servant de "template".

# Problèmes rencontrés
## Récursivité dans les listes
La récursion dans les différentes règles de grammaire a constitué un challenge en tout point de ce projet. Le premier problème de ce type que nous avons rencontré et qui nous a fortmenent aidé à gérer les suivants a été la récursion dans les listes. En effet, lorsqu'on lit le premier élément d'une liste, on ne peut pas juste le traiter et continuer l'analyse en lisant ensuite un nouvel élément de type liste. Le problème provient du fait que les listes HTML sont contenues dans une balise englobante. Le problème était donc d'analyser l'ensemble des éléments d'une liste depuis le premier élément afin de savoir quand ouvrir et fermer la balise HTMl englobante. Nous avons résolu ce problème en utilisant la récursion, en préçisant qu'un élément de liste pouvait être suivis par un autre élément de type liste. De cette manière, si un élément de type liste est suivi d'un autre élément du même type, la règle de récursion s'applique. Dans ce cas, on peut le détecter et ne pas ajouter la balise fermante. Cette dernière ne sera ajoutée que lorsqu'un élément de liste simple sera trouvé (i.e. à la fin de la remontée du parcours récursif).

## Imbrication des styles
L'imbrication des styles a également nécessité l'utilisation de la récursion. Au début nous détections un style appliqué à un texte grâce à une regex dans l'analyse lexicale, nous avions donc accès au contenu uniquement sous la forme de texte. Cela ne nous permettait pas de détecter d'autres éléments de style à l'intérieur de ce dernier. Nous avons alors decidé de détecter uniquement les identifiants des éléments de style et d'analyser leur contenu lors de l'analyse syntaxique. Cela nous a permis d'ajouter de la récursion sur le contenu des éléments de style, ces derniers pouvant eux-même être un élément de style.

## Différents types de texte
Nous avons rencontré un problème avec les caractères spéciaux dans du texte. En effet, ces derniers étant utilisés comme identifiants pour certains éléments de notre language, il était compliqué de les inclure dans du texte brut. Pour résoudre ce problème nous avons donc créé un élément `special_character` pour englober tous les cas d'utilisation de ces caractères spéciaux et décider de la nature du cas en regardant si ce dernier était suivi de texte ou non. Cela permet également d'éviter les erreurs de grammaire dans le cas d'une balise de style mal formée et de simplement considérer les caractères spéciaux comme du texte brut.

# Résultats
Nous avons atteint l'entiéreté des fonctionnalités décrites dans notre cahier des charges et avons en plus implémenté les styles imbriqués. Notre convertisseur est fonctionnel et gère bien les éventuelles syntaxes invalides venants de l'utilisateur.

Le programme traite simplement les syntaxes provoquants une erreur comme du texte brut qu'il affiche (comme en Markdown).

## Fonctionnalités implémentées
### Eléments de base
Comme le montre les images ci-dessous, les éléments de base du Markdown tel que les titres, les styles de texte (gras, souligné, etc), les morceaux de code et les listes sont pris en compte par notre compilateur et mis en forme dans le fichier HTML final.
Les balises de styles peuvent même être imbriquées afin d'appliquer plusieurs styles à un même morceaux de texte.

#### Fichier en Markdown pas interprété
---
![](https://i.imgur.com/3FbOSNP.png)

---

#### Résultat en HTML
![](https://i.imgur.com/UBp5nYp.png)

### Eléments avancés
Nous avons égalemet implémenté des éléments avancés qui n'existent pas dans le Markdown classique. Ceux-ci sont les suivants :
* **Les boucles** : Elles prennent en argument une liste d'éléments et pour chacun d'eux appliquent le Markdown se trouvant entre les accolades. Il est possible d'utiliser les mots `:index:` et `:element:` dans le corps de la boucle qui seront alors remplacés dans le résultat final par l'index de l'élément et son contenu.
* **Les figures** : Elles permettent d'afficher et de mettre en forme une image avec sa légende (selon les normes HTML). Pour ce faire, elles prennent en argument un nom de fichier et une légende.

Voici un exemple de la syntaxe et du résultat des éléments avancés.

#### Fichier en Markdown pas interprété
---
![](https://i.imgur.com/rrGRond.png)

---

#### Résultat en HTML
![](https://i.imgur.com/qQJ140E.png)

## Améliorations possibles
### Shift/Reduce conflicts
Notre grammaire bien que fonctionnelle génère une centaine de Shift/Reduce conflits. Ces derniers résultent tous d'un problème de type "lookahead". Afin d'identifier la règle de grammaire avec laquelle réduire le "statement", le compilateur analyse les tokens un à un en observant la concaténation des tokens rencontrés jusqu'ici. Le compilateur observe également le token suivant ("ahead"). 

Nos conflits prviennent 
Nos conflits proviennent du fait qu'en "regardant" ce prochain élément, le compilateur peut réduire la suite à plusieurs règles de grammaire différentes, contenant ou non ce "look-ahead token". Ce dernier résout le problème par un "shift". Il agrandit ainsi sa "fenêtre de vue" et peut déterminer laquelle des règles est la plus appropriée.

Le shift effectué pour la résolution du conflit ne pose pas de problème et permet à notre compilateur de fonctionner. Ce n'est cependant pas une bonne pratique de garder des warnings dans un produit fini. Pour les résoudre, il serait certainement nécessaire de changer une partie importante de notre grammaire afin d'éviter toute ambiguïté au compilateur.

Ce grand nombre de conflit est causé par notre utilisation importante de la récursivité ainsi que de nos règles fortement couplées.

### Récursivité à gauche pour les styles imbriqués
Comme expliqué dans la section "problèmes rencontrés", l'imbrication de stlye nous a posé plusieurs problèmes, et il y en a un que nous n'avons pas réussi à résoudre : nous n'avons pas réussi à gérer la synthaxe suivante : `**gras __gras-souligné__**`. 

Nous avons réussi à faire fonctionner le cas où le texte se situe après l'élement de style imbriqué avec la règle `simple_style : simple_style TEXT`, mais nous avons rencontré une erreur en essayant d'appliquer la même logique avec le text avant l'élément de style imbriqué : `simple_style : TEXT simple_style`. Il semblerait qu'il s'agisse d'un problème lié à YACC qui n'accepte des récursion seulement dans un sens précis (gauche-droite ou droite-gauche) à cause de l'algorithme LALR. 

Nous n'avons pas trouvé de solution à ce problème, et cela reste donc une fonctionnalité qui pourrait être améliorée.

### Problème de la concaténation d'éléments
Dans le cas de la concaténation d'éléments (tokens ou règles de grammaire), l'espace est utilisé pour les séparer. Ce dernier ne se retrouve donc dans aucun des deux éléments et ne se retrouve pas quand le code HTML est créé. Nous l'avons donc ajouté "manuellement" à la concaténation. Cela implique que chaque élément de type différent mais collé et sur une même ligne se retrouve séparé par un espace lors du rendu final.

Par exemple : 
**~~GrasTracé~~Gras** devient **~~GrasTracé~~ Gras**. On remarque ici que le second mot "Gras" qui est censé être collé au texte précédent est séparé par un espace.

# Conclusion
Nous avons implémenté l'entièreté des fonctionnalités imaginées dans le cahier des charges. Nous aurions pu nous contenter de reprendre l'entier de la syntaxe Markdown, mais nous avons préféré en implémenter les parties importantes et travailler sur une amélioration de cette dernière avec des boucles et des fonctions. Le but de ce projet est donc atteint. De plus nous avons tout trois les sentiments que la bonne conduite de ce projet nous a aidé à améliorer nos compétences en compilation et que cela nous sera utile pour la suite de ce cours.
