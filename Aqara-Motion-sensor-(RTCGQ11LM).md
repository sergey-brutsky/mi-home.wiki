# AqaraSmartHumanBodySensor (RTCGQ11LM)

Version 4.0 API. Namespace `MiHomeLib.Devices`.

## Gateway support

- [Xiaomi Gateway 2](./Xiaomi-Gateway-2) through its local Zigbee protocol.
- [Multimode Gateway](./Multimode-Gateway), [Multimode Gateway 2 China](./Multimode-Gateway-2-China), [Global](./Multimode-Gateway-2-Global) and [Aqara Hub E1](./Aqara-Hub-E1-China) through Lumi MQTT Zigbee reports.

Registered model identifiers are `sensor_motion.aq2`, `lumi.sensor_motion.aq2`.

## Receiving reports

Create the appropriate gateway using the linked setup page. Before discovery, subscribe with `gateway.OnDeviceDiscoveredAsync += device => AqaraSmartHumanBodySensorWikiExample.OnDiscoveredAsync(device, "<device id>");`. Keep the gateway alive while listening. `DeviceId` is the SID for Gateway2 or DID for MQTT.

```csharp
using System;
using System.Threading.Tasks;
using MiHomeLib.Devices;

public static class AqaraSmartHumanBodySensorWikiExample
{
    public static Task OnDiscoveredAsync(GatewaySubDeviceBase discovered, string deviceId)
    {
        if (discovered is not AqaraSmartHumanBodySensor device || device.DeviceId != deviceId)
            return Task.CompletedTask;

        Console.WriteLine(device);

        device.OnLuxChangeAsync += change =>
        {
            Console.WriteLine($"Lux changed from {change.Previous} to {change.Current} at {change.TimestampUtc:O}");
            return Task.CompletedTask;
        };

        device.OnMotionAsync += () =>
        {
            Console.WriteLine($"OnMotionAsync — MotionDateUtc {device.MotionDateUtc}");
            return Task.CompletedTask;
        };

        device.OnNoMotionAsync += seconds =>
        {
            Console.WriteLine($"OnNoMotionAsync received {seconds}");
            return Task.CompletedTask;
        };

        device.OnVoltageChangeAsync += change =>
        {
            Console.WriteLine($"Voltage changed from {change.Previous} to {change.Current} at {change.TimestampUtc:O}");
            return Task.CompletedTask;
        };

        device.OnBatteryPercentChangeAsync += change =>
        {
            Console.WriteLine($"BatteryPercent changed from {change.Previous} to {change.Current} at {change.TimestampUtc:O}");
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

## Device behavior

Lux is illuminance in lux. MotionDateUtc is the UTC timestamp of the last motion report. MQTT no-motion timers start before the motion callback and restart on each motion. The periods are 60, 120, 180, 300, 600 and 1800 seconds. Gateway2 supplies no-motion reports itself.

## Properties

- `int Lux` — Illuminance in lux, 0 until the first report
- `DateTime? MotionDateUtc` — UTC reception time of the last motion report, null until the first one
- `float Voltage`.
- `byte BatteryPercent` — Reported by Lumi MQTT gateways only, always 0 on Xiaomi Gateway 2
- `byte LinkQuality` — Reported by Lumi MQTT gateways only, always 0 on Xiaomi Gateway 2
- `byte ChipTemperature` — Reported by Lumi MQTT gateways only, always 0 on Xiaomi Gateway 2

## Events

- `Func<ValueChange<int>, Task> OnLuxChangeAsync` — Raised on every report of the illuminance, even if the value has not changed. `Previous` is the value before the report, `Current` is the value after it and `TimestampUtc` is the reception time
- `Func<Task> OnMotionAsync` — Raised when the sensor detects motion
- `Func<int, Task> OnNoMotionAsync` — Raised when there has been no motion for one of the NoMotionPeriods, the period in seconds is passed as an argument. After a motion it is raised once for every period, as long as there is no new motion. Works the same way on every gateway
- `Func<ValueChange<float>, Task> OnVoltageChangeAsync` — Raised on every report of the voltage, even if the value has not changed. `Previous` is the value before the report, `Current` is the value after it and `TimestampUtc` is the reception time
- `Func<ValueChange<byte>, Task> OnBatteryPercentChangeAsync` — Raised on every report of the battery percent, even if the value has not changed. `Previous` is the value before the report, `Current` is the value after it and `TimestampUtc` is the reception time
- `Func<ValueChange<byte>, Task> OnLinkQualityChangeAsync` — Raised on every report of the link quality, even if the value has not changed. `Previous` is the value before the report, `Current` is the value after it and `TimestampUtc` is the reception time
- `Func<ValueChange<byte>, Task> OnChipTemperatureChangeAsync` — Raised on every report of the chip temperature, even if the value has not changed. `Previous` is the value before the report, `Current` is the value after it and `TimestampUtc` is the reception time

[Wiki home](./Home) · [Release notes](./Release-Notes-4.0) · [Migration guide](./Migration-4.0)

## Calling from synchronous code

Synchronous methods were removed in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example assumes an initialized compatible `gateway` and a `deviceId`.

```csharp
var gateway = new MiHomeLib.XiaomiGateway2.XiaomiGateway2(ip, token);
gateway.DiscoverDevicesAsync().GetAwaiter().GetResult();
var device = gateway.GetDeviceById<AqaraSmartHumanBodySensor>(did);
if (device is not null)
    Console.WriteLine(device.MotionDateUtc);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
