# AqaraWindowDoorSensor (MCCGQ11LM)

Version 3.0 API. Namespace `MiHomeLib.Devices`.

## Gateway support

- [Xiaomi Gateway 2](./Xiaomi-Gateway-2) through its local Zigbee protocol.
- [Multimode Gateway](./Multimode-Gateway), [Multimode Gateway 2 China](./Multimode-Gateway-2-China), [Global](./Multimode-Gateway-2-Global) and [Aqara Hub E1](./Aqara-Hub-E1-China) through Lumi MQTT Zigbee reports.

Registered model identifiers are `sensor_magnet.aq2`, `lumi.sensor_magnet.aq2`.

## Receiving reports

Create the appropriate gateway using the linked setup page. Before discovery, subscribe with `gateway.OnDeviceDiscoveredAsync += device => AqaraWindowDoorSensorWikiExample.OnDiscoveredAsync(device, "<device id>");`. Keep the gateway alive while listening. `DeviceId` is the SID for Gateway2 or DID for MQTT.

```csharp
using System;
using System.Threading.Tasks;
using MiHomeLib.Devices;

public static class AqaraWindowDoorSensorWikiExample
{
    public static Task OnDiscoveredAsync(GatewaySubDeviceBase discovered, string deviceId)
    {
        if (discovered is not AqaraWindowDoorSensor device || device.DeviceId != deviceId)
            return Task.CompletedTask;

        Console.WriteLine(device);

        device.OnOpenAsync += () =>
        {
            Console.WriteLine($"OnOpenAsync — Contact {device.Contact}");
            return Task.CompletedTask;
        };

        device.OnCloseAsync += () =>
        {
            Console.WriteLine($"OnCloseAsync — Contact {device.Contact}");
            return Task.CompletedTask;
        };

        device.OnContactChangedAsync += () =>
        {
            Console.WriteLine($"OnContactChangedAsync — Contact {device.Contact}");
            return Task.CompletedTask;
        };

        device.NotClosedFor1MinuteAsync += () =>
        {
            Console.WriteLine("NotClosedFor1MinuteAsync");
            return Task.CompletedTask;
        };

        device.NotClosedFor5MinutesAsync += () =>
        {
            Console.WriteLine("NotClosedFor5MinutesAsync");
            return Task.CompletedTask;
        };

        device.OnVoltageChangeAsync += previous =>
        {
            var current = device.Voltage;
            Console.WriteLine($"Voltage changed from {previous} to {current}");
            return Task.CompletedTask;
        };

        device.OnBatteryPercentChangeAsync += previous =>
        {
            var current = device.BatteryPercent;
            Console.WriteLine($"BatteryPercent changed from {previous} to {current}");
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

## Device behavior

Contact and Status hold the current contact state. OnContactChangedAsync fires on each contact report. NotClosedFor1MinuteAsync and NotClosedFor5MinutesAsync come from Gateway2 reports or local MQTT timers. Repeated open reports preserve the existing countdown.

## Properties

- `WindowDoorSensorBase.DoorWindowContactState Contact`.
- `string Status` — "open" or "close", null until the first contact report
- `float Voltage`.
- `byte BatteryPercent` — Reported by Lumi MQTT gateways only, always 0 on Xiaomi Gateway 2
- `byte LinkQuality` — Reported by Lumi MQTT gateways only, always 0 on Xiaomi Gateway 2
- `byte ChipTemperature` — Reported by Lumi MQTT gateways only, always 0 on Xiaomi Gateway 2

## Events

- `Func<Task> OnOpenAsync`.
- `Func<Task> OnCloseAsync`.
- `Func<Task> OnContactChangedAsync` — Raised on every contact report, together with OnOpenAsync or OnCloseAsync. The new state is in Contact
- `Func<Task> NotClosedFor1MinuteAsync` — Xiaomi Gateway 2 reports it itself, on Lumi MQTT gateways it is detected by a timer
- `Func<Task> NotClosedFor5MinutesAsync` — Xiaomi Gateway 2 reports it itself, on Lumi MQTT gateways it is detected by a timer
- `Func<float, Task> OnVoltageChangeAsync` — Raised on every report of the voltage, even if the value has not changed. The previous value is passed as an argument, the new one is in Voltage
- `Func<byte, Task> OnBatteryPercentChangeAsync` — Raised on every report of the battery percent, even if the value has not changed. The previous value is passed as an argument, the new one is in BatteryPercent
- `Func<byte, Task> OnLinkQualityChangeAsync` — Raised on every report of the link quality, even if the value has not changed. The previous value is passed as an argument, the new one is in LinkQuality
- `Func<byte, Task> OnChipTemperatureChangeAsync` — Raised on every report of the chip temperature, even if the value has not changed. The previous value is passed as an argument, the new one is in ChipTemperature

## Related value types

- `WindowDoorSensorBase.DoorWindowContactState` values are `Closed = 0`, `Opened = 1`.

[Wiki home](./Home) · [Release notes](./Release-Notes-3.0) · [Migration guide](./Migration-3.0)

## Calling from synchronous code

Synchronous gateway discovery is obsolete in MiHomeLib 3.5 and is scheduled for removal in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example assumes a configured compatible `gateway` and the device's identifier in `deviceId`.

```csharp
gateway.DiscoverDevicesAsync().GetAwaiter().GetResult();
var device = gateway.GetDeviceById<AqaraWindowDoorSensor>(deviceId);
if (device is not null) Console.WriteLine(device.Contact);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
