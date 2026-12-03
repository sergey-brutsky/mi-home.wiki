# XiaomiHoneywellSmokeDetector (JTYJ-GD-01LM/BW)

Version 4.0 API. Namespace `MiHomeLib.Devices`.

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

        device.OnSmokeDensityChangeAsync += change =>
        {
            Console.WriteLine($"SmokeDensity changed from {change.Previous} to {change.Current} at {change.TimestampUtc:O}");
            return Task.CompletedTask;
        };

        device.OnSmokeSensitivityModeChangedAsync += value =>
        {
            Console.WriteLine($"OnSmokeSensitivityModeChangedAsync received {value}");
            return Task.CompletedTask;
        };

        device.OnVoltageChangeAsync += change =>
        {
            Console.WriteLine($"Voltage changed from {change.Previous} to {change.Current} at {change.TimestampUtc:O}");
            return Task.CompletedTask;
        };

        device.OnLinkQualityChangeAsync += change =>
        {
            Console.WriteLine($"LinkQuality changed from {change.Previous} to {change.Current} at {change.TimestampUtc:O}");
            return Task.CompletedTask;
        };

        device.OnChipTemperatureChangeAsync += change =>
        {
            Console.WriteLine($"ChipTemperature changed from {change.Previous} to {change.Current} at {change.TimestampUtc:O}");
            return Task.CompletedTask;
        };

        return Task.CompletedTask;
    }
}
```

Device properties hold received state. `LastTimeMessageReceived` is nullable UTC reception time, and `LastMessageSourceTimeUtc` is the source timestamp when supplied. These start as null. MQTT initial reads can fill available properties before discovery notification. Report availability depends on the gateway and firmware. For numeric fields, a default zero alone does not establish a valid reading.

Ordinary control methods complete after transport submission. Device state follows incoming reports. Explicit confirmed methods wait for matching device acknowledgements as described below.

## Device behavior

SmokeDensity is an integer firmware value. Its physical unit is not established here. OnSmokeDensityChangeAsync carries `Previous` and `Current`. OnSmokeSensitivityModeChangedAsync passes the new sensitivity mode. Sensitivity writes and self-test commands require Lumi MQTT.

## Properties

- `bool Alarm` — True while the detector reports smoke
- `int SmokeDensity` — Smoke density as the detector reports it, 0 until the first report
- `float Voltage` — Reported by Xiaomi Gateway 2 always, by Lumi MQTT gateways only if the detector sends it
- `byte LinkQuality` — Reported by Lumi MQTT gateways only, always 0 on Xiaomi Gateway 2
- `byte ChipTemperature` — Reported by Lumi MQTT gateways only, always 0 on Xiaomi Gateway 2

## Events

- `Func<Task> OnAlarmAsync` — Raised when the detector reports smoke
- `Func<Task> OnAlarmStoppedAsync` — Raised when the detector reports there is no smoke (anymore)
- `Func<ValueChange<int>, Task> OnSmokeDensityChangeAsync` — Raised on every report of the smoke density, even if the value has not changed. `Previous` is the value before the report, `Current` is the value after it and `TimestampUtc` is the reception time
- `Func<XiaomiHoneywellSmokeDetector.SensitivityMode, Task> OnSmokeSensitivityModeChangedAsync` — Raised when Lumi MQTT gateways report the sensitivity mode, the new mode is passed as an argument
- `Func<ValueChange<float>, Task> OnVoltageChangeAsync` — Raised on every report of the voltage, even if the value has not changed. `Previous` is the value before the report, `Current` is the value after it and `TimestampUtc` is the reception time
- `Func<ValueChange<byte>, Task> OnLinkQualityChangeAsync` — Raised on every report of the link quality, even if the value has not changed. `Previous` is the value before the report, `Current` is the value after it and `TimestampUtc` is the reception time
- `Func<ValueChange<byte>, Task> OnChipTemperatureChangeAsync` — Raised on every report of the chip temperature, even if the value has not changed. `Previous` is the value before the report, `Current` is the value after it and `TimestampUtc` is the reception time

## Methods

All methods are asynchronous and accept an optional `CancellationToken`. Synchronous methods were removed in 4.0.

- `Task SetSensitivityAsync(XiaomiHoneywellSmokeDetector.SensitivityMode mode, CancellationToken cancellationToken = default)` — Supported by Lumi MQTT gateways only.
- `Task RunSelfTestAsync(CancellationToken cancellationToken = default)` — Supported by Lumi MQTT gateways only.

## Value types

- `SensitivityMode` values are `NoSmoke = 67174400`, `LowSmoke = 67239936`, `MiddleSmoke = 67305472`.

[Wiki home](./Home) · [Release notes](./Release-Notes-4.0) · [Migration guide](./Migration-4.0)

## Calling from synchronous code

Synchronous methods were removed in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example builds the objects it needs and blocks on the asynchronous calls. The property shows the latest state received from the gateway.

```csharp
var gateway = new MiHomeLib.XiaomiGateway2.XiaomiGateway2(ip, token);
gateway.DiscoverDevicesAsync().GetAwaiter().GetResult();
var device = gateway.GetDeviceById<XiaomiHoneywellSmokeDetector>(did);
if (device is null) return;
device.RunSelfTestAsync().GetAwaiter().GetResult();
var value = device.Alarm;
Console.WriteLine(value);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
