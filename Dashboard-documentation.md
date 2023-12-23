# Fonctionnement de dashboard

## Front-end

Le front-end du Dashboard est développé en utilisant le framework Blazor. Ci-dessous, vous trouverez des explications détaillées sur la structure et le fonctionnement du code.

### Interface utilisateur
La première partie du code concerne l'interface utilisateur, avec un message de bienvenue pour les professeurs.

```html
<div class="container text-center">
    <h1 class="custom-home-title">Bienvenue sur Stimulus!</h1>
    <div class="teacher-info-container">
        <div class="container text-center">
            <p class="lead custom-home-subtitle">Vous êtes un Professeur</p>
        </div>
    </div>
</div>
```
### Tableau de bord principal

La section principale du tableau de bord est structurée avec un conteneur central, un titre, et un menu déroulant pour sélectionner un groupe.

```html
<div class="box-display" style="background-color: transparent;">
    <RadzenText TextStyle="TextStyle.DisplayH3" class="custom-home-title" Style="text-decoration:underline">Tableau de bord</RadzenText>

    <!-- Dropdown pour sélectionner le groupe -->
    <div class="mb-3 custom-dropdown">
        <label for="ddlGroupes" class="form-label, lead custom-home-subtitle">Sélectionnez un groupe :</label>
        <select class="form-select" id="ddlGroupes" @onchange="OnGroupeSelectionChange">
            @foreach (var groupe in groupeProf)
            {
                <option value="@groupe.GroupeId">@groupe.Nom</option>
            }
        </select>
    </div>
```

### Configuration des graphiques

Ensuite, le code gère l'affichage des graphiques en fonction de la progression des étudiants.

```html
@if (progression != null && progression.Length > 0)
{
    <!-- Carte de configuration avec des options -->
    <div class="col-sm-12 col-lg-6 offset-lg-3 my-5">
        <RadzenCard class="w-100 mb-4">
            <RadzenCheckBox @bind-Value="@showDataLabels" Name="dataLabels"></RadzenCheckBox>
            <RadzenLabel class="lead custom-home-subtitle" Text="Afficher les étiquettes de données" For="dataLabels" Style="margin-left: 8px; vertical-align: middle;" />
            <RadzenCheckBox @bind-Value="@smooth" Name="smooth" Style="margin-left: 8px;"></RadzenCheckBox>
            <RadzenLabel class="lead custom-home-subtitle, rz-mr-6" Text="Lisser les graphiques" For="smooth"/>
        </RadzenCard>
    </div>

    <div class="row">
        <!-- Graphique en secteurs (Pie chart) -->
        <div class="col-sm-11 col-lg-5 my-5">
            <RadzenChart>
                <RadzenPieSeries Data="@progression" Title="Student" CategoryProperty="Student" ValueProperty="Progression">
                    <RadzenSeriesDataLabels Visible="@showDataLabels" />
                </RadzenPieSeries>
            </RadzenChart>
        </div>

        <!-- Graphique en aires (Area chart) -->
        <div class="col-sm-11 col-lg-5 my-5">
            <RadzenChart>
                <RadzenAreaSeries Smooth="@smooth" Data="@progression" CategoryProperty="Student" Title="Progression" ValueProperty="Progression" RenderingOrder="1">
                    <RadzenSeriesDataLabels Visible="@showDataLabels" />
                </RadzenAreaSeries>
            </RadzenChart>
        </div>
    </div>
}
else
{
    <p class="lead">Veuillez créer un groupe et des pages pour utiliser le tableau de bord</p>
}
</div>
```

### Logique côté code

Le code C# dans la section @code gère la configuration, la récupération des données, et la mise à jour de l'interface.

