# Server-Side Services in Blazor WebAssembly Core Hosted Applications

In a Blazor WebAssembly Core Hosted application, you have the ability to use server-side services to perform various tasks and interact with the server. This provides a convenient way to separate client-side and server-side logic, making your application more organized and maintainable.

## What Are Server-Side Services?

Server-side services are classes or components that run on the server and can be accessed from the Blazor WebAssembly client. These services are typically used for tasks such as data retrieval, authentication, authorization, and business logic. They help offload server-related operations and provide a clean API for the client-side application to interact with the server.

## Benefits of Server-Side Services

- **Separation of Concerns:** Server-side services help maintain a clear separation between server-side and client-side logic, making your codebase more organized and maintainable.

- **Reusability:** You can reuse the same service in multiple components, avoiding code duplication and ensuring consistency.

- **Testability:** Server-side services can be easily unit tested, allowing you to ensure the reliability of your server-side logic.

- **Security:** By encapsulating server-side logic within services, you can control and secure access to sensitive operations.

## Exemple

### **Interface: `IDevisService`**

The `IDevisService` interface defines the contract for handling Devis-related operations. It includes methods for creating, retrieving, updating, and deleting Devis items. Each method returns an `APIResponse`containing the result and status code.

```csharp
using GDPC.Shared.Models.DTOs;
using GDPC.Shared.Models.Entities;

namespace GDPC.Server.Services.DevisService
{
    public interface IDevisService 
    {
        Task<APIResponse<Devis>> CreateDevis(Devis devis);
        Task<APIResponse<Devis>> GetDevis(int id);
        Task<APIResponse<IEnumerable<Devis>>> GetAllDevis();
        Task<APIResponse<Devis>> UpdateDevis(int id, Devis devis);
        Task<APIResponse<bool>> DeleteDevis(int id);
    }
}
```

### **Services: `DevisService`**

The `DevisService` class implements the `IDevisService` interface. It provides the actual implementation for creating, retrieving, updating, and deleting Devis records using the `GDPCContext`.

```csharp
using GDPC.Server.Data;
using GDPC.Shared.Models.DTOs;
using GDPC.Shared.Models.Entities;
using Microsoft.EntityFrameworkCore;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;

namespace GDPC.Server.Services.DevisService
{
    public class DevisService : IDevisService
    {
        private readonly GDPCContext gDPCContext;

        public DevisService(GDPCContext gDPCContext)
        {
            this.gDPCContext = gDPCContext;
        }

        // ... (Methods for creating, retrieving, updating, and deleting Devis)

    }
}

```
### **Methods**
`CreateDevis`
> Creates a new `Devis` record and returns an `APIResponse` containing the created `Devis` or an error message.
```csharp
Task<APIResponse<Devis>> CreateDevis(Devis devis)
```

`GetDevis`
> Retrieves a `Devis` record by its `id` and returns an `APIResponse` containing the `Devis` or an error message.
```csharp
Task<APIResponse<Devis>> GetDevis(int id)
```

`GetAllDevis`
>Retrieves all `Devis` records and returns an `APIResponse` containing a list of `Devis` or an error message.
```csharp
Task<APIResponse<IEnumerable<Devis>> GetAllDevis()
```

`UpdateDevis`
> Updates an existing `Devis` record with the given `id` and returns an `APIResponse` containing the updated `Devis` or an error message.
```csharp
Task<APIResponse<Devis>> UpdateDevis(int id, Devis devis)
```

`DeleteDevis`
> Deletes a `Devis` record by its `id` and returns an `APIResponse` indicating success or failure.
```csharp
Task<APIResponse<bool>> DeleteDevis(int id)
```
### **Usage**
You can use the DevisService and its interface IDevisService to interact with the Devis entities in your Blazor WebAssembly Core Hosted application.

**Program : `Program.cs`**
```csharp
using Microsoft.AspNetCore.ResponseCompression;
using Microsoft.EntityFrameworkCore;
using GDPC.Server.Data;
// Add Reference for DevisService
using GDPC.Server.Services.DevisService;

//...

builder.Services.AddDbContextPool<GDPCContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("GDPCConnection")));

// Add service scope
builder.Services.AddScoped<IDevisService, DevisService>();

var app = builder.Build();

//...

```

## Conclusion

Server-side services in a Blazor WebAssembly Core Hosted application are essential for handling server-related tasks and maintaining a clean architecture. By creating and using these services, you can improve the organization and efficiency of your application.

Remember to configure your services carefully, implement proper authorization, and make the most of the separation of concerns they provide.

For more information and examples, refer to the official [Blazor documentation](https://docs.microsoft.com/en-us/aspnet/core/blazor).

Feel free to customize this documentation to suit your specific needs, and don't forget to replace "MyServerService" and "GetData" with the actual names of your service and methods.


