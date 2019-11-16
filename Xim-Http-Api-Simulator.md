# Xim Http Api Simulator

_`Xim.Simulators.Api`_

A HTTP Api Simulator that can help you test your code in isolation, before it speaks to real Http Apis. Simulator runs in memory using `Microsoft.AspNetCore.Server.Kestrel` and thus does not rely on http.sys.

* * *

## Creating Api Simulator

To create a simulator, first add the required depndencies:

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

`ApiBuilder` has several methods to setup the API and uses fluent language:

```csharp
var simulator = builder
    .SetLoggerProvider(ILoggerProvider)      // sets the logger provider
    .SetCertificate(X509Certificate2)        // sets the host SSL certificate
    .SetPort(int)                            // sets the host port
    .SetJsonSettings(JsonSerializerOptions)  // sets json serializer settings
    .SetXmlSettings(XmlWriterSettings)       // sets xml serializer settings
    .SetHandler(string, ApiHandler)          // sets an api handler, call multiple times
    .SetDefaultHandler(ApiHandler)           // sets default api handler
    .Build()                                 // builds the simulator
```

* * *

## Registering Api Handlers

You can register Api handlers by calling the `SetHander` method or its overloads. The handler takes in a request in the form of `VERB /path` and returns an `ApiResponse`. Here are some examples:

```csharp
builder
    .SetHandler("GET /books/20145", ApiResponse.NotFound())
    .SetHandler("POST /books", () => ApiResponse.Ok())
    .SetHandler("GET /books/337", new Book { Id = 337, Title = "Willy the Great" })
    .SetHandler("PUT /books/1484", async () => {
        await Task.Delay(100); // simulate delay
        return new ApiResponse(409, "Conflict", body: Body.FromObject(new {
            error = "Resource already modified."
        }));
    })
    .SetHandler("GET /books/list.json", ctx => {
        var headers = Headers.FromString("x-custom-header: json\nx-version: 32");
        var testData = new [] {
            new Book { Id = 20145, Title = "Old Town" },
            new Book { Id = 337, Title = "Willy The Great" }
        };
        return ApiResponse.Ok(headers, Body.FromObject(testData));
    })
```

Api handlers also support simple templates in the form of `VERB /{var1}/{var2}` and you can map these to primitives or tuples:

```csharp
builder
    .SetHandler<int>("HEAD /authors/{id}", id => {
        return ApiResponse.Ok();
    })
    .SetHandler<(int Id, bool Disable)>("PUT /authors/{id}/{disable}", author => {
        if (author.Id == 7851 && author.Disable) return new ApiResponse(429);
        return ApiResponse.Ok();
    });
```

The default handler returns 404 Not Found. If you wish to change the default handler, use the `SetDefaultHandler(ApiHandler)` method.

* * *

## Starting and Stopping Simulator

Call `ISimulator.StartAsync()` or `ISimulator.StopAsync()` to start or stop the api simulator host. The simulator will run on the port specified by `SetPort(int)` method or on a random port if `0` is used.

```csharp
await simulator.StartAsync();
// ... test your code ...
await simulator.StopAsync();
```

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
IEnumerable<ApiCall> IApiSimulator.ReceivedApiCalls
```

_Note: `ReceivedApiCalls` property is cleared every time the Api simulator starts._