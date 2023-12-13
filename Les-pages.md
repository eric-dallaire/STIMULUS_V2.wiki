## CRÉATION DES PAGES

[Voir la vidéo explicative des pages](https://www.youtube.com/watch?v=1XirVI5pdVI&ab_channel=Dahakar)

Seul un professeur peux ajouter/supprimer et modifier des pages.

Le professeur peut gérer sa gestion des pages depuis le graphe dans la vue nommé "GESTION DE PAGES".

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/5e72f045-9d0a-4268-883b-13919ad8f6b6)

Sur le noeud, il y a deux boutons :

le + permet d'ajouter une page vierge à un noeud tandis que le livre permet d'aller les modifier mais nous y reviendront.

## L'AFFICHAGE DES PAGES **DANS LE GRAPHE**

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/30d45bcb-be3a-48d3-a65f-e3a2c211697f)

En cliquant sur le +, le professeur peut créer des pages vierges, qui seront afficher lorsqu'on clique sur le noeud.
Voyons voir le code ..
```csharp 
@if (GetModeDeVue() == 1)
{
    <NavLink @onclick="ViewPageTemplate">
        <circle r="@Node.Rayon" class="cercle" style="fill:@Couleur" />
        @if (Node.Type == NoeudType.CONTENU)
        {
            <foreignObject x="@((-Node.Rayon) )" y="@((Node.Rayon)/2 )" width="20" height="20">
                <span title="Aller vers l'édition" class="oi oi-book" id="reLink" @onclick="GoToEdit"></span>
            </foreignObject>
            <foreignObject x="@(Node.Rayon/2 )" y="@(Node.Rayon/2 )" width="20" height="20">
            <span title="Ajouter une nouvelle page à @Node.Nom" id="addNoeud" class="oi oi-plus" aria-hidden="true" @onclick="@(args => AjoutPage(Node.NoeudId))"></span>
            </foreignObject>
        }
        <text @onmouseover=@(e => OnMouseHover()) @onmouseout=@(e => OnMouseLeave()) class="textLink" text-anchor="middle" alignment-baseline="central">@Node.Nom</text>
    </NavLink>
    if (viewPage)
    {
        int offsetX = 0;
        int offsetY = 0;

        @foreach (var pageAffichage in listePage.OrderBy(c => c.Ordre))
        {
            <rect x="@(Node.Rayon * 2 - Node.Rayon / 2 - 10 + offsetX)" y="@(-180 + Node.Rayon / 2 + offsetY)" width="85" height="105" style="fill: rgba(255,255,255,255); stroke: black; stroke-width: 2;" />
            <foreignObject x="@(Node.Rayon * 2 - Node.Rayon / 2 - 10 + offsetX + 80)" y="@(-180 + Node.Rayon / 2 + offsetY - 12)" width="20" height="20">
                <span id="deleteNoeud" title="Supprimer la page @pageAffichage.Ordre" class="oi oi-circle-x" aria-hidden="true" @onclick="@(e => SupprimerPage(pageAffichage.PageId))"></span>
            </foreignObject>
            <foreignObject x="@(Node.Rayon * 2 - Node.Rayon / 2 - 10 + offsetX - 15)" y="@(-180 + Node.Rayon / 2 + offsetY + 87)" width="20" height="20">
                <span id="AssocierPage" title="Changer la page @pageAffichage.Ordre de noeud" class="oi oi-action-undo" aria-hidden="true" @onclick="@(e => ReLinkPage(pageAffichage))"></span>
            </foreignObject>
            <foreignObject @onclick="@(e => GoToEditForPage(pageAffichage.PageId))" x="@(Node.Rayon * 2 - Node.Rayon / 2 - 10 + offsetX)" y="@(-180 + Node.Rayon / 2 + offsetY)" width="70" height="110" style="padding:5px;">
                <span>#@pageAffichage.Ordre</span>
            </foreignObject>

            offsetX += 30;
            offsetY += 30;
        }
    }
}
```
Ce code permet d'afficher les icones de page sur le noeud lorsque le ModeDeVue est de 1 donc, sur le mode de vue de gestion de pages.






