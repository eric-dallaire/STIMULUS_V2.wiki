# Graphe Prof

## Technologies utilisées :

### PYTHON:

 - SSHNET ([GitHub](https://github.com/sshnet/SSH.NET)) ([NuGet](https://www.nuget.org/packages/SSH.NET/2023.0.0?_src=template))
 - Serveur Linux (Ip: 10.10.10.100 ; Nom d'utilisateur: tech ; Mot de passe: jambon1723! ; Moyen de connexion : SSH) 

### STIMULUS_V2:
 - [Draggable](https://github.com/ChuckD46/STIMULUS_V2/blob/dev/Client/Shared/Draggable.razor)
 - [Connector](https://github.com/ChuckD46/STIMULUS_V2/blob/dev/Client/Shared/NoeudComponents/Connector.razor)
 - [NoeudProf](https://github.com/ChuckD46/STIMULUS_V2/blob/dev/Client/Shared/NoeudComponents/NoeudsProf.razor)
 - [Radzen Component](https://blazor.radzen.com/)

## Le graphe propose 3 modes de visualisation, **édition ** - **gestion de page** - **vue étudiante** .


```csharp
 private void ModeDeVue(int v)
    {
        if (v == 1)
        {
            modeDeVuButtonPage = ButtonStyle.Warning;
            modeDeVuButtonEdition = ButtonStyle.Primary;
            modeDeVuButtonEtudiant = ButtonStyle.Primary;
        }
        else if (v == 2)
        {
            modeDeVuButtonPage = ButtonStyle.Primary;
            modeDeVuButtonEdition = ButtonStyle.Warning;
            modeDeVuButtonEtudiant = ButtonStyle.Primary;
        }
        else
        {
            modeDeVuButtonPage = ButtonStyle.Primary;
            modeDeVuButtonEdition = ButtonStyle.Primary;
            modeDeVuButtonEtudiant = ButtonStyle.Warning;
        }
        modeDeVue = v;
        Console.WriteLine($"Mode de vu : {v}");
    }

```
Note : La couleur **jaune** correspond au mode sélectionné. `ButtonStyle.Warning` est la couleur jaune et le type du bouton, il provient de `Radzen`

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/88327796/c9fe3cac-f848-456b-9c34-2c2735967613)

# Mode édition du graphe:

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/88327796/e60fbae3-25b3-43a0-b566-b1eceeafa573)

*Ceci est un graphe de prévisualisation et de test. Il n'a pas pour but d'être utilisé à terme pour le client.*

Une fonction majeure gère le graphe, celle-ci est indispensable au bon fonctionnement de celui-ci.
Celle-ci permet de rafraîchir la base de données à chaque changement signifié à l'API. Elle récupère tous les nœuds du graphe correspondant. Le graphe 0 ne peut pas exister. Elle est indispensable au bon fonctionnement du graphe
Dans ce mode les nœuds peuvent être déplacés par l'utilisateur afin d'être disposés ou il le souhaite 
Le graphe intégral peut-être déplacé ici
```csharp 
    private async Task UpdateGraphe()
    {
        Nodes = new();
        if (sessionStorage != null)
        {
            //Permet de récupérer l'id du graphe sélectionné dans la session de l'utilisateur actif sur la pae  
            int idGraphe = await sessionStorage.GetItemAsync<int>("idGraphe");

            // Attendre 'idGraphe' pour ne pas etre 0 (utilise un timeout ou cancellation token = plus safe).
            while (idGraphe == 0)
            {
                //Plus chill qu'une boucle industrielle
                await Task.Delay(100);
            }
            Nodes = ((APIResponse<IEnumerable<Noeud>>)await NoeudService.GetAllFromGraph(idGraphe)).Data.ToList();

            var response = await NoeudService.GetAllFromGraph(idGraphe);
            Nodes = response.Data.ToList();
            Console.WriteLine("Mise a jour des noeuds du graph");
        }
        StateHasChanged();
    }
```
Le graphe actuel (et sa classe) permet la gestion de plusieurs choses, telles que :
 - L'ajout d'un nouveau nœud.
```csharp
public async Task SaveNouveauNoeud(Noeud noeud)
    {
        if (noeud != null)
        {
            await NoeudService.Create(noeud);
            Console.WriteLine($"Nouveau noeud : {noeud.Nom}");
        }
    }
```
![image](https://github.com/ChuckD46/STIMULUS_V2/assets/88327796/a38971ff-e949-413b-bde9-3258483eb42e)

 - La suppression (cela supprime également les pages et composants qui peuvent être reliés à ce nœud).
```csharp
private async void SupprimerGraphe()
    {
        var result = await DialogService.Confirm("Êtes-vous sûr de vouloir supprimer ce graphe?", "Supprimer");

        if (result.HasValue && result.Value)
        {
            var allNoeud = await NoeudService.GetAllFromGraph(await sessionStorage.GetItemAsync<int>("idGraphe"));
            var noeuds = allNoeud.Data;

            foreach (var noeudDelete in noeuds)
            {
                // Supprimer les pages associées au nœud
                var allPage = await PageService.GetAllFromNoeud(noeudDelete.NoeudId);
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
                    await NoeudService.Delete(noeudDelete.NoeudId);
                }
                foreach (var noeudDeleteParent in noeuds)
                {
                    await NoeudService.Delete(noeudDeleteParent.NoeudId);
                }
            }
            // Supprimer le graphe
            await GrapheService.Delete(await sessionStorage.GetItemAsync<int>("idGraphe"));
            await OnGrapheDelete.InvokeAsync();
            Rerender.TriggerGrapheDelete();
            NavigationManager.NavigateTo("/");
        }
        else
        {
            NavigationManager.NavigateTo("/Graphe");
        }
    }
```
![image](https://github.com/ChuckD46/STIMULUS_V2/assets/88327796/cde098f2-e5a0-4929-a59b-a200f3f55a43)

 - Le changement du "Parent" du nœud : on peut supprimer la connexion puis le relier à un autre grâce au bouton présent.

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/88327796/662a4be9-59f1-45a6-b842-30b2b07d5dbf)
![image](https://github.com/ChuckD46/STIMULUS_V2/assets/88327796/b2a577bf-1f8f-433d-b0b6-7666ce063293)
![image](https://github.com/ChuckD46/STIMULUS_V2/assets/88327796/537a579e-65b2-44c1-b6ed-0c903c84db13)

Les nœuds peuvent restés vacant, l'utilisateur n'a pas pour obligation de le réassigner a un parent

# Mode Gestion des pages

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/88327796/4bd475d4-9922-4803-85db-8811a81332bb)

Cette partie du graphe permet la gestion des pages depuis le graphe (se gère également a l'intérieur de celle-ci)
Nous avons la possibilité d'ajouter des pages, d'en supprimer, et d'en modifier le nœud
Si aucune page n'est liée au nœud, 
![image](https://github.com/ChuckD46/STIMULUS_V2/assets/88327796/0c2fcd3c-d477-4e62-bbfb-ae82d3fd2ce3)
le bouton permettra d'en créer une automatiquement, par la suite ce bouton permettra d'accéder a la gestion des pages et des composants
Le graphe intégral peut-être déplacé ici
Les nœuds de type structure ne peuvent pas avoir de page, il permette simplement d'organiser le visuel du graphe.

# Mode Vue étudiante

Ce mode permet au prof d'avoir un aperçu de ce qu'auront les étudiants, cette vue donne donc le même visuel que si c'était dans GrapheEtudiant. Le graphe intégral peut-être déplacé ici 
![image](https://github.com/ChuckD46/STIMULUS_V2/assets/88327796/86908532-c079-4360-846d-1a9f92af4fc2)


## Informations supplémentaires

Le code utilise un grand nombre de fonction [delegate](https://stackoverflow.com/questions/45201030/difference-between-action-and-delegate-instantiation-and-accessibility), les nœuds utilises des fonctions delegate pour se mettre a jour, se déplacé, être supprimé...

2023 - écrit par Corentin Urlacher