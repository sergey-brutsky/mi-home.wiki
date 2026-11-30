# XiaomiMiSmartPowerPlugCN (ZNCZ02LM)

Version 3.0 API. Namespace `MiHomeLib.Devices`.

## Gateway support

- [Xiaomi Gateway 2](./Xiaomi-Gateway-2) through its local Zigbee protocol.
- [Multimode Gateway](./Multimode-Gateway), [Multimode Gateway 2 China](./Multimode-Gateway-2-China), [Global](./Multimode-Gateway-2-Global) and [Aqara Hub E1](./Aqara-Hub-E1-China) through Lumi MQTT Zigbee reports.

Registered model identifiers are `plug`, `lumi.plug`.

## Receiving reports

Create the appropriate gateway using the linked setup page. Before discovery, subscribe with `gateway.OnDeviceDiscoveredAsync += device => XiaomiMiSmartPowerPlugCNWikiExample.OnDiscoveredAsync(device, "<device id>");`. Keep the gateway alive while listening. `DeviceId` is the SID for Gateway2 or DID for MQTT.

```csharp
using System;
using System.Threading.Tasks;
using MiHomeLib.Devices;

public static class XiaomiMiSmartPowerPlugCNWikiExample
{
    public static Task OnDiscoveredAsync(GatewaySubDeviceBase discovered, string deviceId)
    {
        if (discovered is not XiaomiMiSmartPowerPlugCN device || device.DeviceId != deviceId)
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

        device.OnLinkQualityChangeAsync += previous =>
        {
            var current = device.LinkQuality;
            Console.WriteLine($"LinkQuality changed from {previous} to {current}");
            return Task.CompletedTask;
        };

        device.OnChipTemperatureChangeAsync += previous =>
        {
            var current = device.ChipTemperature;
            Console.WriteLine($"ChipTemperature changed from {previous} to {current}");
            return Task.CompletedTask;
        };

        return Task.CompletedTask;
    }
}
```

Device properties hold received state. `LastTimeMessageReceived` is nullable UTC reception time, and `LastMessageSourceTimeUtc` is the source timestamp when supplied. These start as null. MQTT initial reads can fill available properties before discovery notification. Report availability depends on the gateway and firmware. For numeric fields, a default zero alone does not establish a valid reading.

Ordinary control methods complete after transport submission. Device state follows incoming reports. Explicit confirmed methods wait for matching device acknowledgements as described below.

## Device behavior

Gateway2 power control retrieves the developer key on demand. Enable the gateway's development mode for subdevice writes. [Gateway2 setup](./Xiaomi-Gateway-2)

PowerOn/PowerOff and their Async versions work with the attached supported transport. Power-memory, charging-protection and LED settings are Lumi MQTT operations. Charging protection switches power off after low load is detected according to the device's firmware. LED night mode covers 21:00 to 09:00.

SetStateConfirmedAsync waits for a matching device write_ack through the built-in Lumi MQTT transport. Timeout or connection loss means the outcome is unknown, and the write is sent once. Unsupported transports throw NotSupportedException. Device state is updated by reports.

LoadPower is in watts. PowerConsumed retains the reported energy counter representation, which requires unit verification.

## Properties

- `XiaomiMiSmartPowerPlugCN.PlugState State`.
- `float LoadPower` — Load power in watts
- `int MaxPower` — Read by Lumi MQTT gateways at discovery, always 0 on Xiaomi Gateway 2
- `int PowerConsumed` — Consumed energy as Xiaomi Gateway 2 reports it, always 0 on Lumi MQTT gateways
- `int Inuse` — 1 when a load is connected, as Xiaomi Gateway 2 reports it, always 0 on Lumi MQTT gateways
- `float Voltage` — Reported by Xiaomi Gateway 2 only, always 0 on Lumi MQTT gateways
- `byte LinkQuality` — Reported by Lumi MQTT gateways only, always 0 on Xiaomi Gateway 2
- `byte ChipTemperature` — Reported by Lumi MQTT gateways only, always 0 on Xiaomi Gateway 2

## Events

- `Func<Task> OnStateChangeAsync` — Raised when the plug is turned on or off, only when the state really changes. The new state is in State
- `Func<float, Task> OnLoadPowerChangeAsync` — Raised on every report of the load power, even if the value has not changed. The previous value is passed as an argument, the new one is in LoadPower
- `Func<byte, Task> OnLinkQualityChangeAsync` — Raised on every report of the link quality, even if the value has not changed. The previous value is passed as an argument, the new one is in LinkQuality
- `Func<byte, Task> OnChipTemperatureChangeAsync` — Raised on every report of the chip temperature, even if the value has not changed. The previous value is passed as an argument, the new one is in ChipTemperature

## Command example

Calling this helper sends the illustrated command or settings to the selected device.

```csharp
using System.Threading.Tasks;
using MiHomeLib.Devices;

public static class XiaomiMiSmartPowerPlugCNControlWikiExample
{
    public static Task TurnOffConfirmedAsync(XiaomiMiSmartPowerPlugCN plug) =>
        plug.SetStateConfirmedAsync(XiaomiMiSmartPowerPlugCN.PlugState.Off);
}
```

## Methods

Async counterparts perform the same operation and return a Task or Task result. Synchronous methods wait for the operation to finish.

- `void PowerOn()`. Async counterpart `PowerOnAsync`.
- `void SetStateConfirmed(XiaomiMiSmartPowerPlugCN.PlugState state)` — Sets power through Lumi MQTT and waits for a matching device write_ack. A timeout means the outcome is unknown. Async counterpart `SetStateConfirmedAsync`.
- `void PowerOff()`. Async counterpart `PowerOffAsync`.
- `void ToggleState()`. Async counterpart `ToggleStateAsync`.
- `void SetPowerMemoryState(XiaomiMiSmartPowerPlugCN.PowerMemoryState state)` — Supported by Lumi MQTT gateways only Async counterpart `SetPowerMemoryStateAsync`.
- `void SetChargeProtection(XiaomiMiSmartPowerPlugCN.ChargeProtect state)` — Supported by Lumi MQTT gateways only Async counterpart `SetChargeProtectionAsync`.
- `void SetLedState(XiaomiMiSmartPowerPlugCN.LedState state)` — Supported by Lumi MQTT gateways only Async counterpart `SetLedStateAsync`.

## Value types

- `PlugState` values are `Off = 0`, `On = 1`.
- `PowerMemoryState` values are `PowerOff = 0`, `Previous = 1`.
- `ChargeProtect` values are `Off = 0`, `On = 1`.
- `LedState` values are `TurnOffAtNightTime = 0`, `AlwaysOn = 1`.

[Wiki home](./Home) · [Release notes](./Release-Notes-3.0) · [Migration guide](./Migration-3.0)

## Calling from synchronous code

Synchronous methods are obsolete in MiHomeLib 3.5 and are scheduled for removal in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example assumes an initialized `XiaomiMiSmartPowerPlugCN` named `device`. The property shows the latest state received from the gateway.

```csharp
device.PowerOnAsync().GetAwaiter().GetResult();
var value = device.State;
Console.WriteLine(value);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