```csharp
 try
        {
            // Récupérer l'identifiant du professeur depuis le stockage de session
            string professeurIdentifiant = await sessionStorage.GetItemAsync<string>("idConnexion");

            // Récupérer la liste des groupes pour le professeur
            var groupe = await GroupeService.GetAllForTeacher(professeurIdentifiant);
            groupeProf = groupe.Data.ToList();

            // Récupérer la liste des étudiants pour le groupe sélectionné
            var eleveResponse = await GroupeEtudiantService.GetAllStudentForGroup(selectedGroupeId);
            var etudiants = eleveResponse.Data;

            // Initialiser la liste des données
            List<DataItem> dataItems = new List<DataItem>();

            // Parcourir chaque étudiant et récupérer la progression
            foreach (var etudiant in etudiants)
            {
                try
                {
                    // Appeler le service pour calculer la progression
                    var response = await DashBoardService.CalculerPourcentage(selectedGroupeId, etudiant.CodeDA, professeurIdentifiant);
                    dataItems.Add(new DataItem { Student = etudiant.CodeDA, Progression = response.Data });
                }
                catch (Exception ex)
                {
                    // Gérer l'exception, par exemple, imprimer le message d'erreur
                    Console.WriteLine($"Erreur lors du calcul pour {etudiant.CodeDA}: {ex.Message}");
                }
            }

            // Affecter les données à la variable de progression
            progression = dataItems.ToArray();

            // Forcer la mise à jour du composant
            StateHasChanged();
        }
        catch (Exception ex)
        {
            // Gérer l'exception, par exemple, imprimer le message d'erreur
            Console.WriteLine($"Erreur lors de la mise à jour de la progression : {ex.Message}");
        }
```
Cette structure permet d'afficher dynamiquement les graphiques en fonction des données récupérées depuis le back-end, avec plusieurs try catch pour 
éviter des erreurs.


```csharp
 
    async Task OnGroupeSelectionChange(ChangeEventArgs e)
    {
        // Mettre à jour le groupe sélectionné
        selectedGroupeId = Convert.ToInt32(e.Value.ToString());
        await UpdateProgression();
    }
```

Ce mini bout de code permet au professeur connecter de pouvoir choisir le groupe qu'il veut en fonction de ce qui est disponible dans la bd


## Back-end

### Comment fonctionne le back-end du Dashboard ?

Le service de Dashboard fonctionne comme un service classique. La logique est simple et le calcul s'effectue dans le service `PageEtudiantService.cs` du côté serveur.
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
La première fonction ci-dessus et concrètement une fonction SQL adapte pour être utilisé en Csharp, elle permet ici d'obtenir la somme des points d'un groupe. Deux paramètres lui sont passés, car le Dashboard est adapté en fonction du professeur. Cela permet d'obtenir des valeurs qui concerne seulement les groupes appartenant à ce professeur précisément.

***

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

La seconde fonction consiste à calculer la somme des points d'un étudiant en fonction de son groupe. Cela permet d'obtenir le total de points qu'un étudiant a obtenu. Encore une fois le `GroupeId` doit lui être donné pour que le calcul par la suite soit pertinent.

***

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

Dans cette dernière fonction, on utilise simplement les deux autres valeurs récupérer pour calculer un pourcentage de progression de l'étudiant. Le problème de ce fonctionnement est qu'il faut passer à chaque fois les paramètres `int groupeId, string codeDa, string professeurIdentifiant`.
Par conséquent, dans le Front-end, il faut utiliser d'autres services comme celui de étudiant pour récupérer plusieurs données à la fois afin de les afficher dans un graphique.

***

## Idée de Dashboard (analyse)

_Voir la vidéo sur la progression avant_

la progression se base sur un système de status pour définir si un noeud est complété. Un dashboard pourrait être réalisé pour voir le nombre de noeuds de status 4 (complété) par étudiant. On pourrait aussi calculer la moyenne des noeuds complétés de tous les étudiants d'un groupe précis.

![image](https://github.com/eric-dallaire/STIMULUS_V2/assets/77787920/90c7df26-fb91-4c64-be2f-6d966ed8a755)


2023 - Marc-Antoine Bouchard
2023 - Nathanaël Quédoc
2023 - Guillaume Blais