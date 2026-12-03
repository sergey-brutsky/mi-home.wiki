# AqaraT1WithNeutral (SSM-U01)

Version 4.0 API. Namespace `MiHomeLib.Devices`.

## Gateway support

- [Multimode Gateway](./Multimode-Gateway), [Multimode Gateway 2 China](./Multimode-Gateway-2-China), [Global](./Multimode-Gateway-2-Global) and [Aqara Hub E1](./Aqara-Hub-E1-China) through Lumi MQTT Zigbee reports.

Registered model identifiers are `lumi.switch.n0agl1`.

## Receiving reports

Create the appropriate gateway using the linked setup page. Before discovery, subscribe with `gateway.OnDeviceDiscoveredAsync += device => AqaraT1WithNeutralWikiExample.OnDiscoveredAsync(device, "<device id>");`. Keep the gateway alive while listening. `DeviceId` is the SID for Gateway2 or DID for MQTT.

```csharp
using System;
using System.Threading.Tasks;
using MiHomeLib.Devices;

public static class AqaraT1WithNeutralWikiExample
{
    public static Task OnDiscoveredAsync(GatewaySubDeviceBase discovered, string deviceId)
    {
        if (discovered is not AqaraT1WithNeutral device || device.DeviceId != deviceId)
            return Task.CompletedTask;

        Console.WriteLine(device);

        device.OnStateChangeAsync += change =>
        {
            Console.WriteLine($"OnStateChangeAsync — State {change.Current} at {change.TimestampUtc:O}");
            return Task.CompletedTask;
        };

        device.OnLoadPowerChangeAsync += change =>
        {
            Console.WriteLine($"LoadPower changed from {change.Previous} to {change.Current} at {change.TimestampUtc:O}");
            return Task.CompletedTask;
        };

        device.OnPowerConsumptionChangeAsync += change =>
        {
            Console.WriteLine($"PowerConsumption changed from {change.Previous} to {change.Current} at {change.TimestampUtc:O}");
            return Task.CompletedTask;
        };

        return Task.CompletedTask;
    }
}
```

Device properties hold received state. `LastTimeMessageReceived` is nullable UTC reception time, and `LastMessageSourceTimeUtc` is the source timestamp when supplied. These start as null. MQTT initial reads can fill available properties before discovery notification. Report availability depends on the gateway and firmware. For numeric fields, a default zero alone does not establish a valid reading.

Ordinary control methods complete after transport submission. Device state follows incoming reports. Explicit confirmed methods wait for matching device acknowledgements as described below.

## Device behavior

LoadPower is in watts and PowerConsumption is in kilowatt-hours. SetPowerOverloadThreshold accepts 0 to 2200 watts in the current implementation. Reaching the threshold can put the device in protection mode, requiring a physical button or external switch action to reset it.

The hardware check returned a successful write_rsp with the request ID followed by an independently numbered report. PowerOnAsync/PowerOffAsync complete after transport submission. Confirmed-write methods are currently provided for ZNCZ02LM and LLKZMK11LM.

## Properties

- `float LoadPower`.
- `float PowerConsumption`.
- `AqaraT1WithNeutral.RelayState State`.

## Events

- `Func<ValueChange<RelayState>, Task> OnStateChangeAsync` — Raised only when the relay state changes. `Current` holds the new state and `Previous` the state before the report.
- `Func<ValueChange<float>, Task> OnLoadPowerChangeAsync` — Raised on every report, including unchanged values. `Previous` and `Current` carry the values before and after the report; `TimestampUtc` is the reception time.
- `Func<ValueChange<float>, Task> OnPowerConsumptionChangeAsync` — Raised on every report, including unchanged values. `Previous` and `Current` carry the values before and after the report; `TimestampUtc` is the reception time.

## Command example

Calling this helper sends the illustrated command or settings to the selected device.

```csharp
using System.Threading.Tasks;
using MiHomeLib.Devices;

public static class AqaraT1WithNeutralControlWikiExample
{
    public static Task TurnOffAsync(AqaraT1WithNeutral relay) => relay.PowerOffAsync();
}
```

## Methods

All methods are asynchronous and accept an optional `CancellationToken`. Synchronous methods were removed in 4.0.

- `Task PowerOnAsync(CancellationToken cancellationToken = default)`.
- `Task PowerOffAsync(CancellationToken cancellationToken = default)`.
- `Task ToggleStateAsync(CancellationToken cancellationToken = default)`.
- `Task SetPowerMemoryStateAsync(AqaraT1WithNeutral.PowerMemoryState state, CancellationToken cancellationToken = default)`.
- `Task SetPowerModeAsync(AqaraT1WithNeutral.PowerMode mode, CancellationToken cancellationToken = default)`.
- `Task SetPowerOverloadThresholdAsync(int threshold, CancellationToken cancellationToken = default)` — Sets the power-overload threshold.

## Value types

- `RelayState` values are `Off = 0`, `On = 1`, `Unknown = -1`.
- `PowerMemoryState` values are `PowerOff = 0`, `Previous = 1`.
- `PowerMode` values are `Momentary = 1`, `Toggle = 2`.

[Wiki home](./Home) · [Release notes](./Release-Notes-4.0) · [Migration guide](./Migration-4.0)

## Calling from synchronous code

Synchronous methods were removed in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example builds the objects it needs and blocks on the asynchronous calls. The property shows the latest state received from the gateway.

```csharp
var gateway = new MiHomeLib.MqttGateway.MultimodeGateway(ip, token);
gateway.DiscoverDevicesAsync().GetAwaiter().GetResult();
var device = gateway.GetDeviceById<AqaraT1WithNeutral>(did);
if (device is null) return;
device.PowerOnAsync().GetAwaiter().GetResult();
var value = device.State;
Console.WriteLine(value);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
