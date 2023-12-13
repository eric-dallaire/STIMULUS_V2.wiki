## UN COMPOSANT, C'EST QUOI ?

[Lien de la vidéo sur les composants](https://youtu.be/5qkp7f6lB2M)

Un composant est une forme de contenu ajouter par le prof dans ses pages. Il y en a plusieurs sorte. La vidéo, l'image, le bloc de texte, la référence, l'exercice et le code. Chacun ayant son propre affichage et totalement modifiable par le professeur.

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/fa0fcd86-5c7d-44c4-b5f9-aa71c9df7983)

Le bouton de création de composant est un gros morceau de code que vous devriez observer avec grande attention. Il ouvre un formulaire sous forme de **pop-up**

Selon le type de composant ajouter, des champs supplémentaire s'ajouteront dans le formulaire.

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/d61d8e21-9f26-4f76-9143-4c3dcc12d38a)


Dans cet exemple, lorsque je sélectionne le composant video, je dois entrer un URL ainsi qu'une description.

```csharp 
@if (typeComposant == "Video")
{
    <RadzenRow AlignItems="AlignItems.Center">
        <RadzenColumn Size="12" SizeMD="4">
            <RadzenLabel Text="URL de la vidéo" />
        </RadzenColumn>
        <RadzenColumn Size="12" SizeMD="8">
            <RadzenTextBox @bind-Value="urlVideo" Style="width: 200px;" />
        </RadzenColumn>
    </RadzenRow>
    <RadzenRow AlignItems="AlignItems.Center">
        <RadzenColumn Size="12" SizeMD="4">
            <RadzenLabel Text="Description" />
        </RadzenColumn>
        <RadzenColumn Size="12" SizeMD="8">
            <RadzenTextBox @bind-Value="descriptionVideo" Style="width: 200px;" />
        </RadzenColumn>
    </RadzenRow>
}
```
Chaque composant possède son propre formulaire ajouté.

Lorsque le bouton créer est cliquer, la fonction AddComposant est appelé.

## AJOUTER UN COMPOSANT

```csharp 
 private async void AddComposant()
 {
     var allComposant = await ComposantService.GetAllById(await sessionStorage.GetItemAsync<int>("idPage"));
     var composants = allComposant.Data;

     if (typeComposant == "Code")
     {
         code.Titre = titreCode;
         code.Contenue = contenuCode;

         var codeNew = await CodeService.Create(code);
         var newCode = codeNew.Data;
         composant.Reference = newCode.CodeId;
     }
     if (typeComposant == "Exercice")
     {
         exercice.Solution = solutionExercice;

         var exerciceNew = await ExerciceService.Create(exercice);
         var newExercice = exerciceNew.Data;
         composant.Reference = newExercice.ExerciceId;
     }
     if (typeComposant == "Image")
     {
         image.url = urlImage;
         image.Description = descriptionImage;
         image.Largeur = 500;
         image.Longueur = 800;

         var imageNew = await ImageService.Create(image);
         var newImage = imageNew.Data;
         composant.Reference = newImage.ImageId;
     }
     if (typeComposant == "Reference")
     {
         reference.Url = urlReference;
         reference.Description = descriptionReference;

         var referenceNew = await ReferenceService.Create(reference);
         var newReference = referenceNew.Data;
         composant.Reference = newReference.ReferenceId;
     }
     if (typeComposant == "Texte")
     {
         texte.Contenue = contenuTexte;

         var texteNew = await TexteService.Create(texte);
         var newTexte = texteNew.Data;
         composant.Reference = newTexte.TexteFormaterId;
     }
     if (typeComposant == "Video")
     {
         video.Url = urlVideo;
         video.Description = descriptionVideo;
         video.Longueur = 800;
         video.Largeur = 500;

         var videoNew = await VideoService.Create(video);
         var newVideo = videoNew.Data;
         composant.Reference = newVideo.VideoId;
     }

     composant.PageId = await sessionStorage.GetItemAsync<int>("idPage"); ;

     if (composants == null)
     {
         composant.Ordre = 1;
     }
     else{
         composant.Ordre = composants.Count() + 1;
     }

     composant.Type = typeComposant;

     await ComposantService.Create(composant);
     var composantsRefresh = await ComposantService.GetAllById(await sessionStorage.GetItemAsync<int>("idPage"));
     listComposant = composantsRefresh.Data.ToList();
     StateHasChanged();
     await popup.CloseAsync();
 }
```
Cette fonction sert de switch pour filtrer quel type de composant est ajouté. 

