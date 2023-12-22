## Overview
[Voir la vidéos sur les services](https://youtu.be/q3hQmQmli2Y)

The Client-Side Service in a Blazor WebAssembly Core Hosted application is responsible for handling CRUD (Create, Read, Update, Delete) operations for various data entities. This documentation provides an example implementation of a generic interface and a specific service for managing Devis.

### Generic Interface

The generic interface, `IModelService<T>`, defines a set of common operations that any data entity service must implement. It provides a contract for performing actions such as creating, reading, updating, and deleting data entities.

```csharp
using GDPC.Shared.Models.DTOs;
using GDPC.Shared.Models.Entities;

namespace GDPC.Client.Services
{
    public interface IModelService<T>
    {
        Task<APIResponse<T>> Create(T item);
       
        Task<APIResponse<T>> Get(int id);
       
        Task<APIResponse<IEnumerable<T>>> GetAll();

        Task<APIResponse<IEnumerable<T>>> GetFromParentId(int id);
        
        Task<APIResponse<T>> Update(int id, T item);
       
        Task<APIResponse<bool>> Delete(int id);
    }
}
```
### Example Service: DevisService

The `DevisService` class is a concrete implementation of the generic service interface for managing Devis entities. It uses HTTP requests to interact with the API endpoints (Controllers) for Devis.

```csharp
using GDPC.Shared.Models.DTOs;
using GDPC.Shared.Models.Entities;
using Radzen;
using System.Net.Http.Json;

namespace GDPC.Client.Services.DevisService
{
    public class DevisService : IModelService<Devis>
    {
        private readonly HttpClient _httpClient;
      
        public DevisService(HttpClient httpClient) 
        {
            _httpClient = httpClient;
        }

        public async Task<APIResponse<Devis>> Create(Devis devis)
        {
            var result = await _httpClient.PostAsJsonAsync<Devis>("api/Devis/Create", devis);
            return await result.Content.ReadFromJsonAsync<APIResponse<Devis>>();
        }

        public async Task<APIResponse<Devis>> Get(int id)
        {
            var result = await _httpClient.GetFromJsonAsync<APIResponse<Devis>>($"api/Devis/Fetch/{id}");
            return result;
        }

        public async Task<APIResponse<IEnumerable<Devis>>> GetAll()
        {
            var result = await _httpClient.GetFromJsonAsync<APIResponse<IEnumerable<Devis>>>("api/Devis/Fetch/All");
            return result;
        }

        public async Task<APIResponse<Devis>> Update(int id, Devis devis)
        {
            var result = await _httpClient.PutAsJsonAsync($"api/Devis/Update/{id}", devis);
            return await result.Content.ReadFromJsonAsync<APIResponse<Devis>>();
        }

        public async Task<APIResponse<bool>> Delete(int id)
        {
            var result = await _httpClient.DeleteAsync($"api/Devis/Delete/{id}");
            return await result.Content.ReadFromJsonAsync<APIResponse<bool>>();
        }

        public Task<APIResponse<IEnumerable<Devis>>> GetFromParentId(int id)
        {
            throw new NotImplementedException();
        }
    }
}
```

## How to Use DevisService

To use the `DevisService` for managing Devis entities in your Blazor application, follow these steps:

* **Dependency Injection**: Register the `DevisService` in your application's dependency injection container. You can do this in your `Program.cs` file.

```csharp
using GDPC.Client;

// Add using for service
using GDPC.Client.Services;
using GDPC.Client.Services.ActiviteApprentissageService;
using GDPC.Client.Services.CompetenceService;
using GDPC.Client.Services.ContexteRealisationService;
using GDPC.Client.Services.CriterePerformanceCompetenceService;
using GDPC.Client.Services.CriterePerformanceElementService;
using GDPC.Client.Services.DepartementService;
using GDPC.Client.Services.DevisService;
using GDPC.Client.Services.ElementCompetenceService;
using GDPC.Client.Services.PrecisionService;
using GDPC.Client.Services.ProgrammeService;
using GDPC.Client.Services.UtilisateurService;

//...

builder.Services.AddScoped(sp => new HttpClient { BaseAddress = new Uri(builder.HostEnvironment.BaseAddress) });

// Dependency Injection
builder.Services.AddScoped<IModelService<ActiviteApprentissage>, ActiviteApprentissageService>();
builder.Services.AddScoped<IModelService<Competence>, CompetenceService>();
builder.Services.AddScoped<IModelService<ContexteRealisation>, ContexteRealisationService>();
builder.Services.AddScoped<IModelService<CriterePerformanceCompetence>, CriterePerformanceCompetenceService>();
builder.Services.AddScoped<IModelService<CriterePerformanceElement>, CriterePerformanceElementService>();
builder.Services.AddScoped<IModelService<Departement>, DepartementService>();
builder.Services.AddScoped<IModelService<Devis>, DevisService>();
builder.Services.AddScoped<IModelService<ElementCompetence>, ElementCompetenceService>();
builder.Services.AddScoped<IModelService<Precision>, PrecisionService>();
builder.Services.AddScoped<IModelService<Programme>, ProgrammeService>();
builder.Services.AddScoped<IModelService<Utilisateur>, UtilisateurService>();

//...

```

***

* **Inject the Service**: In your Blazor components or pages, inject the `DevisService` via constructor injection.

* **Invoke Service Methods**: You can use the service methods to interact with Devis entities. For example:

```csharp
@using GDPC.Client.Services;
@using GDPC.Shared.Models.Entities
@using GDPC.Client.Services.DevisService
@using System.Text.Json;
@using System.Net;
@using Radzen.Blazor;
@using Radzen;
@using GDPC.Client.Shared.DataGrid;

// Inject the Service
@inject IModelService<Devis> DevisService

@page "/"

<div class="mainGrid">
    <InlineGrid T="Devis" data="devisList" count="count" isLoading="isLoading" OnLoadData="LoadData" gridTitle="Gestionnaire des Devis" />
</div>

@code {
    private RadzenDataGrid<Devis> devisGrid;
    private IEnumerable<Devis> devisList;
    private bool isLoading;
    private int count;

    protected override async Task OnInitializedAsync()
    {
        await base.OnInitializedAsync();

        devisList = Enumerable.Empty<Devis>().ToList();

        await LoadData();
    }

    private async Task LoadData()
    {
        isLoading = true;

        try
        {
		    // Invoke Service Methods
            var result = await DevisService.GetAll();

            devisList = result.Data.AsODataEnumerable().ToList();
            devisList = devisList.OrderByDescending(d => d.Annee).ToList();

            count = devisList.Count();
        }
        catch (Exception ex)
        {
            Console.WriteLine(ex);
        }

        isLoading = false;
    }
}
```