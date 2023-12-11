## LA PROGRESSION
_Ceci est une version beta expérimentale de la progression._

[Voir la vidéo explicative de la progression](https://www.youtube.com/watch?v=xIBZQgBhQBM&ab_channel=Dahakar)

La progression se base sur un système de status qui est unique à chaque noeud et à chaque étudiant du groupe.

Parlons avant tout de la base de données. Il y a deux tables qui sont utilisés pour contrôler la progression des étudiants.

## LA BASE DE DONNÉES

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/82b66dc6-54d2-4634-9818-2011ae792aa4)

La table _Noeud_ possède une colonne status où 3 status sont possibles.

le status 0 est le status du noeud initial, créer automatiquement lors de la création du graph. Il ne peut pas être consulté et ne sert qu'à contenir d'autre noeuds.

Le status 1 correspond au status bloqué du noeud.

le status 2 correspond au status débloqué du noeud.

Mais nous allons y revenir.

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/111eaa2e-e080-480f-8aa6-b64b160ebf68)

La table _Noeud_Etudiant_ contient une instance entre chaque noeud et chaque étudiant du groupe que possède le graphe.

Noté ici que cette table possède également un status.

Le status 0 est le même que pour celui de la table _Noeud_.

Le status 1 correspond au noeud bloqué par le professeur.

Le status 2 correspond au status non consulté (couleur rouge).

le status 3 correspond au status en cours (couleur jaune).

le status 4 correspond au status complété (couleur verte).

le status 5 correspond à un noeud bloqué par la progression. Lorsque le noeud parent de celui-ci n'est pas complété, il sera bloqué par la progression.

## BLOQUÉ/DÉBLOQUÉ LES NOEUDS

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/2abaa402-531d-45f3-bb48-679292d11f40)

Bloqué ou débloqué des noeuds, permet au professeur d'agir sur la progression des étudiants. Par exemple, un professeur pourrais bloquer certain noeud car la théorie n'a pas encore été vu en cours.

```csharp
private async Task LockAndUnlocked(Noeud noeud)
{

    if (noeud.Status == 1)
    {
        Node.Status = 2;
        await NoeudService.Update(Node.NoeudId, Node);
    }
    else
    {
        var result = await DialogService.Confirm("Êtes vous sûr de vouloir bloquer ce noeud ? Cette action entrainera une réinitialisation de la progression pour ce noeud.", "Bloquer le noeud : " + noeud.Nom);
        if (result.HasValue && result.Value)
        {
            Node.Status = 1;
            await NoeudService.Update(Node.NoeudId, Node);
        }
    }
    await OnStatusUpdated.InvokeAsync();
    Rerender.TriggerNoeudProf();
    StateHasChanged();
}
```

Cette fonction est très simple, lorsque le professeur appuie sur le cadenas, elle permet de changer le status de 1 à 2 ou de 2 à 1.

Cette fonction ne vient pas seul, comme dit, les étudiants aussi peuvent avoir le status 1 dans leur table Noeud_Etudiant et donc le prof doit agir également sur cette table. C'est pourquoi un trigger à été créer à cette effet.

```sql
CREATE TRIGGER TRG_UpdateStatus
ON Noeud
AFTER UPDATE
AS
BEGIN
    -- Mettre à jour le statut dans la table Noeud_Etudiant
    UPDATE ne
    SET ne.Status = n.Status
    FROM Noeud_Etudiant ne
    INNER JOIN inserted i ON ne.NoeudId = i.NoeudId 
    INNER JOIN deleted d ON ne.NoeudId = d.NoeudId 
    INNER JOIN Noeud n ON ne.NoeudId = n.NoeudId
    WHERE i.Status <> d.Status OR (i.Status IS NULL AND d.Status IS NOT NULL) OR (i.Status IS NOT NULL AND d.Status IS NULL);
END;
```

Ce trigger permet lors du changement de status dans _Noeud_ de mettre le même status dans _Noeud_Etudiant_ pour toutes les instances de ce noeud.

