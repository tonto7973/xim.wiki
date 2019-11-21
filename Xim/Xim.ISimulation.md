# ISimulation interface

Provides a mechanism to manage simulators.

```csharp
public interface ISimulation : IDisposable
```

## Members

| name | description |
| --- | --- |
| [Simulators](Xim.ISimulation.Simulators) { get; } | Gets an enumerable that can iterate through simulators attached to the simulation. |
| [StopAllAsync](Xim.ISimulation.StopAllAsync)() | Stops all attached simulators asynchronously. |

## See Also

* namespace [Xim](Xim)
