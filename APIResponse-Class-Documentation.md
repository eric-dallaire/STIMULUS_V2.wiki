# APIResponse<T> Class Documentation

[Voir la vidéos sur les services](https://youtu.be/YpxsTTE1w7c)

## Overview
The `APIResponse<T>` class is a generic Data Transfer Object (DTO) used to encapsulate responses from API endpoints. It is designed to provide a consistent structure for API responses, including the data payload, status code, and a message.

```csharp
Class Definition
namespace GDPC.Shared.Models.DTOs
{
    public class APIResponse<T>
    {
        public T? Data { get; set; }
        public int StatusCode { get; set; }
        public string Message { get; set; }

        public APIResponse()
        {
            Data = default(T);
            StatusCode = 200;
            Message = string.Empty;
        }

        public APIResponse(T data, int statusCode, string message)
        {
            Data = data;
            StatusCode = statusCode;
            Message = message;
        }
    }
}
```

## Properties

- **Data**:
  - Type: Generic Type `T`
  - Description: Represents the main data payload of the API response. It can hold any type of data as specified during the class instantiation.
  - Default Value: `default(T)`

- **StatusCode**:
  - Type: `int`
  - Description: Represents the HTTP status code of the API response. It indicates the success or failure of the operation. The default is set to 200 for a successful response.

- **Message**:
  - Type: `string`
  - Description: A textual message associated with the API response. It can be used to provide additional information about the operation's result. The default is an empty string.

## Constructors

- **Default Constructor**:
  - Description: Initializes a new instance of the `APIResponse<T>` class with default values. Data is set to the default value of the generic type, StatusCode is set to 200, and Message is an empty string.

- **Parameterized Constructor**:
  - **Parameters**:
    - `T data`: The data payload to be included in the response.
    - `int statusCode`: The HTTP status code.
    - `string message`: A message to describe the response.
  - Description: Initializes a new instance of the `APIResponse<T>` class with the specified data, status code, and message.

## Usage
You can use the `APIResponse<T>` class to structure the responses returned by your API endpoints. For example:

```csharp
// Creating a successful response with data
var response = new APIResponse<string>("Hello, World!", 200, "Request succeeded");

// Creating a default response (status code 200 with no data and an empty message)
var defaultResponse = new APIResponse<string>();
```
# Why should you use it

The `APIResponse<T>` class promotes consistency and simplifies the structure of API responses, making it easier to work with and understand the data being returned by your API.

## Examples

Here are a few examples of how you might use the `APIResponse<T>` class in the context of a web API:

- Returning a success response with data:

```csharp
var data = new SomeData();
return new APIResponse<SomeData>(data, 200, "Data retrieved successfully");
```

- Returning an error response:

```csharp
return new APIResponse<object>(null, 404, "Resource not found");
```

- Returning a default success response:

```csharp
return new APIResponse<int>();
```

## Conclusion

The `APIResponse<T>` class is a versatile tool for structuring API responses. By encapsulating data, status codes, and messages in a consistent format, it can help make your API more user-friendly and easier to work with, both for API consumers and developers.

