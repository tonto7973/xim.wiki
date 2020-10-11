_`Xim.Simulators.Api`_

A HTTP Api Simulator that can help you test your code in isolation, before it speaks to real HTTP Apis. Simulator runs in memory using `Microsoft.AspNetCore.Server.Kestrel` and thus does not rely on http.sys.

## Installation

```
PM> Install-Package Xim.Simulators.Api
```

* * *

## Creating Api Simulator

To create a simulator, first add the required dependencies:

```csharp
using Xim;
using Xim.Simulators.Api;
```

Then, create a simulation:

```csharp
using (var simulation = Simulation.Create())
{
    // ...
```

Finally, you will need a builder to build the simulator. Api simulator builder can be created by calling `AddApi` extension method from the `Xim.Simulators.Api` namespace on the simulation instance:

```csharp
var builder = simulation.AddApi();
```

`ApiBuilder` has several methods to setup the simulator and uses fluent language:

```csharp
var simulator = builder
    .SetLoggerProvider(ILoggerProvider)      // sets the logger provider
    .SetCertificate(X509Certificate2)        // sets the host SSL certificate
    .SetPort(int)                            // sets the host port
    .SetJsonSettings(JsonSerializerOptions)  // sets json serializer settings
    .SetXmlSettings(XmlWriterSettings)       // sets xml serializer settings
    .AddHandler(string, ApiHandler)          // adds an api handler
    .AddHandler<T>(string, ApiHandler<T>)    // adds a templated api handler
    .SetDefaultHandler(ApiHandler)           // sets default api handler
    .Build();                                // builds the simulator
```

* * *

## Registering Api Handlers

You can register Api handlers by calling the `AddHandler` method or its overloads. The handler takes in a request in the form of `VERB /path` and returns an `ApiResponse`. Here are some examples:

```csharp
builder
    .AddHandler("GET /books/20145", ApiResponse.NotFound())
    .AddHandler("POST /books", () => ApiResponse.Ok())
    .AddHandler("GET /books/337", new Book { Id = 337, Title = "Willy the Great" })
    .AddHandler("PUT /books/1484", async () => {
        await Task.Delay(100); // simulate delay
        return new ApiResponse(409, "Conflict", body: Body.FromObject(new {
            error = "Resource already modified."
        }));
    })
    .AddHandler("GET /books/list.json", ctx => {
        var headers = Headers.FromString("x-custom-header: json\nx-version: 32");
        var testData = new [] {
            new Book { Id = 20145, Title = "Old Town" },
            new Book { Id = 337, Title = "Willy The Great" }
        };
        return ApiResponse.Ok(headers, Body.FromObject(testData));
    });
```

## Template Handlers

Api handlers also support simple templates in the form of `VERB /{var1}/path/{var2}` and you can map these to primitives or tuples:

```csharp
builder
    .AddHandler<int>("HEAD /authors/{id}", id => {
        return ApiResponse.Ok();
    })
    .AddHandler<(int Id, bool Disable)>("PUT /authors/{id}/{disable}", author => {
        if (author.Id == 7851 && author.Disable) return new ApiResponse(429);
        return ApiResponse.Ok();
    });
```

The default handler returns 404 Not Found. If you wish to change the default handler, use the `SetDefaultHandler(ApiHandler)` method.

* * *

## Starting and Stopping Simulator

Call `ISimulator.StartAsync()` and `ISimulator.StopAsync()` to start and stop the api simulator host asynchronously. The simulator will run on the port specified by `SetPort(int)` method or on a random port if `0` is used. You can get the actual port the simulator is running on by querying the `IApiSimulator.Port` property.

```csharp
await simulator.StartAsync();
// ... test your code ...
await simulator.StopAsync();
```

_Note: Calling `StopAsync()` will try to gracefully stop the simulator. This operation can take up to 5 seconds._

Call `ISimulator.Abort()` to abort the running simulator (synchronously).

```csharp
simulator.Abort();
```

_Note: This operation can take up to 1 second._

* * *

## Retrieving Simulator Settings

Use `IApiSimulator.Settings` to retrieve settings used to build the simulator.

I.e. to retrieve the certificate used to build the Api simulator, you can do the following:

```csharp
var certificate = simulator.Settings.Certificate;
```

* * *

## Retrieving Runtime Values

You can retrieve the following values when the simulator is running:

```csharp
int IApiSimulator.Port         // the actual port the simulator is running on
string IApiSimulator.Location  // the full url of the simulator in the form of http{s}://127.0.0.1:{port}
```

* * *

## Received Api Calls

You can retrieve the list of all received api calls during simulator run using:

```csharp
IReadOnlyList<ApiCall> IApiSimulator.ReceivedApiCalls
```

_Note: `ReceivedApiCalls` property is cleared every time the Api simulator starts._