```csharp 
<NavLink @onclick="ViewPageTemplate">
    <circle r="@Node.Rayon" class="cercle" style="fill:@Couleur" />
    @if (Node.Type == NoeudType.CONTENU)
    {
        <foreignObject x="@((-Node.Rayon) )" y="@((Node.Rayon)/2 )" width="20" height="20">
            <span title="Aller vers l'édition" class="oi oi-book" id="reLink" @onclick="GoToEdit"></span>
        </foreignObject>
        <foreignObject x="@(Node.Rayon/2 )" y="@(Node.Rayon/2 )" width="20" height="20">
        <span title="Ajouter une nouvelle page à @Node.Nom" id="addNoeud" class="oi oi-plus" aria-hidden="true" @onclick="@(args => AjoutPage(Node.NoeudId))"></span>
        </foreignObject>
    }
    <text @onmouseover=@(e => OnMouseHover()) @onmouseout=@(e => OnMouseLeave()) class="textLink" text-anchor="middle" alignment-baseline="central">@Node.Nom</text>
</NavLink>
```

Cette partie de code s'occupe d'afficher les deux boutons sur les nœuds où leur position est calculé depuis le rayon du nœud. Le `@onclick="ViewPageTemplate"` lui, permet d'affiche les icônes de page seulement lorsque le noeud est cliqué.





```csharp 
@foreach (var pageAffichage in listePage.OrderBy(c => c.Ordre))
{
    <rect x="@(Node.Rayon * 2 - Node.Rayon / 2 - 10 + offsetX)" y="@(-180 + Node.Rayon / 2 + offsetY)" width="85" height="105" style="fill: rgba(255,255,255,255); stroke: black; stroke-width: 2;" />
    <foreignObject x="@(Node.Rayon * 2 - Node.Rayon / 2 - 10 + offsetX + 80)" y="@(-180 + Node.Rayon / 2 + offsetY - 12)" width="20" height="20">
        <span id="deleteNoeud" title="Supprimer la page @pageAffichage.Ordre" class="oi oi-circle-x" aria-hidden="true" @onclick="@(e => SupprimerPage(pageAffichage.PageId))"></span>
    </foreignObject>
    <foreignObject x="@(Node.Rayon * 2 - Node.Rayon / 2 - 10 + offsetX - 15)" y="@(-180 + Node.Rayon / 2 + offsetY + 87)" width="20" height="20">
        <span id="AssocierPage" title="Changer la page @pageAffichage.Ordre de noeud" class="oi oi-action-undo" aria-hidden="true" @onclick="@(e => ReLinkPage(pageAffichage))"></span>
    </foreignObject>
    <foreignObject @onclick="@(e => GoToEditForPage(pageAffichage.PageId))" x="@(Node.Rayon * 2 - Node.Rayon / 2 - 10 + offsetX)" y="@(-180 + Node.Rayon / 2 + offsetY)" width="70" height="110" style="padding:5px;">
        <span>#@pageAffichage.Ordre</span>
    </foreignObject>

    offsetX += 30;
    offsetY += 30;
}
```

Ce code peut faire peur, mais cette boucle affiche, pour chaque page dans la liste listePage, l'icône de la page, avec ses boutons : supprimer et relink. Elle affiche également l'ordre de la page.

```csharp 
        var pageNoeud = await PageService.GetAllFromNoeud(Node.NoeudId);
        var affichPage = pageNoeud.Data;
        nouveauNoeud.Rayon = 40;
        listePage.AddRange(affichPage);
        StateHasChanged();
```
Permet d'aller chercher toutes les pages du nœuds pour remplir la liste.