Il est également possible pour le prof de bloquer le noeud initial (status de 0). Dans ce cas de figure le graph passe DÉSACTIVER et TOUS les noeuds seront bloqués, devenant inaccessible.

```csharp
private async Task LockAndUnlockedGraphe(Noeud noeud)
{
    if (graphe.Status == GrapheStatus.ACTIVER)
    {
        var result = await DialogService.Confirm("Êtes vous sûr de vouloir bloquer ce graphe ? Cette action entrainera une réinitialisation de la progression pour ce graphe.", "Bloquer le graphe: " + graphe.Nom);
        if (result.HasValue && result.Value)
        {
            graphe.Status = GrapheStatus.DESACTIVER;
            await GrapheService.Update(graphe.GrapheId, graphe);
        }    
    }
    else
    {
            graphe.Status = GrapheStatus.ACTIVER;
            await GrapheService.Update(graphe.GrapheId, graphe);         
    }
    await OnStatusUpdated.InvokeAsync();
    Rerender.TriggerNoeudProf();
    StateHasChanged();
}
```

## CRÉATION DU LIEN NOEUD/NOEUD_ETUDIANT

Il y a aussi un deuxième trigger

```sql
CREATE TRIGGER TRG_AfterInsertNoeud
ON Noeud
AFTER INSERT
AS
BEGIN
    -- Insertion des étudiants dans Noeud_Etudiant
    INSERT INTO Noeud_Etudiant (NoeudId, CodeDA, Status)
    SELECT i.NoeudId, ge.CodeDA, i.Status
    FROM inserted i
    JOIN Graphe g ON i.GrapheId = g.GrapheId
    JOIN Groupe_Etudiant ge ON g.GroupeId = ge.GroupeId;
END;
```
Ce trigger est déclencher lorsqu'un professeur ajoute un noeud dans son graph. Pour tous les étudiants du groupe associé, une nouvelle instance entre ce nouveau noeud et les étudiants est créer, permettant de suivre la progression normalement.

Également, lorsqu'un étudiant est ajouté à un groupe même si plusieurs noeuds sont déjà créer, une instance est créer entre le nouvel étudiant et tous les noeuds du graphe associé. Cela permet au professeur même après un oublie, d'ajouter un étudiant en milieu de session sans corrompre la progression de tous les autres étudiants.

##  LE SYSTÈME DE CHANGEMENT DE STATUS.

Lorsque que graph est chargé côté étudiant, un fonction est appelé permettant de vérifier le status et de l'update au besoin.

