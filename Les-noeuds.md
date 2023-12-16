## QU'EST-CE QU'UN NOEUD ?

[Voir la vidéo sur les noeuds](https://youtu.be/pIC4V0Nw5Sg)

Un noeud est un objet SVG sous forme de cercle avec lequel le professeur peut structurer un cours sous forme "d'arbre de compétence". Un noeud a plusieurs utilités et sert à composer le graph et peut dans certains cas, contenir des pages.

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/fddeabc9-621b-40f2-93c8-3bb9ba8ad0dc)

Voici un noeud dans la vue d'édition du professeur. 

Le noeud est complexe à comprendre car, il contient un grand nombre de paramètres à prendre en compte pour se généré.

Draggable : Chaque noeud peut être déplacé individuellement où le prof le désire sur la page ce qui offre une grande possibilité de modification. Chaque noeud est entouré d'une balise draggable qui gère sa position X et Y sur la page. Ce composant est un composant générique trouvé sur le web.
[Lien vers le draggable](https://medium.com/codex/blazor-webassembly-svg-drag-and-drop-e680769ac682)

Rayon : C'est la grosseur du cercle. Le minimum est de 40 et son maximum est de 80.

Type : Il y a deux type de noeud. Le noeud **STRUCTURE** est un noeud qui sert à catégoriser. Ce noeud ne contient pas de page contrairement au noeud **CONTENU** qui lui peux en posséder.

Noeud Parent : La plupart des noeuds possède un noeud parent auxquels ils sont rattaché par un connector. La documentation du connector est disponible sur le github.

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/2c9192c4-6a78-421f-afe1-640f1af548c8)

Status : Correspond à la couleur du noeud. Sera utile lors de la progression de l'étudiant.


## L'AFFICHAGE DES NOEUDS

Selon le mode de vue, les noeuds s'affiche de manière différente. Dans cette documentation nous allons nous pencher sur le mode de vue 2 qui est le mode de vue d'édition.

```csharp
    @if (GetModeDeVue() == 2)
    {
        @if(Nodes.Count > 1){
            @if (Nodes.Where(c => c.NoeudParentId == Node.NoeudId).ToList().Count == 0 || Node.NoeudId == Node.NoeudParentId)
            {
                <foreignObject x="@(-Node.Rayon )" y="@(-Node.Rayon )" width="20" height="20">
                    <span id="deleteNoeud" title="Supprimer le noeud @Node.Status" class="oi oi-circle-x" aria-hidden="true" @onclick="@SupprimerNoeud"></span>
                </foreignObject>
            }
        }
        
        @if (Node.NoeudParentId == null || Node.NoeudId == Node.NoeudParentId)
        {
            <foreignObject x="@((-Node.Rayon) )" y="@((Node.Rayon)/2 )" width="20" height="20">
                <span class="oi oi-link-broken" id="reLink" @onclick="(e => ReLinkNoeud(Node))"></span>
            </foreignObject>
        }
        <foreignObject x="@(Node.Rayon/2 )" y="@(Node.Rayon/2 )" width="20" height="20">
            @if (!isOpen)
            {
                <span title="Ajouter un nouveau noeud a @Node.Nom" id="addNoeud" class="oi oi-plus" aria-hidden="true" @onclick="@NouveauNoeud"></span>
            }
            else
            {
                <span title="Ajouter un nouveau noeud a @Node.Nom" id="addNoeud" class="oi oi-minus" aria-hidden="true" @onclick="@FermeForm"></span>
            }
        </foreignObject>
        <rect x="@(Node.Rayon/2 + 20)" y="@(Node.Rayon/2 + 20)" visibility="@displayNouveauNoeud" width="@formSizeW" height="@formSizeH" style="fill: rgba(0, 0, 0, 0.8); stroke: black; stroke-width: 1; rx: 10; ry: 10;" />
        <foreignObject x="@(Node.Rayon/2 +20 )" y="@(Node.Rayon/2 +20)" visibility="@displayNouveauNoeud" width="@formSizeW" height="@formSizeH" style="padding:5px">
            <EditForm Model="nouveauNoeud" OnSubmit="AjoutNoeud" visibility="@displayNouveauNoeud" class="formLogin">
                <div class="form-group">
                    <label for="nomNoeud"><h5>Nom du noeud :</h5></label>
                    <InputText type="text" class="form-control" id="nomNoeud" @bind-Value="nouveauNoeud.Nom" />
                </div>
                <div class="form-group">
                    <label for="description"><h5>Description :</h5></label>
                    <InputTextArea type="text" class="form-control" id="description" @bind-Value="nouveauNoeud.Description" />
                </div>
                <div class="form-group">
                    <label for="rayon"><h5>Rayon :</h5></label>
                    <InputNumber type="number" class="form-control" id="rayon" min="40" max="80" placeholder="40-80" @bind-Value="nouveauNoeud.Rayon" />
                </div>
                <div class="form-group">
                    <label for="status"><h5>Status :</h5></label>
                    <select class="form-control" id="status" @bind="nouveauNoeud.Status">
                        <option value="1" selected="@(nouveauNoeud.Status == 1)">Bloqué</option>
                        <option value="2" selected="@(nouveauNoeud.Status == 2)">Non consulté</option>
                        <option value="3" selected="@(nouveauNoeud.Status == 3)">Consulté</option>
                        <option value="4" selected="@(nouveauNoeud.Status == 4)">Complété</option>
                    </select>
                </div>
                <div class="form-group">
                    <label for="modelNoeud"><h5>Modèle de Noeud :</h5></label>
                    <select class="form-control" id="modelNoeud" @bind="modelNoeud">
                        <option value="CONTENU">Noeud Contenu</option>
                        <option value="STRUCTURE">Noeud Structure</option>
                    </select>
                </div>
                <div class="form-group" style="text-align: center;">
                    <button style="margin-top: 10px" type="submit" class="btn btn-primary btn-lg w-100">Ajouter</button>
                </div>
            </EditForm>
        </foreignObject>
    }
```
Allons-y étape par étape pour comprendre l'affichage des noeuds sous forme d'édition.

