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

Cette fonction permet lors du changement de status dans _Noeud_ de mettre le même status dans _Noeud_Etudiant_ pour toutes les instances de ce noeud.




