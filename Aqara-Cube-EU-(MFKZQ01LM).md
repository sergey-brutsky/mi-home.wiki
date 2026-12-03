# AqaraCubeSensor (MFKZQ01LM)

Version 4.0 API. Namespace `MiHomeLib.Devices`.

## Gateway support

- [Xiaomi Gateway 2](./Xiaomi-Gateway-2) through its local Zigbee protocol.
- [Multimode Gateway](./Multimode-Gateway), [Multimode Gateway 2 China](./Multimode-Gateway-2-China), [Global](./Multimode-Gateway-2-Global) and [Aqara Hub E1](./Aqara-Hub-E1-China) through Lumi MQTT Zigbee reports.

Registered model identifiers are `sensor_cube.aqgl01`, `lumi.sensor_cube.aqgl01`, `lumi.sensor_cube`.

## Receiving reports

Create the appropriate gateway using the linked setup page. Before discovery, subscribe with `gateway.OnDeviceDiscoveredAsync += device => AqaraCubeSensorWikiExample.OnDiscoveredAsync(device, "<device id>");`. Keep the gateway alive while listening. `DeviceId` is the SID for Gateway2 or DID for MQTT.

```csharp
using System;
using System.Threading.Tasks;
using MiHomeLib.Devices;

public static class AqaraCubeSensorWikiExample
{
    public static Task OnDiscoveredAsync(GatewaySubDeviceBase discovered, string deviceId)
    {
        if (discovered is not AqaraCubeSensor device || device.DeviceId != deviceId)
            return Task.CompletedTask;

        Console.WriteLine(device);

        device.OnStatusChangedAsync += value =>
        {
            Console.WriteLine($"OnStatusChangedAsync received {value} — Status {device.Status}");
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

        return Task.CompletedTask;
    }
}
```

Device properties hold received state. `LastTimeMessageReceived` is nullable UTC reception time, and `LastMessageSourceTimeUtc` is the source timestamp when supplied. These start as null. MQTT initial reads can fill available properties before discovery notification. Report availability depends on the gateway and firmware. For numeric fields, a default zero alone does not establish a valid reading.

## Device behavior

The cube reports actions through OnStatusChangedAsync. For rotation, Rotate.Shift is the angle and Rotate.Value is the reported rotation time. The current action is also available in Status.

## Properties

- `AqaraCubeSensor.CubeStatus Status` — The last action of the cube, Undefined until the first one
- `AqaraCubeSensor.CubeRotate Rotate` — The last rotation, set together with Rotated: Shift is the angle in degrees, Value the duration in milliseconds
- `float Voltage`.
- `byte BatteryPercent` — Reported by Lumi MQTT gateways only, always 0 on Xiaomi Gateway 2

## Events

- `Func<AqaraCubeSensor.CubeStatus, Task> OnStatusChangedAsync` — Raised on every action of the cube, the action is passed as an argument
- `Func<ValueChange<float>, Task> OnVoltageChangeAsync` — Raised on every report of the voltage, even if the value has not changed. `Previous` is the value before the report, `Current` is the value after it and `TimestampUtc` is the reception time
- `Func<ValueChange<byte>, Task> OnBatteryPercentChangeAsync` — Raised on every report of the battery percent, even if the value has not changed. `Previous` is the value before the report, `Current` is the value after it and `TimestampUtc` is the reception time

## Value types

- `CubeStatus` values are `Undefined = 0`, `Rotated = 1`, `Move = 2`, `Flip90 = 3`, `Flip180 = 4`, `TapTwice = 5`, `ShakeAir = 6`, `Swing = 7`, `Alert = 8`, `FreeFall = 9`.
- `CubeRotate` contains `short Shift`, `short Value`.

[Wiki home](./Home) · [Release notes](./Release-Notes-4.0) · [Migration guide](./Migration-4.0)

## Calling from synchronous code

Synchronous methods were removed in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example creates a Gateway 2 connection, discovers the devices and blocks on the asynchronous calls.

```csharp
var gateway = new MiHomeLib.XiaomiGateway2.XiaomiGateway2(ip, token);
gateway.DiscoverDevicesAsync().GetAwaiter().GetResult();
var device = gateway.GetDeviceById<AqaraCubeSensor>(did);
if (device is not null) Console.WriteLine(device.Voltage);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