```csharp
@if(Nodes.Count > 1){
    @if (Nodes.Where(c => c.NoeudParentId == Node.NoeudId).ToList().Count == 0 || Node.NoeudId == Node.NoeudParentId)
    {
        <foreignObject x="@(-Node.Rayon )" y="@(-Node.Rayon )" width="20" height="20">
            <span id="deleteNoeud" title="Supprimer le noeud @Node.Status" class="oi oi-circle-x" aria-hidden="true" @onclick="@SupprimerNoeud"></span>
        </foreignObject>
    }
}
```
Ce code permet de vérifier le nombre de noeud actuellement sur le graphe. Si il ne reste qu'un noeud, il devient impossible à supprimé.

```csharp
 @if (Node.NoeudParentId == null || Node.NoeudId == Node.NoeudParentId)
 {
     <foreignObject x="@((-Node.Rayon) )" y="@((Node.Rayon)/2 )" width="20" height="20">
         <span class="oi oi-link-broken" id="reLink" @onclick="(e => ReLinkNoeud(Node))"></span>
     </foreignObject>
 }
```

Ce code permet de d'afficher pour tous les noeuds n'ayant pas de parent, un bouton spécial permettant de le lier à un nouveau noeud. Nous y reviendrons

```csharp
<foreignObject x="@(Node.Rayon/2 )" y="@(Node.Rayon/2 )" width="20" height="20">
    @if (!isOpen)
    {
        <span title="Ajouter un nouveau noeud a @Node.Nom" id="addNoeud" class="oi oi-plus" aria-hidden="true" @onclick="@NouveauNoeud"></span>
    }
    else
    {
        <span title="Ajouter un nouveau noeud a @Node.Nom" id="addNoeud" class="oi oi-minus" aria-hidden="true" @onclick="@FermeForm"></span>
    }
</foreignObject>
```
Ici, si on clique sur l'ajout de noeud, il ouvrira un formulaire et si on re-clique il le fermera.


```csharp
<rect x="@(Node.Rayon/2 + 20)" y="@(Node.Rayon/2 + 20)" visibility="@displayNouveauNoeud" width="@formSizeW" height="@formSizeH" style="fill: rgba(0, 0, 0, 0.8); stroke: black; stroke-width: 1; rx: 10; ry: 10;" />
<foreignObject x="@(Node.Rayon/2 +20 )" y="@(Node.Rayon/2 +20)" visibility="@displayNouveauNoeud" width="@formSizeW" height="@formSizeH" style="padding:5px">
    <EditForm Model="nouveauNoeud" OnSubmit="AjoutNoeud" visibility="@displayNouveauNoeud" class="formLogin">
        <div class="form-group">
            <label for="nomNoeud"><h5>Nom du noeud :</h5></label>
            <InputText type="text" class="form-control" id="nomNoeud" @bind-Value="nouveauNoeud.Nom" />
        </div>
        <div class="form-group">
            <label for="description"><h5>Description :</h5></label>
            <InputTextArea type="text" class="form-control" id="description" @bind-Value="nouveauNoeud.Description" />
        </div>
        <div class="form-group">
            <label for="rayon"><h5>Rayon :</h5></label>
            <InputNumber type="number" class="form-control" id="rayon" min="40" max="80" placeholder="40-80" @bind-Value="nouveauNoeud.Rayon" />
        </div>
        <div class="form-group">
            <label for="status"><h5>Status :</h5></label>
            <select class="form-control" id="status" @bind="nouveauNoeud.Status">
                <option value="1" selected="@(nouveauNoeud.Status == 1)">Bloqué</option>
                <option value="2" selected="@(nouveauNoeud.Status == 2)">Non consulté</option>
                <option value="3" selected="@(nouveauNoeud.Status == 3)">Consulté</option>
                <option value="4" selected="@(nouveauNoeud.Status == 4)">Complété</option>
            </select>
        </div>
        <div class="form-group">
            <label for="modelNoeud"><h5>Modèle de Noeud :</h5></label>
            <select class="form-control" id="modelNoeud" @bind="modelNoeud">
                <option value="CONTENU">Noeud Contenu</option>
                <option value="STRUCTURE">Noeud Structure</option>
            </select>
        </div>
        <div class="form-group" style="text-align: center;">
            <button style="margin-top: 10px" type="submit" class="btn btn-primary btn-lg w-100">Ajouter</button>
        </div>
    </EditForm>
</foreignObject>
```