## LA CRÉATION D'UNE PAGE **DANS LE GRAPHE**

Lorsque qu'un le bouton + sera appuyer, une page se créera directement en ordre.
```csharp 
private async Task AjoutPage(int id)
{
    // Récupère toutes les pages du nœud avant l'ajout
    var pageNoeudBefore = await PageService.GetAllFromNoeud(id);
    var createBefore = pageNoeudBefore.Data;



    // Initialise une nouvelle page
    newPage.NoeudId = id;
    newPage.ImportanceId = 1;

    if (createBefore != null)
    {
        // Si des pages existent déjà, organise la valeur de la propriété Ordre de manière séquentielle
        newPage.Ordre = createBefore.Count() + 1;
    }
    else
    {
        // Si aucune page n'existe, initialise la valeur de la propriété Ordre à 1
        newPage.Ordre = 1;
    }

    // Crée la nouvelle page
    var nouvPage = await PageService.Create(newPage);
    var nouvellePage = nouvPage.Data;
    await sessionStorage.SetItemAsync<int>("idPage", nouvellePage.PageId);
    // Récupère toutes les pages du nœud après l'ajout
    var pageNoeudAfter = await PageService.GetAllFromNoeud(id);
    var affichPage = pageNoeudAfter.Data.ToList();

    // Trie les pages en fonction de la propriété Ordre
    affichPage = affichPage.OrderBy(p => p.Ordre).ToList();

    // Met à jour les valeurs de la propriété Ordre de manière séquentielle
    for (int i = 0; i < affichPage.Count(); i++)
    {
        affichPage[i].Ordre = i + 1;
        PageService.Update(affichPage[i].PageId, affichPage[i]);
    }
    
    // Met à jour la liste des pages
    listePage.Clear();
    listePage.AddRange(affichPage);

    // Active l'affichage des pages
    viewPage = true;

    // Met à jour l'affichage
    StateHasChanged();
}
```

Ce code permet de gérer si il y déjà une page sur le noeud, si oui, elle créera un e page d'ordre 1. Dans le cas contraire elle suivra l'ordre. Elle créera ensuite la page avec ses valeurs comme son _NoeudId_ et son _Importance_. 

À noter : L'ID de cette nouvelle page sera garder en session pour pouvoir ajouter une page par défaut lors de l'édition des pages d'un noeud où il n'y a pas de page, nous allons y revenir.

L'ordre est réarranger à chaque fois pour que les pages soit toujours en ordre.



## LA SUPPRESSION D'UNE PAGE **DANS LE GRAPHE**

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/cbe25be1-7193-41aa-9197-f70634ff7ce6)

Lorsque le professeur souhaite supprimer une page avec le x rouge en haut de l'icône de page, un composant radzen de confirmation apparait, affichant le nombre de composant dans cette page.

```csharp 
private async void SupprimerPage(int id)
{
    var allComposant = await ComposantService.GetAllById(id);
    var composants = allComposant.Data;

    var result = await DialogService.Confirm("Êtes-vous sûr de vouloir supprimer cette page ? elle contient : "+ composants.Count()+ " composants", "Supprimer");

    if (result.HasValue && result.Value)
    {
        //Delete tous les composants

        foreach (var deleteComposant in composants)
        {
            await ComposantService.Delete(deleteComposant.ComposantId);
        }

        //ReOrderPage
        var AllPage = await PageService.Get(id);
        var livePage = AllPage.Data;

        foreach (var reOrdered in listePage)
        {
            if (livePage.Ordre < reOrdered.Ordre)
            {
                reOrdered.Ordre = reOrdered.Ordre - 1;
                await PageService.Update(reOrdered.PageId, reOrdered);
            }
        }

        await PageService.Delete(id);
        listePage.Clear();
        var pageNoeud = await PageService.GetAllFromNoeud(Node.NoeudId);
        var affichPage = pageNoeud.Data.ToList();
        listePage.AddRange(affichPage);
        StateHasChanged();
    }
    else
    {
        
    }
}
```