```csharp
private async Task CheckStatus(Noeud noeud)
{
    var graphe = await GrapheService.Get(await sessionStorage.GetItemAsync<int>("idGraphe"));

    loading = true;
    try
    {
        // Récupérer tous les nœuds enfants du nœud parent
        var childrenNodesResponse = await NoeudService.GetAllById(noeud.NoeudId);

        var childrenNodes = childrenNodesResponse.Data;

        var parentNoeudEtudiant = await NoeudEtudiantService.GetByNoeudAndDa(noeud.NoeudId, await sessionStorage.GetItemAsync<string>("idConnexion"));

        foreach (var childNode in childrenNodes)
        {
            var childNoeudEtudiant = await NoeudEtudiantService.GetByNoeudAndDa(childNode.NoeudId, await sessionStorage.GetItemAsync<string>("idConnexion"));

            if (graphe.Data.Status == GrapheStatus.DESACTIVER)
            {
                if (parentNoeudEtudiant.Data.Status == 0)
                {
                    if (childNoeudEtudiant.Data.Status == 1)
                    {
                        childNoeudEtudiant.Data.Status = 1;
                    }
                    else
                        childNoeudEtudiant.Data.Status = 5; // Bloqué par le prof
                }
                else if (parentNoeudEtudiant.Data.Status == 5)
                {
                    if (childNoeudEtudiant.Data.Status == 1)
                    {
                        childNoeudEtudiant.Data.Status = 1;
                    }
                    else
                        childNoeudEtudiant.Data.Status = 5;
                }
                await NoeudEtudiantService.Update(childNoeudEtudiant.Data.Noeud_EtudiantId, childNoeudEtudiant.Data);
                StateHasChanged();
            }
            else
            {
                if (childNoeudEtudiant.Data != null)
                {
                    if (parentNoeudEtudiant.Data.Status == 4 && childNode.Type == NoeudType.STRUCTURE && childNoeudEtudiant.Data.Status == 2)
                    {

                        childNoeudEtudiant.Data.Status = 4; // Bloqué par le prof

                        await NoeudEtudiantService.Update(childNoeudEtudiant.Data.Noeud_EtudiantId, childNoeudEtudiant.Data);
                    }


                    else if (parentNoeudEtudiant.Data.Status == 1) // si la parent est bloqué par le prof
                    {
                        if (childNoeudEtudiant.Data.Status == 1) // et quer les enfants sont aussi bloqué par le prof
                        {
                            childNoeudEtudiant.Data.Status = 1; // Bloqué par le prof
                        }
                        else // sinon
                            childNoeudEtudiant.Data.Status = 5; // bloqué par la progression
                    }

                    else if (parentNoeudEtudiant.Data.Status == 5) // si le parent est bloqué par la progression
                    {
                        if (childNoeudEtudiant.Data.Status != 1) // Et que le prof n'a pas bloqué le noeud
                        {
                            childNoeudEtudiant.Data.Status = 5; // les enfants sont bloqué par la progression
                        }
                    }
                    else if (parentNoeudEtudiant.Data.Status == 2) // Si le parent est non  complété
                    {
                        if (childNoeudEtudiant.Data.Status == 1) // Si l'enfant est bloqué par le prof
                        {
                            childNoeudEtudiant.Data.Status = 1; // Bloqué par le prof
                        }
                        else
                        {
                            childNoeudEtudiant.Data.Status = 5; // Bloqué par la progression
                        }
                    }
                    //OUVERTURE DE NOEUD ENFANT        
                    else if (parentNoeudEtudiant.Data.Status == 4 && childNoeudEtudiant.Data.Status == 4) // si le parent et l'enfant son complétés
                    {
                        childNoeudEtudiant.Data.Status = 4; // l'enfant est complété
                    }

                    else if (parentNoeudEtudiant.Data.Status == 4) // Si le parent est Complété
                    {
                        if (childNoeudEtudiant.Data.Status == 1) // Si l'enfant est bloqué par le prof
                        {
                            childNoeudEtudiant.Data.Status = 1; // reste bloqué
                        }
                        else
                        {
                            childNoeudEtudiant.Data.Status = 2; // si non il est non complété
                        }
                    }
                    else if (parentNoeudEtudiant.Data.Status == 0 && childNoeudEtudiant.Data.Status == 4) // si la parent est bloqué par le prof
                    {
                        if (childNoeudEtudiant.Data.Status == 1) // et quer les enfants sont aussi bloqué par le prof
                        {
                            childNoeudEtudiant.Data.Status = 1; // Bloqué par le prof
                        }
                        else // sinon
                            childNoeudEtudiant.Data.Status = 4; // bloqué par la progression
                    }
                    else if (parentNoeudEtudiant.Data.Status == 0) // si la parent est bloqué par le prof
                    {
                        if (childNoeudEtudiant.Data.Status == 1) // et quer les enfants sont aussi bloqué par le prof
                        {
                            childNoeudEtudiant.Data.Status = 1; // Bloqué par le prof
                        }
                        else // sinon
                            childNoeudEtudiant.Data.Status = 2; // bloqué par la progression
                    }
                }
                await NoeudEtudiantService.Update(childNoeudEtudiant.Data.Noeud_EtudiantId, childNoeudEtudiant.Data); // Update chaque enfants du noeud parents
                StateHasChanged();
            }
        }
        loading = false;
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Erreur : {ex}");
        }
}
```