On ajoute première un composant et on crée ensuite dans la bonne table de base de données, le bon type de composant. 

Dans notre exemple, nous aurions créer dans la BD un composant et une vidéo. 

Elle s'assure aussi de garder l'ordre des composants constant. Chaque nouveau composant ajouter s'ajoute après le précédent.

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/c64c724f-4969-4baf-a503-d7e6c888a748)

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/40bcb42f-6868-4182-afdc-97807cefc9bb)

On peut voir ici le composant vidéo affiché.

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/8fa7224b-f793-4add-a4a0-485ee55d1930)

## AFFICHER LES COMPOSANTS

Voyons voir comment les composants sont affichés.

```csharp 
@foreach (var composant in listComposant.OrderBy(c => c.Ordre))
{
    <div style="margin: 0 auto; width: 100%;max-width: 1200px; padding: 10px; text-align: center; box-sizing: content-box;">
        <!-- Conteneur du bouton -->
        <div style="text-align: right; margin-bottom: 10px;">
            <div style="text-align: center;">
                <!-- Bouton pour la flèche vers le haut -->
                <RadzenButton Style="position: relative; margin-bottom: -20px;" Icon="arrow_upward" Click="@(args => ChangeComposantOrdreUp(composant.ComposantId))" />
                <!-- Bouton pour la flèche vers le bas -->
                <RadzenButton Icon="arrow_downward" Click="@(args => ChangeComposantOrdreDown(composant.ComposantId))" />
                <RadzenButton ButtonStyle="ButtonStyle.Danger" Style="height:35px;" Icon="delete" Variant="Variant.Flat" Shade="Shade.Lighter" Size="ButtonSize.Medium" class="my-1 ms-1" Click="@(args => DeleteComposant(composant.ComposantId))" />
            </div>
        </div>

        <!-- Conteneur du composant spécifique -->
        <div style="text-align: center;">
            @if (composant.Type == "Code")
            {
                <CodeComponent Reference="composant.Reference" />
            }
            @if (composant.Type == "Exercice")
            {
                <ExerciceComponent Reference="composant.Reference" />
            }
            @if (composant.Type == "Image")
            {
                <ImageComponent Reference="composant.Reference" />
            }
            @if (composant.Type == "Reference")
            {
                <ReferenceComponent Reference="composant.Reference" />
            }
            @if (composant.Type == "Texte")
            {
                <TextComponent Reference="composant.Reference" />
            }
            @if (composant.Type == "Video")
            {
                <VideoComponent Reference="composant.Reference" />
            }
        </div>
    </div>
}
```
Nous bouclons sur une liste des composants dont la page est en session, ce qui nous assure de toujours afficher seulement les composants de la page où on regarde.

Pour chacun des composants sont ajouter 3 boutons sur le haut spécialement pour le prof. Ses boutons sert à changer l'ordre du composant et à le supprimer.

Pour chaque composant créer, on vérifie son type et on lui passe un paramètre spécial nommé _Reference_ qui se trouve dans chaque composant.

Le champ _Reference_ est crucial pour l'affichage des composants. C'est une "Foreign Key" universelle si on veut. Elle contient l'ID du bon type de composant dans sa table.

Dans notre exemple plus haut, l'ID de Reference du composant est 1 et fait référence à VideoId dans la table video qui est de 1. Grâce à type dans la table composant nous savons dans quel table chercher.

Par exemple, je suis un composant dont mon type est image et dont mon id est 5. Je vais donc aller dans la table image grâce au type et aller chercher l'ImageId est de 5 grâce à la référence pour afficher **LA** bonne image. C'est important de comprendre ce concept car c'est là-dessus que tout est géré.



Ici grâce au paramètre Reference que l'on donne au composant VideoComponent nous allons chercher la bonne vidéo.