Le fonction commence par supprimer tous les composants de la page et va ensuite ré-ordonner les pages. Si il y a actuellement 8 pages sur le noeud (où son id est un paramètre de cette fonction) et que le professeur souhaite supprimé la page 3, toutes les pages qui on un ordre **SUPÉRIEUR** à 3 aurons une nouvelle valeur étant leur ordre actuelle - 1.


```csharp 
foreach (var reOrdered in listePage)
{
    if (livePage.Ordre < reOrdered.Ordre)
    {
        reOrdered.Ordre = reOrdered.Ordre - 1;
        await PageService.Update(reOrdered.PageId, reOrdered);
    }
}
```
C'est ce que fait ce morceaux de code précisément.

La page sera ensuite supprimé et la liste, réinitialisé.


## CHANGER UNE PAGE DE NOEUD

```csharp 
                <foreignObject x="@(Node.Rayon * 2 - Node.Rayon / 2 - 10 + offsetX - 15)" y="@(-180 + Node.Rayon / 2 + offsetY + 87)" width="20" height="20">
                    <span id="AssocierPage" title="Changer la page @pageAffichage.Ordre de noeud" class="oi oi-action-undo" aria-hidden="true" @onclick="@(e => ReLinkPage(pageAffichage))"></span>
                </foreignObject>
```

Nous allons revenir sur ce bouton, qui s'occupe de changer la page de noeud. Lorsque l'utilisateur clique sur la flèche, la page devient en "recherche"

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/df349175-a3a5-425e-8dd8-0423bde67feb)


Dans cet exemple, nous allons déplacer la page 4 du noeud Contenu2 vers la noeud Contenu qui ne contient pas de page. Lorsque le bouton est cliquer, un delegate nommé ReLinkPage est appelé. Ce delegate se situe dans GraphProf et est attribué à un noeud


```csharp 
NoeudsProf 
                        UpdateGraphe="UpdateGraphe" 
                        GetModeDeVue="GetModeDeVue" 
                        RelinkBindNode="RelinkBindNode" 
                        ReLinkNoeud="ReLinkNoeud"
                        Node="@noeud" 
                        Nodes="@Nodes" SaveChangeNoeud="SaveChange" 
                        AjoutNouveauNoeud="AjoutNouveauNoeud" 
                        SupprNoeud="SupprimerNoeud"
                        ReLinkBindPage="ReLinkBindPage"
                        ReLinkPage="ReLinkPage"/>   <---------------------------------------
```

Lorsque ce delegate est appelé, il active une fonction qui prend la page cliquer en paramètre

```csharp 
 private void ReLinkPage(Page page)
 {
     Console.WriteLine($"Page {page.PageId} a besoin d'un parent");
     pageRechercheNoeud = page;
     enRecherchePage = true;
 }
```

Cette page est mise dans une nouvelle variable et la variable bool enRecherchePage est activé.

Lors de mon prochain clique sur un noeud, la page sélectionné obtiendra un nouveau _NoeudId_ vers le nouveau noeud. Ce qui appel un nouveau delegate.


