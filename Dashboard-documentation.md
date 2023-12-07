# Fonctionnement de dashboard

## Front-end

```csharp
<p> mettre des exemples de code
```

* tips 1

## Back-end

### Comment fonctionne le back-end du Dashboard ?

Le service de Dashboard fonctionne comme un service classiques. La logique est simple et le calcul s'effectue dans le service "PageEtudiantService.cs" du cote serveur.
Ci-dessous, voici les trois fonctions qui permettent le fonctionnement de Dashboard actuellement.
 
```csharp
public async Task<APIResponse<double>> CalculerSommePtsGroupe(string professeurIdentifiant, int groupeId)
{
    try
    {
        var sommeImportance = await (
            from imp in sTIMULUSContext.Importance
            join page in sTIMULUSContext.Page on imp.Code equals page.ImportanceId
            join noeud in sTIMULUSContext.Noeud on page.NoeudId equals noeud.NoeudId
            join graphe in sTIMULUSContext.Graphe on noeud.GrapheId equals graphe.GrapheId
            join groupe in sTIMULUSContext.Groupe on graphe.GroupeId equals groupe.GroupeId
            join professeur in sTIMULUSContext.Professeur on groupe.ProfesseurId equals professeur.Identifiant
            where groupe.GroupeId == groupeId && professeur.Identifiant == professeurIdentifiant
            select imp.Pts
        ).SumAsync();

        return new APIResponse<double>(sommeImportance, 200, "Succès");
    }
    catch (Exception ex)
    {
        return new APIResponse<double>(0, 500, $"Erreur lors du calcul de la somme d'importance. Message : {ex.Message}");
    }
}
```
La premières fonction ci-dessus est concrètement une fonction SQL adaptes pour être utiliser en C#, elle permet ici d'obtenir la somme des points d'un groupe. Deux paramètres lui sont passe, car le Dashboard est adaptes en fonction du professeurs. Cela permet d'obtenir des valeurs qui concerne seulement les groupes appartenant a ce professeur précisément.

```csharp
public async Task<APIResponse<double>> CalculerSommePtsEtudiant(string codeDA, int groupeId)
{
    try
    {
        var sommePts = await (
            from imp in sTIMULUSContext.Importance
            join page in sTIMULUSContext.Page on imp.Code equals page.ImportanceId
            join pageEtudiant in sTIMULUSContext.Page_Etudiant on page.PageId equals pageEtudiant.PageId
            join etudiant in sTIMULUSContext.Etudiant on pageEtudiant.CodeDA equals etudiant.Identifiant
            join groupeEtudiant in sTIMULUSContext.Groupe_Etudiant on etudiant.Identifiant equals groupeEtudiant.CodeDA
            where groupeEtudiant.CodeDA == codeDA && groupeEtudiant.GroupeId == groupeId
            select imp.Pts
        ).SumAsync();

        return new APIResponse<double>(sommePts, 200, "Succès");
    }
    catch (Exception ex)
    {
        return new APIResponse<double>(0, 500, $"Erreur lors du calcul de la somme des points. Message : {ex.Message}");
    }
}
```

La seconde fonction consiste a calculer la somme des points d'un etudiant en fonction de son groupe. Cela permet d'obtenir la total de point qu'un etudiant a obtenu. Encore une fois le "GroupeId" doit lui être donner pour que le calcule par la suite soit pertinent.

```csharp
public async Task<APIResponse<double>> CalculerPourcentage(int groupeId, string codeDa, string professeurIdentifiant)
{
    try
    {
        var sommePts = await CalculerSommePtsEtudiant(codeDa, groupeId);
        var sommeImportance = await CalculerSommePtsGroupe(professeurIdentifiant, groupeId);

        if (sommePts != null && sommeImportance.Data != 0)
        {
            double pourcentage = sommePts.Data / sommeImportance.Data * 100;
            int pourcentageArrondi = (int)Math.Round(pourcentage);

            return new APIResponse<double>(pourcentageArrondi, 200, "Succès");
        }
        else
        {
            return new APIResponse<double>(0, 500, "Erreur lors du calcul du pourcentage. Vérifiez les résultats des sous-calculs.");
        }
    }
    catch (Exception ex)
    {
        return new APIResponse<double>(0, 500, $"Erreur lors du calcul du pourcentage. Message : {ex.Message}");
    }
}
```

Dans cette dernière fonction, on utilise simplement les deux autres valeurs récupérer pour calculer un pourcentage de progression de l'etudiant. La problème de ce fonctionnement est qu'il faut passer a chaque fois les paramètres "int groupeId, string codeDa, string professeurIdentifiant".
Par conséquent, dans le Front-end, il faut utiliser d'autres services comme celui de etudiant pour récupérer plusieurs données a la fois afin de les afficher dans un graphique.

2023 - Nathanael Quedoc & Guillaume Blais