```csharp 
@code {
    [Parameter] 
    public int Reference { get; set; }

    public Video video { get; set; }

    protected async override Task OnInitializedAsync()
    {
        var Video = await VideoService.Get(Reference);
        video = Video.Data;

        await base.OnInitializedAsync();
        await TransformerVideoEmbed();
        StateHasChanged();
    }
```

## SUPPRIMER UN COMPOSANT

Lors de la suppression d'un composant, de la même manière que les pages, nous allons les réordonné pour garder la continuité.

```csharp 
 private async void DeleteComposant(int id)
 {
     var ordreComposant = await ComposantService.Get(id);
     var composantDelete = ordreComposant.Data;

     var allComposant = await ComposantService.GetAllById(await sessionStorage.GetItemAsync<int>("idPage"));
     var composants = allComposant.Data;

     var result = await DialogService.Confirm("Êtes-vous sûr de vouloir supprimer ce composant?", "Supprimer");

     if (result.HasValue && result.Value)
     {
         foreach (var reOrdered in composants)
         {
             if (composantDelete.Ordre < reOrdered.Ordre)
             {
                 reOrdered.Ordre = reOrdered.Ordre - 1;
                 await ComposantService.Update(reOrdered.ComposantId, reOrdered);
             }
         }
         await ComposantService.Delete(id);

         var composantsRefresh = await ComposantService.GetAllById(await sessionStorage.GetItemAsync<int>("idPage"));
         listComposant = composantsRefresh.Data.ToList();
         StateHasChanged();
     }
     else
     {
         NavigationManager.NavigateTo("/ModifierPages");
     }

 }
```
## CHANGER L'ORDRE DES COMPOSANTS

Ceci est une fonction qui serait bien d'être implanter pour les pages également. Vous pouvez donc vous basez sur ses fonctions pour les réaliser.

Lors du clique sur la flèche du haut, l'ordre du composant sera échanger avec celui du dessus. Si j'échange le composant #2 et #3, le #3 deviendra #2 et vice-versa. Elle met ensuite la base de données à jour.

```csharp 
    private async void ChangeComposantOrdreUp(int id)
{
    // 1. Obtenir le composant que vous souhaitez déplacer vers le haut
    var composantChange = (await ComposantService.Get(id)).Data;

    // 2. Obtenir tous les composants associés à la même page
    var composants = (await ComposantService.GetAllById(await sessionStorage.GetItemAsync<int>("idPage"))).Data;

    // 3. Trouver le composant actuellement à l'ordre désiré
    var composantAChangerPlaceAvec = composants.FirstOrDefault(c => c.Ordre == composantChange.Ordre - 1);

    if (composantAChangerPlaceAvec != null)
    {
        // 4. Échanger les ordres des deux composants
        int tempOrdre = composantChange.Ordre;
        composantChange.Ordre = composantAChangerPlaceAvec.Ordre;
        composantAChangerPlaceAvec.Ordre = tempOrdre;

        // 5. Mettre à jour les composants modifiés dans la base de données
        await ComposantService.Update(id, composantChange);
        await ComposantService.Update(composantAChangerPlaceAvec.ComposantId, composantAChangerPlaceAvec);
    }
    else
    {
        // Si aucun composant n'est actuellement à l'ordre désiré,
        // vous pouvez ajuster la logique pour permettre l'échange
        composantAChangerPlaceAvec = composants.FirstOrDefault(c => c.Ordre == composantChange.Ordre + 1);

        if (composantAChangerPlaceAvec != null)
        {
            // 6. Garder le même endroit
            int tempOrdre = composantChange.Ordre;

            // 7. Mettre à jour les composants modifiés dans la base de données
            await ComposantService.Update(id, composantChange);
            await ComposantService.Update(composantAChangerPlaceAvec.ComposantId, composantAChangerPlaceAvec);
        }
    }

    // 8. Rafraîchir la page
    listComposant = new();
    StateHasChanged(); //Fait un flash rapide mais pas trop le choix, fonctionne pas sans
    var allComposant = await ComposantService.GetAllById(await sessionStorage.GetItemAsync<int>("idPage"));
    listComposant = allComposant.Data.ToList();
    StateHasChanged();
}
```
Elle gère aussi si elle est tout en haut de l'ordre où tout en bas, elle reste inchangé. Ce principe est le même pour la flèche du bas.

2023 - écrit par Marc-Antoine Bouchard