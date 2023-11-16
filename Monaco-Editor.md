# Description 

Monaco Editor sert a quoi dans le projet? Il permet de mettre de la couleur dans les exercices Python

# installé le NuGet

ajouté les 3 lignes de scripts suivantes dans StimulusFrontEnd/Pages/_Hosts.cshtml :

* `<script src="_content/BlazorMonaco/jsInterop.js"></script>`
* `<script src="_content/BlazorMonaco/lib/monaco-editor/min/vs/loader.js"></script>`
* `<script src="_content/BlazorMonaco/lib/monaco-editor/min/vs/editor/editor.main.js"></script>`op.js"></script>`
* `<script src="_content/BlazorMonaco/lib/monaco-editor/min/vs/loader.js"></script>`
* `<script src="_content/BlazorMonaco/lib/monaco-editor/min/vs/editor/editor.main.js"></script>`

# Intégrer dans un composant Blazor 

ajouté les 3 usings suivants dans `StimulusFrontEnd/Components/TheorieComponents/Exercice` :

* `@using BlazorMonaco`
* `@using BlazorMonaco.Editor`
* `@using BlazorMonaco.Languages`

## Comment faire fonctionner Monaco ?

Monaco possède la balise `<StandaloneCodeEditor/>`

Voici un exemple d'utilisation de cette balise :
`<StandaloneCodeEditor Id="monaco" ConstructionOptions="EditorConstructionOptions" @ref="_editor" />`

Cette dernière va permettre d'initialiser une boite de texte servant à y mettre du code.

Mais il faut aussi initialiser les paramètres de l'éditeur de code. 



Voici le dépôt Git que j'ai utilisé afin d'intégrer Monaco Editor dans le projet :  [LINK](https://github.com/serdarciplak/BlazorMonaco)
