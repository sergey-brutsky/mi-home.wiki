# XiaomiHoneywellSmokeDetector (JTYJ-GD-01LM/BW)

Version 3.0 API. Namespace `MiHomeLib.Devices`.

## Gateway support

- [Xiaomi Gateway 2](./Xiaomi-Gateway-2) through its local Zigbee protocol.
- [Multimode Gateway](./Multimode-Gateway), [Multimode Gateway 2 China](./Multimode-Gateway-2-China), [Global](./Multimode-Gateway-2-Global) and [Aqara Hub E1](./Aqara-Hub-E1-China) through Lumi MQTT Zigbee reports.

Registered model identifiers are `smoke`, `lumi.sensor_smoke`.

## Receiving reports

Create the appropriate gateway using the linked setup page. Before discovery, subscribe with `gateway.OnDeviceDiscoveredAsync += device => XiaomiHoneywellSmokeDetectorWikiExample.OnDiscoveredAsync(device, "<device id>");`. Keep the gateway alive while listening. `DeviceId` is the SID for Gateway2 or DID for MQTT.

```csharp
using System;
using System.Threading.Tasks;
using MiHomeLib.Devices;

public static class XiaomiHoneywellSmokeDetectorWikiExample
{
    public static Task OnDiscoveredAsync(GatewaySubDeviceBase discovered, string deviceId)
    {
        if (discovered is not XiaomiHoneywellSmokeDetector device || device.DeviceId != deviceId)
            return Task.CompletedTask;

        Console.WriteLine(device);

        device.OnAlarmAsync += () =>
        {
            Console.WriteLine($"OnAlarmAsync — Alarm {device.Alarm}");
            return Task.CompletedTask;
        };

        device.OnAlarmStoppedAsync += () =>
        {
            Console.WriteLine($"OnAlarmStoppedAsync — Alarm {device.Alarm}");
            return Task.CompletedTask;
        };

        device.OnSmokeDensityChangeAsync += previous =>
        {
            var current = device.SmokeDensity;
            Console.WriteLine($"SmokeDensity changed from {previous} to {current}");
            return Task.CompletedTask;
        };

        device.OnSmokeSensivityModeChanged += value =>
        {
            Console.WriteLine($"OnSmokeSensivityModeChanged received {value}");
            return Task.CompletedTask;
        };

        device.OnVoltageChangeAsync += previous =>
        {
            var current = device.Voltage;
            Console.WriteLine($"Voltage changed from {previous} to {current}");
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

SmokeDensity is an integer firmware value. Its physical unit is not established here. OnSmokeDensityChangeAsync passes the previous value. OnSmokeSensivityModeChanged passes the new sensitivity mode. Sensitivity writes and self-test commands require Lumi MQTT.

## Properties

- `bool Alarm` — True while the detector reports smoke
- `int SmokeDensity` — Smoke density as the detector reports it, 0 until the first report
- `float Voltage` — Reported by Xiaomi Gateway 2 always, by Lumi MQTT gateways only if the detector sends it
- `byte LinkQuality` — Reported by Lumi MQTT gateways only, always 0 on Xiaomi Gateway 2
- `byte ChipTemperature` — Reported by Lumi MQTT gateways only, always 0 on Xiaomi Gateway 2

## Events

- `Func<Task> OnAlarmAsync` — Raised when the detector reports smoke
- `Func<Task> OnAlarmStoppedAsync` — Raised when the detector reports there is no smoke (anymore)
- `Func<int, Task> OnSmokeDensityChangeAsync` — Raised on every report of the smoke density, even if the value has not changed. The previous value is passed as an argument, the new one is in SmokeDensity
- `Func<XiaomiHoneywellSmokeDetector.SensivityMode, Task> OnSmokeSensivityModeChanged` — Raised when Lumi MQTT gateways report the sensitivity mode, the new mode is passed as an argument
- `Func<float, Task> OnVoltageChangeAsync` — Raised on every report of the voltage, even if the value has not changed. The previous value is passed as an argument, the new one is in Voltage
- `Func<byte, Task> OnLinkQualityChangeAsync` — Raised on every report of the link quality, even if the value has not changed. The previous value is passed as an argument, the new one is in LinkQuality
- `Func<byte, Task> OnChipTemperatureChangeAsync` — Raised on every report of the chip temperature, even if the value has not changed. The previous value is passed as an argument, the new one is in ChipTemperature

## Methods

Async counterparts perform the same operation and return a Task or Task result. Synchronous methods wait for the operation to finish.

- `void SetSensivity(XiaomiHoneywellSmokeDetector.SensivityMode mode)` — Supported by Lumi MQTT gateways only Async counterpart `SetSensivityAsync`.
- `void RunSelfTest()` — Supported by Lumi MQTT gateways only Async counterpart `RunSelfTestAsync`.

## Value types

- `SensivityMode` values are `NoSmoke = 67174400`, `LowSmoke = 67239936`, `MiddleSmoke = 67305472`.

[Wiki home](./Home) · [Release notes](./Release-Notes-3.0) · [Migration guide](./Migration-3.0)

## Calling from synchronous code

Synchronous methods are obsolete in MiHomeLib 3.5 and are scheduled for removal in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example assumes an initialized `XiaomiHoneywellSmokeDetector` named `device`. The property shows the latest state received from the gateway.

```csharp
device.RunSelfTestAsync().GetAwaiter().GetResult();
var value = device.Alarm;
Console.WriteLine(value);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