Le reste de ce code permet d'afficher le formulaire.

## AJOUTER UN NOEUD

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/65dfd580-8f34-4c2e-8a02-952a048a8805)

En cliquant sur le +, une fonction nommé NouveauNoeud est appelé.

```csharp
 private void NouveauNoeud()
 {
     //Base du nouveau noeud
     formSizeW = 250;
     formSizeH = 445;
     displayNouveauNoeud = "visible";
     isOpen = true;
 }
```
Cette fonction permet d'afficher le formulaire vue plus haut. Le formulaire reçois donc une hauteur et une largeur pour s'afficher.

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/592ed291-7b27-4276-821d-a4847e7a1e21)

Lorsque l'on clique sur le -, le formulaire reprend les paramètre et les met à 0, fermant le formulaire par la même occasion.

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/75251572-552e-4368-ac49-2d77b38e3ae8)

Lorsque le formulaire est rempli et que nous créons notre nouveau noeud la fonction AjoutNoeud est appelé.

```csharp
 private async void AjoutNoeud()
 {
     displayNouveauNoeud = "hidden";
     formSizeW = 0;
     formSizeH = 0;
     nouveauNoeud.GrapheId = await sessionStorage.GetItemAsync<int>("idGraphe");
     nouveauNoeud.PosX = Node.PosX;
     nouveauNoeud.PosY = Node.PosY + 180;
     nouveauNoeud.NoeudParentId = Node.NoeudId;
     nouveauNoeud.Obligatoire = true;
     nouveauNoeud.Disponibilite = DateTime.Now;
     if(modelNoeud == "STRUCTURE")
         nouveauNoeud.Type = NoeudType.STRUCTURE;
     else
         nouveauNoeud.Type = NoeudType.CONTENU;

     if (nouveauNoeud.Nom != null && nouveauNoeud.Description != null && nouveauNoeud.Nom.Length >= 3 && nouveauNoeud.Nom.Length <= 10 && nouveauNoeud.Description.Length >= 3 && nouveauNoeud.Description.Length <= 100 && nouveauNoeud.Rayon != null)
     {
         AjoutNouveauNoeud(nouveauNoeud);
     }
     else
     {
         await JsRunTime.InvokeAsync<object>("alert", "Les saisies ne sont pas valides");
     }

     // Dans le cadre de champs vide ou invalide, une alert box apparait
     nouveauNoeud = new();

     isOpen = false;
 }
```
AjoutNoeud donne les paramètres du nouveau noeud selonm ce que l'utilisateur à entrée dans le formulaire mais aussi, elle lui donne une position X Y.

La position donné en X et Y du nouveau noeud se base sur la position du noeud sur lequel on l'a créer, permettant de la généré en dessous de celui-ci.

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/b6d4ed33-ef73-4357-bce1-b93135ec9492)

Mais le plus important, c'est que le lien entre les 2 noeuds est automatiquement créer grâce au noeud _Parent_. Le noeud sur lequel on a ouvert le formulaire devient le _Parent_ du nouveau noeud.

## SUPPRIMER UN NOEUD

Supprimé noeud est un delegate qui s'éxécute sur le composant du graphe.

```csharp
 private void SupprimerNoeud()
 {
     SupprNoeud(Node.NoeudId);
 }
```
Voici le code complet dans graphe : 

```csharp
private async void SupprimerNoeud(int id)
{
    var result = await DialogService.Confirm("Êtes-vous sûr de vouloir supprimer ce noeud?", "Supprimer");

    if (result.HasValue && result.Value)
    {
        // Supprimer les pages associées au nœud
        var allPage = await PageService.GetAllFromNoeud(id);
        var pages = allPage.Data;

        if (pages != null)
        {
            foreach (var pageDelete in pages)
            {
                var allComposant = await ComposantService.GetAllById(pageDelete.PageId);
                var composant = allComposant.Data;

                if (composant != null)
                {
                    foreach (var composantDelete in composant)
                    {
                        await ComposantService.Delete(composantDelete.ComposantId);
                    }
                }
                await PageService.Delete(pageDelete.PageId);
            }

            await NoeudService.Delete(id);

        }

        // Supprimer le noeud
        await NoeudService.Delete(id);
        var allNodesFromGraph = await NoeudService.GetAllFromGraph(await sessionStorage.GetItemAsync<int>("idGraphe"));
        Nodes = allNodesFromGraph.Data.ToList();
        StateHasChanged();
    }
    else
    {
    }
}
```
![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/9f4592a2-c5ea-49ca-95a2-ca1138d0ad3d)

Lors de la suppression d'un noeud, on veut s'assurer de supprimé toutes ses pages et tous ses composants si il y en a avant de supprimé le noeud.

Pour voir la suite, se référer à la documentation du connector.

2023 - écrit par Marc-Antoine Bouchard