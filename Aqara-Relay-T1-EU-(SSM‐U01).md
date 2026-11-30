# AqaraT1WithNeutral (SSM-U01)

Version 3.0 API. Namespace `MiHomeLib.Devices`.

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

        device.OnStateChangeAsync += () =>
        {
            Console.WriteLine($"OnStateChangeAsync — State {device.State}");
            return Task.CompletedTask;
        };

        device.OnLoadPowerChangeAsync += previous =>
        {
            var current = device.LoadPower;
            Console.WriteLine($"LoadPower changed from {previous} to {current}");
            return Task.CompletedTask;
        };

        device.OnPowerConsumptionChangeAsync += previous =>
        {
            var current = device.PowerConsumption;
            Console.WriteLine($"PowerConsumption changed from {previous} to {current}");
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

- `Func<Task> OnStateChangeAsync` — Raised only when the relay state changes. The new state is in State.
- `Func<float, Task> OnLoadPowerChangeAsync` — Raised on every report, including unchanged values. Passes the previous value in watts; the new value is in LoadPower.
- `Func<float, Task> OnPowerConsumptionChangeAsync` — Raised on every report, including unchanged values. Passes the previous value in kWh; the new value is in PowerConsumption.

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

Async counterparts perform the same operation and return a Task or Task result. Synchronous methods wait for the operation to finish.

- `void PowerOn()`. Async counterpart `PowerOnAsync`.
- `void PowerOff()`. Async counterpart `PowerOffAsync`.
- `void ToggleState()`. Async counterpart `ToggleStateAsync`.
- `void SetPowerMemoryState(AqaraT1WithNeutral.PowerMemoryState state)`. Async counterpart `SetPowerMemoryStateAsync`.
- `void SetPowerMode(AqaraT1WithNeutral.PowerMode mode)`. Async counterpart `SetPowerModeAsync`.
- `void SetPowerOverloadThreshold(int threshold)` — Sets the power-overload threshold. Async counterpart `SetPowerOverloadThresholdAsync`.

## Value types

- `RelayState` values are `Off = 0`, `On = 1`, `Unknown = -1`.
- `PowerMemoryState` values are `PowerOff = 0`, `Previous = 1`.
- `PowerMode` values are `Momentary = 1`, `Toggle = 2`.

[Wiki home](./Home) · [Release notes](./Release-Notes-3.0) · [Migration guide](./Migration-3.0)

## Calling from synchronous code

Synchronous methods are obsolete in MiHomeLib 3.5 and are scheduled for removal in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example assumes an initialized `AqaraT1WithNeutral` named `device`. The property shows the latest state received from the gateway.

```csharp
device.PowerOnAsync().GetAwaiter().GetResult();
var value = device.State;
Console.WriteLine(value);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