```csharp 
private async Task<bool> ReLinkBindPage(Noeud noeud)
{
    if (enRecherchePage)
    {
        Console.WriteLine($"Changement de page sur : {noeud.Nom}");

        // Récupère toutes les pages du nœud avant le relink
        var pageNoeudBefore = await PageService.GetAllFromNoeud(noeud.NoeudId);
        var pagesBefore = pageNoeudBefore.Data;
        // Initialise les propriétés de la page de recherche du nœud
        pageRechercheNoeud.NoeudId = noeud.NoeudId;
        if (pagesBefore != null && pagesBefore.Any())
        {
            pageRechercheNoeud.Ordre = pagesBefore.Last().Ordre + 1;
        }
        else
        {
            pageRechercheNoeud.Ordre = 1;
        }

        // Enregistre les changements
        SaveChange(pageRechercheNoeud);
        // Récupère toutes les pages du nœud après le relink
        var pageNoeudAfter = await PageService.GetAllFromNoeud(noeud.NoeudId);
        var pagesAfter = pageNoeudAfter.Data.ToList();
        // Trie les pages en fonction de la propriété Ordre
        pagesAfter = pagesAfter.OrderBy(p => p.Ordre).ToList();
        // Met à jour les valeurs de la propriété Ordre de manière séquentielle
        for (int i = 0; i < pagesAfter.Count(); i++)
        {
            pagesAfter[i].Ordre = i + 1;
            SaveChange(pagesAfter[i]);
        };
        // Met à jour l'affichage
        StateHasChanged();
        enRecherchePage = false;
        return true;
    }
    return false;
}
```
Ce delegate lui, prend le noeud cliquer en paramètre et lui assigne la nouvelle page. Cette fonction s'assure surtout de garder l'ordre des pages des 2 noeuds cliquer initialement. Finalement, elle remet en enRecherchePage à false.


![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/931cbe39-996d-4868-832c-6563c75014a9)

Dans notre exemple voici le résulats. La page #4 du noeud Contenu2 est donc devenu la page #1 du noeud Contenu !


## ALLER VERS L'ÉDITION

Pour le prof, il y a deux manière d'aller sur l'édition d'une page, la première est le bouton créer à cet effet.

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/db7ac226-ddac-4daf-bea7-8fc0e62b557f)

Lors du clique, un fonction est appelé nommé GoToEdit.

```csharp 
 private async Task GoToEdit()
 {
     await sessionStorage.SetItemAsync<int>("idNoeud", Node.NoeudId);

     if (listePage.Count() == 0)
     {
         await AjoutPage(await sessionStorage.GetItemAsync<int>("idNoeud"));
     }
     else
     {
         var firstPage = listePage.FirstOrDefault();
         await sessionStorage.SetItemAsync<int>("idPage", firstPage.PageId);
     }
     NavigationManager.NavigateTo("/ModifierPages");
 }
```

Cette fonction fait 2 choses : Elle vérifie déjà si une page existe sur le noeud grâce à listePage. Si jamais ce n'est pas le cas elle appelle AjoutPage qui ajoute une page de base.

`await sessionStorage.SetItemAsync<int>("idPage", nouvellePage.PageId);`

NB : La mise en session dans AjoutPage ci-haut ne sert qu'à cet effet. Si jamais cette ligne est retiré, l'application ne trouvera pas de page à chargée et plantera.

Si jamais il y a une ou plusieurs pages existantes, l'application mettera en session la première page de la liste donc, celle dont l'ordre est 1 !

Finalement, elle vous envoyera sur /ModifierPages qui est le page d'édition.




La deuxième manière est de cliquer directement sur une page depuis le noeud.

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/44612cbd-5203-4212-abc6-f8a18df6cf71)

Dans cet exemple, je veux me rendre directement par la page 3, je clique sur l'icône de page et l'application mettra en session cette page.
Voici la fonction :

```csharp 
private async void GotToEditForPage(int id)
{
    var getPage = await PageService.Get(id);
    var pageNoeud = getPage.Data;

    await sessionStorage.SetItemAsync<int>("idPage", id);
    await sessionStorage.SetItemAsync<int>("idNoeud", (int)pageNoeud.NoeudId);
    NavigationManager.NavigateTo("/ModifierPages");
}
```
Elle met également le noeud en session pour l'affichage.


Voici ce que ça donne :

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/42b83fd2-236d-4837-9378-cac341a012e7)

## LA PAGE D'ÉDITION

La page d'édition (EditPages) permet à l'utilisateur de faire presque tout ce qu'il pouvait faire sur le graphe, en plus de pouvoir ajouter du contenu à ses pages.

