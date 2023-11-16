Monaco Editor sert a quoi dans le projet? Il permet de mettre de la couleur dans les exercices Python

Voici comment Louis à mis en place Monaco dans le projet:

installé le NuGet

ajouté les 3 lignes de scripts suivantes dans StimulusFrontEnd/Pages/_Hosts.cshtml :

* `<script src="_content/BlazorMonaco/jsInterop.js"></script>`
* `<script src="_content/BlazorMonaco/lib/monaco-editor/min/vs/loader.js"></script>`
* `<script src="_content/BlazorMonaco/lib/monaco-editor/min/vs/editor/editor.main.js"></script>`op.js"></script>`
* `<script src="_content/BlazorMonaco/lib/monaco-editor/min/vs/loader.js"></script>`
* `<script src="_content/BlazorMonaco/lib/monaco-editor/min/vs/editor/editor.main.js"></script>`

ajouté les 3 usings suivants dans `StimulusFrontEnd/Components/TheorieComponents/Exercice` :

* `@using BlazorMonaco`
* `@using BlazorMonaco.Editor`
* `@using BlazorMonaco.Languages`

ensuite ajouté la balise suivante :

`<StandaloneCodeEditor Id="monaco" ConstructionOptions="EditorConstructionOptions" @ref="_editor" />`

Puis dans la section code, ajouté un `StandaloneEditorConstructionOptions EditorConstructionOptions` afin de paramétrer légèrement l'éditeur

Voici le dépôt Git que j'ai utilisé afin d'intégrer Monaco Editor dans le projet :  [LINK](https://github.com/serdarciplak/BlazorMonaco)
