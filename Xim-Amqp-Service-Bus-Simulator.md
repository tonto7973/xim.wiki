_`Xim.Simulators.ServiceBus`_

A Service Bus Simulator that can help you test your code in isolation, before it speaks to real Service Bus. Simulator runs in memory using `AMQPNetLite` and supports only **AMQP** protocol.

## Installation

```
PM> Install-Package Xim.Simulators.ServiceBus
```

* * *

## Creating Service Bus Simulator

To create a simulator, first add the required dependencies:

```csharp
using Xim;
using Xim.Simulators.ServiceBus;
```

Then, create a simulation:

```csharp
using (var simulation = Simulation.Create())
{
    // ...
```

Finally, you will need a builder to build the simulator. Service bus simulator builder can be created by calling `AddServiceBus` extension method from the `Xim.Simulators.ServiceBus` namespace on the simulation instance:

```csharp
var builder = simulation.AddServiceBus();
```

`ServiceBusBuilder` has several methods to setup the simulator and uses fluent language:

```csharp
var simulator = builder
    .SetLoggerProvider(ILoggerProvider)      // sets the logger provider
    .SetCertificate(X509Certificate2)        // sets the host SSL certificate
    .SetPort(int)                            // sets the host port
    .AddTopic(Topic)                         // adds a topic with subscriptions
    .AddQueue(Queue)                         // adds a queue
    .Build();                                // builds the simulator
```

* * *

## Queues, Topics and Subscriptions

To setup queues or topics with subscriptions, use `ServiceBusBuilder`'s `AddQueue` or `AddTopic` method:

```csharp
builder
    // add queues
    .AddQueue("sbq-queue1")
    .AddQueue(new Queue("sb-queue2"))
    // add topics with subscriptions
    .AddTopic("sbt-topic1", new [] { "sub-a", "sub-b" })
    .AddTopic(new Topic("sbt-topic1", new Subscription("sub-c"), new Subscription("sub-d")));
```

* * *

## Starting and Stopping Simulator

Call `ISimulator.StartAsync()` and `ISimulator.StopAsync()` to start and stop the service bus simulator host. The simulator will run on the port specified by `SetPort(int)` method or, if `0` is used, on one of the default ports - secure `5671`, or non-secure `5672`. If the default ports are already taken, the simulator will try to use a random port. You can get the actual port the simulator is running on by querying the `IApiSimulator.Port` property.

```csharp
await simulator.StartAsync();
// ... test your code ...
await simulator.StopAsync();
```

Call `ISimulator.Abort()` to abort the running simulator (synchronously).

```csharp
simulator.Abort();
```

* * *

## Retrieving Simulator Settings

Use `IServiceBusSimulator.Settings` to retrieve settings used to build the simulator.

I.e. to retrieve the certificate used to build the Service Bus simulator, you can do the following:

```csharp
var certificate = simulator.Settings.Certificate;
```

* * *

## Retrieving Runtime Values

You can retrieve the following values when the simulator is running:

```csharp
int IServiceBusSimulator.Port                // the actual port the simulator is running on
string IServiceBusSimulator.Location         // the full address of the simulator in the form of amqp{s}://127.0.0.1:{port}
string IServiceBusSimulator.ConnectionString // the connection string required to connect to the simulator, i.e. "Endpoint=sb://127.0.0.1:5671;SharedAccessKeyName=all;SharedAccessKey=CLwo3FQ3S39Z4pFOQDefaiUd1dSsli4XOAj3Y9Uh1E=;TransportType=Amqp"
```

* * *

## Sending Messages to Topics and Queues

When the simulator is running, you can send messages to topics and queues using `IQueue.Post` or `ITopic.Post`. The post method will return a reference to the message delivery.

```csharp
var delivery = simulator.Queues["sbq-1"].Post(message);
```

You can then call `WaitAsync` on the delivery objet to wait for the delivery to be processed:

```csharp
var processed = await delivery.WaitAsync(TimeSpan.FromSeconds(2));
```

You can also inspect the `IDelivery.Result` property of a queue or subscription to check the result of the process.

```csharp
if (delivery.Result == DeliveryResult.Abandoned)
{
    // ...
}
```

* * *

## Reading Received Messages

To retrieve the list of messages processed (received or posted), use the `Deliveries` property of a Topic or a Queue.

```csharp
var deliveries = simulator.Queues["sbq-1"].Deliveries;
```

This will list all deliveries with messages processed when the simulator was running.