Le bouton **SUPPRIMER** fait exactement la même chose que celle sur le graphe et celle pour ajouter une page dans la barre de navigation des pages (à droite) également.

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/7dd268d0-2e02-47ab-a180-e59e62748dfe)

Lors de l'édition, le professeur peut voir sur quel noeud est la page et le numéro de page qui correspond à son ordre.

Ses informations s'affiche grâce aux données dans la session vu précédemment.

Les boutons page suivante et précédente sont assez simple, ils mettent en session la page suivante ou précédent dans **l'ordre** des pages du composants

```csharp 
private async void NextPage()
{
    var currentPageId = await sessionStorage.GetItemAsync<int>("idPage");
    var pageNoeud = await PageService.GetAllFromNoeud(await sessionStorage.GetItemAsync<int>("idNoeud"));
    var affichPage = pageNoeud.Data;

    // Trouver la page actuelle
    var currentPage = affichPage.FirstOrDefault(p => p.PageId == currentPageId);

    if (currentPage != null)
    {
        // Trouver la page suivante
        var nextPage = affichPage.FirstOrDefault(p => p.Ordre == currentPage.Ordre + 1);

        if (nextPage != null)
        {
            // Mettre à jour la session avec l'id de la page suivante
            await sessionStorage.SetItemAsync<int>("idPage", nextPage.PageId);
        }
    }

    var obj = await PageService.Get(await sessionStorage.GetItemAsync<int>("idPage"));
    page = obj.Data;
    listComposant.Clear();
    StateHasChanged();
    var composantsRefresh = await ComposantService.GetAllById(await sessionStorage.GetItemAsync<int>("idPage"));
    listComposant = composantsRefresh.Data.ToList();
    StateHasChanged();
}

private async void PreviousPage()
{
    var currentPageId = await sessionStorage.GetItemAsync<int>("idPage"); ;
    var pageNoeud = await PageService.GetAllFromNoeud(await sessionStorage.GetItemAsync<int>("idNoeud"));
    var affichPage = pageNoeud.Data;

    // Trouver la page actuelle
    var currentPage = affichPage.FirstOrDefault(p => p.PageId == currentPageId);

    if (currentPage != null)
    {
        // Trouver la page précédente
        var previousPage = affichPage.FirstOrDefault(p => p.Ordre == currentPage.Ordre - 1);

        if (previousPage != null)
        {
            // Mettre à jour la session avec l'id de la page précédente
            await sessionStorage.SetItemAsync<int>("idPage", previousPage.PageId);
        }
    }

    var obj = await PageService.Get(await sessionStorage.GetItemAsync<int>("idPage"));
    page = obj.Data;
    listComposant.Clear();
    StateHasChanged();
    var composantsRefresh = await ComposantService.GetAllById(await sessionStorage.GetItemAsync<int>("idPage"));
    listComposant = composantsRefresh.Data.ToList();
    StateHasChanged();
}
```

Dans la barre de navigation des pages, il y a tout simplement la liste des pages du noeud en ordre et lorsqu'on clique sur un page, on change la page en session.

```csharp 
 private async Task ChangePageWithNavBar(int id)
 {
     await sessionStorage.SetItemAsync<int>("idPage", id);
     var obj = await PageService.Get(id);
     page = obj.Data;
     CurrentPage = id;
     listComposant.Clear();
     StateHasChanged();
     var composantsRefresh = await ComposantService.GetAllById(await sessionStorage.GetItemAsync<int>("idPage"));
     listComposant = composantsRefresh.Data.ToList();
     StateHasChanged();
 }
```
Le changement prend également l'ordre en compte donc, lorsqu'on supprime la page 2 sur 5, la page 3,4,5 aura leur ordre - 1 pour afficher les pages dans leur ordre établi.

Voir la documentation des composants.

_2023 - écrit par Marc-Antoine Bouchard_
