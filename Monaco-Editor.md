# Description 

**Monaco Editor** - Quelle est sa fonction dans le projet ? Il permet d'ajouter de la coloration syntaxique aux exercices Python.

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

### Paramétrer l'éditeur de code

Mais il faut aussi initialiser les paramètres de l'éditeur de code. 

Voici quelques exemple de ce qui peut être paramétrés :
* Les couches automatiques ;
* Le langages supporté par l'éditeur ;
* Le thème (Sombre ou Clair)

Voici un exemple de paramétrage de Monaco (Il faut mettre cette dernière dans le @code de votre composant Blazor) :

```cs 
private StandaloneEditorConstructionOptions EditorConstructionOptions(StandaloneCodeEditor editor)
    {
        return new StandaloneEditorConstructionOptions
            {
                AutomaticLayout = true,
                Language = "python",
                Theme = "vs-dark",
                Value = texteDefaut
            };
    }
```