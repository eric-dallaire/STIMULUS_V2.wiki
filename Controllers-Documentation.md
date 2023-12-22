# Blazor WebAssembly Core Hosted Application Controllers

[Voir la vidéos sur les services](https://youtu.be/q3hQmQmli2Y)

In a Blazor WebAssembly Core Hosted application, controllers play a crucial role in handling HTTP requests and providing endpoints for `client-side Services` Blazor components to interact with the `server-side Services`. This documentation will guide you through creating and working with controllers in your application.

## 1. Controller Basics

Controllers in a Blazor WebAssembly Core Hosted application are similar to ASP.NET Core controllers. They handle incoming HTTP requests, perform necessary operations, and return responses. In this architecture, the Blazor WebAssembly app resides on the client-side, while the server-side hosts the API controllers.

## 2. Creating a Controller

To create a controller in your Blazor WebAssembly Core Hosted project, follow these steps:

* In the server-side project, create a new folder (Controllers) to organize your controllers.
* Inside the Controllers folder, add a new class. Here's an example of a simple controller:

```csharp
using Microsoft.AspNetCore.Mvc;

[Route("api/[controller]")]
[ApiController]
public class SampleController : ControllerBase
{
    [HttpGet]
    public IActionResult Get()
    {
        return Ok("This is a sample controller endpoint.");
    }
}
```
* The [Route("api/[controller]")] attribute defines the base route for the controller. In this case, it would be accessed at /api/sample.

## 3. Routing and Endpoints

* Blazor WebAssembly Core Hosted applications use routing to map URLs to controller actions. You can configure routes using attributes like [HttpGet], [HttpPost], etc. For example:

```csharp
[HttpGet("example/{id}")]
public IActionResult ExampleAction(int id)
{
    // Controller action logic here
}

```

* This action can be accessed at /api/sample/example/42, where 42 is the value of the id parameter.

## 4. Controller Actions

Controller actions are methods inside a controller class. They perform specific operations and return results to the client.

Here's an example of an action that returns an APIResponse:

```csharp
 [HttpGet("Fetch/{id}")]
 public async Task<IActionResult> GetDevis(int id)
 {
     var response = await devisService.GetDevis(id);
     return StatusCode(response.StatusCode, response);
 }
```

- `[HttpGet("Fetch/{id}")]`: This is an attribute specifying that this action is for handling HTTP GET requests. It also defines a route for the action. In this case, it's configured to respond to requests in the format `/Fetch/{id}`, where `{id}` is a parameter that can be passed in the URL.

- `public async Task<IActionResult> GetDevis(int id)`: This is the method signature for the action. It's a public method named `GetDevis` that takes an integer parameter `id`. The method returns a `Task<IActionResult>`, indicating that it's an asynchronous method and will return an object that represents an HTTP response.

- `var response = await devisService.GetDevis(id);`: In this line, it's calling an async method named `GetDevis` on the `devisService` object. This method is awaited, meaning it's running asynchronously, likely making some remote or time-consuming operation to fetch data related to the provided `id`.

- `return StatusCode(response.StatusCode, response);`: This line constructs an HTTP response. It returns a response with a status code based on `response.StatusCode`, which is likely determined by the result of the `devisService.GetDevis` call. The response object is returned as the content of the response.

In summary, this controller action is designed to handle HTTP GET requests to a URL with the format `/Fetch/{id}.` It invokes an asynchronous service method (`devisService.GetDevis`) to obtain some data based on the `id` provided in the URL, and then it constructs an HTTP response with the appropriate status code and the fetched data in the response body. This response is what the client receives when making a GET request to this endpoint.

## 5. Conclusion

With these basics, you can create and work with controllers in a Blazor WebAssembly Core Hosted application. Controllers serve as the bridge between your client-side Blazor app and the server-side API, enabling communication and data exchange.