Cette fonction fait office de grand filtre permettant à chaque noeud d'avoir un status spécial selon son parent. Pour chaque noeud passé en paramètre, il vérifie son noeud parent direct et changera son status au besoin.

Voici les filtres simplifié (à noté qu'il lui passe un noeud en paramètres et les les chiffres en parenthèse signifie le status dans _Noeud_Etudiant_) :

Lorsque ton noeud parent est bloqué par la progression(5), tu es bloqué par la progression(5)

Lorsque ton noeud parent est bloqué par le prof(1), tu es bloqué par la progression(5)

Lorsque ton noeud parent est Non consulté(2), tu es bloqué par la progression(5)

Lorsque ton noeud parent est En cours(3), tu es bloqué par la progression(5)

Lorsque ton noeud parent est Complété(4), tu es Non consulté

Lorsque ton noeud parent est bloqué par la progression(5), tu es bloqué par la progression(5)

Lorsque ton noeud parent est bloqué par la progression(5), tu es bloqué par la progression(5)

Lorsque ton noeud parent est le noeud inital(0) et que tu n'es pas bloqué par le prof(1), tu es Non consulté(2)

Lorsque ton noeud parent est le noeud inital(0) et que tu es bloqué par le prof(1), tu es bloqué par la progression(5)

Lorsque ton noeud parent est Complété et que tu es un noeud de Type STRUCTURE, tu es Complété(4)

Lorsque le graph est désactivé, tous les enfatns deviennet bloqué par la progression(5) sauf ceux bloqué par le prof(1)



Les filtres seront à ajuster à votre guise.


Lorsque qu'un status change, les enfants se mettre à jour selon le status de leur parent et ainsi de suite, suivant la boucle.


## LA VUE ÉTUDIANTE

![image](https://github.com/ChuckD46/STIMULUS_V2/assets/77787920/ec2b5f50-161d-425b-80e5-6a9b8c62f99b)

La vue étudiante côté prof permet de voir la progression de chaque étudiant en temps réelle.

elle s'appuie sur le même principe que pour les étudiants mais au lieu de charger les status d'un seul étudiant, elle charge le status de l'étudiant sélectionné.

```csharp
private async Task GetDataGroupe()
{
    var eleve = await GroupeEtudiantService.GetAllStudentForGroup(await sessionStorage.GetItemAsync<int>("idGroupe"));
    var etudiants = eleve.Data;

    foreach (var etudiant in etudiants)
    {
        var responseEtudiant = await EtudiantService.Get(etudiant.CodeDA);
        var etudiantGroupe = responseEtudiant.Data;

        // Vérifiez si l'étudiantGroupe est non null avant de l'ajouter à la liste
        if (etudiantGroupe != null)
        {
            listEtudiant.Add(etudiantGroupe.Identifiant);
        }
    }
    etudiant = listEtudiant.FirstOrDefault();
    await sessionStorage.SetItemAsync<string>("daEtudiant", etudiant);
}

private async Task OnValueChanged(object value)
{
    // Mettre à jour la valeur de l'étudiant dans le stockage de session
    await sessionStorage.SetItemAsync<string>("daEtudiant", etudiant);
    await OnEtudiantChanged.InvokeAsync();
    Rerender.TriggerEtudiantChanged();
}
```

Ces fonctions permettent de gérer quel étudiant est actuellement sélectionné pour charger les bons status. 

```csharp
private async Task GetDataNoeudEtudiant()
{
    try
    {
        var etudiantData = await NoeudEtudiantService.GetByNoeudAndDa(Node.NoeudId, await sessionStorage.GetItemAsync<string>("daEtudiant"));

        if (etudiantData != null)
        {
            noeudEtudiant = etudiantData.Data;
            UpdateChildrenColors();
        }
        else
            UpdateChildrenColors();
    }
    catch { }
}
```

Cette fonction en appelé par la suite pour géré les couleurs.
NB : Le prof ne peut pas modifier le status des _Noeud_Etudiant_ et ne peut influencer le progression. Il peut simplement l'observé.


2023 - Marc-Antoine Bouchard
