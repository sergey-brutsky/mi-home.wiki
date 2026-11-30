# Migration to MiHomeLib 4.0

This is a draft for the upcoming 4.0 release. The **4.0** examples describe the planned API. Upgrade to 3.5 first and address its deprecation warnings, then update constructors and information reads, event handlers, and nullable references.

## B0. Start from the 3.5 bridge

| 3.x | 4.0 |
| --- | --- |
| 3.5 keeps the old members and reports deprecation warnings | Members marked obsolete in 3.5 are removed or made internal |

```sh
# Bridge
dotnet add package MiHomeLib --version 3.5.0
# After 4.0 is released
dotnet add package MiHomeLib --version 4.0.0
```

## B1. Obsolete members

| 3.x | 4.0 |
| --- | --- |
| `PowerOn()` and other synchronous methods | Use the corresponding `Async` methods |
| `StatusLeft`, `StatusRight`, door and button `Status` | `LeftChannel`, `RightChannel`, `Contact`, `LastClick` |
| `SensivityState`, `SensivityMode`, `SetSensivity(Async)`, and `OnSmokeSensivityModeChanged` | Correctly spelled `Sensitivity` members |
| Opple `WirelesSwitch` type names and `Sound.PoliceСar1/2` with a Cyrillic letter | `WirelessSwitch` type names and `PoliceCar1/2` with an ASCII C |
| `GetDeviceByDid<T>` and gateway-specific `SetLoggerFactory` | `GetDeviceById<T>` and `MiHomeLogging.SetLoggerFactory` or the gateway options |
| `MotionDate` | `MotionDateUtc`. Use `MotionDateUtc?.ToLocalTime()` when displaying the local time |
| Synchronous device discovery helpers and `SendMessageRepeated` | `MiioDiscovery.DiscoverAsync` and the device's asynchronous API |

```csharp
// 3.x
plug.PowerOn();
// 4.0
await plug.PowerOnAsync(cancellationToken);
```

If the calling code must stay synchronous, call `plug.PowerOnAsync().GetAwaiter().GetResult()`. On 3.5, users of `TreatWarningsAsErrors` can migrate their calls or explicitly allow the `MIHOME0001` and `CS0618` deprecation warnings during the transition.

## B2. Custom MIoT devices

| 3.x | 4.0 |
| --- | --- |
| Built-in devices, gateway types and transport-based extension points | `MiotGenericDevice` is the extension point for custom MIoT devices |
| Custom code builds requests through protected helpers and transports | Use protected `GetPropertyAsync`, `SetPropertyAsync`, and `CallActionAsync` |

```csharp
// 3.x
public sealed class MyPlug(IMiioTransport transport) : MiotGenericDevice("", transport, 0)
{
    public bool GetPower() => bool.Parse(GetMiotProperty(2, 1));
}
```

```csharp
// Planned 4.0
public sealed class MyPlug(MiioDeviceOptions options) : MiotGenericDevice(options)
{
    public Task<bool> GetPowerAsync(CancellationToken cancellationToken = default) =>
        GetPropertyAsync(2, 1, bool.Parse, cancellationToken);
}
```

## B3. Construction and device information

| 3.x | 4.0 |
| --- | --- |
| Long gateway constructors | Use the short constructor or pass the corresponding options object |
| Construction may query `miIO.info` and connect to MQTT | The first operation that needs a connection establishes it. MQTT gateways also offer `ConnectAsync` |
| `Mac`, `FirmwareVersion`, `Wifi`, and related instance properties | Read a fresh `MiioDeviceInfo` with `GetInfoAsync` |

```csharp
// 3.x
using var gateway3 = new MultimodeGateway(ip, token, did, 1883, loggerFactory);
Console.WriteLine(gateway3.FirmwareVersion);

// 3.5 and 4.0
await using var gateway = new MultimodeGateway(new MqttGatewayOptions
{
    Ip = ip, Token = token, Did = did, LoggerFactory = loggerFactory
});
Console.WriteLine((await gateway.GetInfoAsync()).FirmwareVersion);
```

## B4. State-change events

| 3.x | 4.0 |
| --- | --- |
| A state event passes an old value or no value | The affected events pass `ValueChange<T>` with `Previous`, `Current`, and `TimestampUtc` |
| Event names and report frequency | Unchanged |
| Button presses and other action notifications | Keep their event arguments |

```csharp
// 3.x
sensor.OnTemperatureChangeAsync += previous =>
{
    Console.WriteLine($"{previous} -> {sensor.Temperature}");
    return Task.CompletedTask;
};
// Planned 4.0
sensor.OnTemperatureChangeAsync += change =>
{
    Console.WriteLine($"{change.Previous} -> {change.Current} at {change.TimestampUtc:O}");
    return Task.CompletedTask;
};
```

## B5. Cancellation

| 3.x | 4.0 |
| --- | --- |
| Selecting an overload to supply a cancellation token | Async operations accept a final optional `CancellationToken`. `DisposeAsync` keeps its interface signature |
| Fire-and-forget device commands | Cancellation is checked before sending |

```csharp
// 3.x
await plug.PowerOnAsync();
// Planned 4.0
await plug.PowerOnAsync(cancellationToken);
```

## B6. Collections and radio channels

| 3.x | 4.0 |
| --- | --- |
| `List<GatewaySubDeviceBase>` from `GetDevices()` | `IReadOnlyList<GatewaySubDeviceBase>`. Copy it to modify the collection |
| Mutable `RadioChannel` class | `RadioChannel(int Id, string Url, int Type)` record |
| Dual-wall-switch channels report string values | Channel events report typed state changes |

```csharp
// 3.x
List<GatewaySubDeviceBase> devices = gateway.GetDevices();
// Planned 4.0
IReadOnlyList<GatewaySubDeviceBase> devices = gateway.GetDevices();
var editable = devices.ToList();
```

## B7. Public API inventory

| 3.x | 4.0 |
| --- | --- |
| Legacy members still compile and report deprecation warnings | Rebuild against 4.0 to identify APIs that require the replacements above |

```sh
dotnet build -c Release
```

The final public API inventory will be reviewed against the released 4.0 package.

## B8. Nullable references

| 3.x | 4.0 |
| --- | --- |
| The compiler may not flag that a device lookup returned null | A missing device is represented by a nullable reference. Check for null before using it |
| Required options are validated at construction | `Ip` and `Token` are annotated as non-null and are still validated at construction |

```csharp
// 3.x
var plug = gateway.GetDeviceById<XiaomiMiSmartPowerPlugCN>(deviceId);
// 4.0
if (gateway.GetDeviceById<XiaomiMiSmartPowerPlugCN>(deviceId) is { } device)
    await device.PowerOnAsync(cancellationToken);
```

## B9. Documentation examples

| 3.x | 4.0 |
| --- | --- |
| Device examples include migration snippets | The published examples are checked against the 4.0 API |

```sh
dotnet test MiHomeUnitTests --filter FullyQualifiedName~DocumentationSamplesTests
```

## B10. Release and Worker Service

| 3.x | 4.0 |
| --- | --- |
| A Worker Service may schedule gateway construction separately to avoid blocking | Construct gateways directly and await the discovery that needs the connection |

```csharp
// 3.x
await using var gateway3 = await Task.Run(() => new MultimodeGateway(options), stoppingToken);
// Planned 4.0
await using var gateway = new MultimodeGateway(options);
await gateway.DiscoverDevicesAsync(stoppingToken);
```

The [Worker Service guide](Worker-Service) will be updated for 4.0. Supported targets remain .NET Standard 2.0, .NET Framework 4.6.1 and 4.6.2, and .NET 10.
