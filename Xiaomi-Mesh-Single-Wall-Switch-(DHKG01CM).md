# XiaomiMeshWallSwitchSingleOpen (DHKG01CM)

Version 4.0 API. Namespace `MiHomeLib.Devices`.

## Gateway support

- [Multimode Gateway](./Multimode-Gateway), [Multimode Gateway 2 China](./Multimode-Gateway-2-China) and [Global](./Multimode-Gateway-2-Global) through BLE Mesh. Gateway2 and Aqara Hub E1 do not provide this Mesh path.

Registered model identifiers are `zimi.switch.dhkg01` (PDID 1945).

## Receiving reports

Create the appropriate gateway using the linked setup page. Before discovery, subscribe with `gateway.OnDeviceDiscoveredAsync += device => XiaomiMeshWallSwitchSingleOpenWikiExample.OnDiscoveredAsync(device, "<device id>");`. Keep the gateway alive while listening. `DeviceId` is the SID for Gateway2 or DID for MQTT.

```csharp
using System;
using System.Threading.Tasks;
using MiHomeLib.Devices;

public static class XiaomiMeshWallSwitchSingleOpenWikiExample
{
    public static Task OnDiscoveredAsync(GatewaySubDeviceBase discovered, string deviceId)
    {
        if (discovered is not XiaomiMeshWallSwitchSingleOpen device || device.DeviceId != deviceId)
            return Task.CompletedTask;

        Console.WriteLine(device);

        device.OnStateChangeAsync += change =>
        {
            Console.WriteLine($"OnStateChangeAsync {change.Previous} -> {change.Current} at {change.TimestampUtc:O}");
            return Task.CompletedTask;
        };

        device.OnClickAsync += () =>
        {
            Console.WriteLine("OnClickAsync");
            return Task.CompletedTask;
        };

        device.OnIndicatorLightChangeAsync += change =>
        {
            Console.WriteLine($"OnIndicatorLightChangeAsync {change.Previous} -> {change.Current} at {change.TimestampUtc:O}");
            return Task.CompletedTask;
        };

        return Task.CompletedTask;
    }
}
```

Device properties hold received state. `LastTimeMessageReceived` is nullable UTC reception time, and `LastMessageSourceTimeUtc` is the source timestamp when supplied. These start as null. MQTT initial reads can fill available properties before discovery notification. Report availability depends on the gateway and firmware. For numeric fields, a default zero alone does not establish a valid reading.

Ordinary control methods complete after transport submission. Device state follows incoming reports. Explicit confirmed methods wait for matching device acknowledgements as described below.

## Device behavior

Mesh DID is a numeric identifier string. Power, wireless mode and indicator-light commands are published through miio/command. Their completion means transport submission. These use a different protocol path from the confirmed Zigbee writes.

WirelessOnly mode makes the physical button report clicks without controlling the load. WiredAndWireless allows local button and remote load control. Boolean state properties contain defaults until reports arrive.

## Properties

- `string Mac`.
- `bool IsTurnedOn` — Current state of the switch, updated from properties_changed reports
- `bool IsIndicatorLightEnabled` — Indicator light state, updated from properties_changed reports. False until the device reports it

## Events

- `Func<ValueChange<bool>, Task> OnStateChangeAsync` — Raised on every state report, including unchanged values. `Previous` and `Current` carry the value before and after the report; `TimestampUtc` is the reception time.
- `Func<Task> OnClickAsync` — Physical click on the switch button
- `Func<ValueChange<bool>, Task> OnIndicatorLightChangeAsync` — Raised on every indicator report, including unchanged values. `Previous` and `Current` carry the value before and after the report; `TimestampUtc` is the reception time.

## Command example

Calling this helper sends the illustrated command or settings to the selected device.

```csharp
using System.Threading.Tasks;
using MiHomeLib.Devices;

public static class XiaomiMeshWallSwitchSingleOpenControlWikiExample
{
    public static Task ConfigureWirelessAsync(XiaomiMeshWallSwitchSingleOpen device) =>
        device.SetModeAsync(XiaomiMeshWallSwitchSingleOpen.WirelessMode.WirelessOnly);
}
```

## Methods

All methods are asynchronous and accept an optional `CancellationToken`. Synchronous methods were removed in 4.0.

- `Task TurnOnAsync(CancellationToken cancellationToken = default)` — Turn the switch on.
- `Task TurnOffAsync(CancellationToken cancellationToken = default)` — Turn the switch off.
- `Task ToggleAsync(CancellationToken cancellationToken = default)` — Toggle the switch state through the toggle service (write-only property, value 1).
- `Task SetModeAsync(XiaomiMeshWallSwitchSingleOpen.WirelessMode mode, CancellationToken cancellationToken = default)` — Wired and wireless mode: wireless only disables the physical wall switch.
- `Task SetIndicatorLightAsync(bool enabled, CancellationToken cancellationToken = default)` — Turn the indicator light on or off.
- `Task SetPowerChangeValueAsync(XiaomiMeshWallSwitchSingleOpen.PowerChangeValue value, CancellationToken cancellationToken = default)` — Set the value of the power-change service (write-only).

## Value types

- `WirelessMode` values are `WiredAndWireless = 0`, `WirelessOnly = 1`.
- `PowerChangeValue` values are `Value15 = 0`, `Value20 = 1`, `Value25 = 2`.

[Wiki home](./Home) · [Release notes](./Release-Notes-4.0) · [Migration guide](./Migration-4.0)

## Calling from synchronous code

Synchronous methods were removed in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example builds the objects it needs and blocks on the asynchronous calls. The property shows the latest state received from the gateway.

```csharp
var gateway = new MiHomeLib.MqttGateway.MultimodeGateway(ip, token);
gateway.DiscoverDevicesAsync().GetAwaiter().GetResult();
var device = gateway.GetDeviceById<XiaomiMeshWallSwitchSingleOpen>(did);
if (device is null) return;
device.TurnOnAsync().GetAwaiter().GetResult();
var value = device.IsTurnedOn;
Console.WriteLine(value);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
