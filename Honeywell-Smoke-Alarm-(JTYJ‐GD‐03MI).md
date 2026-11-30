# XiaomiSmokeSensorGuard (JTYJ-GD-03MI)

Version 3.0 API. Namespace `MiHomeLib.Devices`.

## Gateway support

- [Multimode Gateway](./Multimode-Gateway), [Multimode Gateway 2 China](./Multimode-Gateway-2-China) and [Global](./Multimode-Gateway-2-Global) through BLE reports. Gateway2 and Aqara Hub E1 do not provide this BLE path.

Registered model identifiers are `lumi.sensor_smoke.mcn02` (PDID 2455).

## Receiving reports

Create the appropriate gateway using the linked setup page. Before discovery, subscribe with `gateway.OnDeviceDiscoveredAsync += device => XiaomiSmokeSensorGuardWikiExample.OnDiscoveredAsync(device, "<device id>");`. Keep the gateway alive while listening. `DeviceId` is the SID for Gateway2 or DID for MQTT.

```csharp
using System;
using System.Threading.Tasks;
using MiHomeLib.Devices;

public static class XiaomiSmokeSensorGuardWikiExample
{
    public static Task OnDiscoveredAsync(GatewaySubDeviceBase discovered, string deviceId)
    {
        if (discovered is not XiaomiSmokeSensorGuard device || device.DeviceId != deviceId)
            return Task.CompletedTask;

        Console.WriteLine(device);

        device.OnSmokeChangeAsync += previous =>
        {
            var current = device.Smoke;
            Console.WriteLine($"Smoke changed from {previous} to {current}");
            return Task.CompletedTask;
        };

        device.OnBatteryPercentChangeAsync += previous =>
        {
            var current = device.BatteryPercent;
            Console.WriteLine($"BatteryPercent changed from {previous} to {current}");
            return Task.CompletedTask;
        };

        return Task.CompletedTask;
    }
}
```

Device properties hold received state. `LastTimeMessageReceived` is nullable UTC reception time, and `LastMessageSourceTimeUtc` is the source timestamp when supplied. These start as null. MQTT initial reads can fill available properties before discovery notification. Report availability depends on the gateway and firmware. For numeric fields, a default zero alone does not establish a valid reading.

Live BLE readings arrive through broadcasts. Selected fields in `ToString()` display `Unknown` until first received, while numeric properties can still contain defaults. Subscribe to individual measurement events to establish initial values.

## Device behavior

Smoke starts as Unknown. The smoke event passes the previous state and fires when the reported state changes.

## Properties

- `string Mac`.
- `XiaomiSmokeSensorGuard.SmokeState Smoke`.
- `byte BatteryPercent`.

## Events

- `Func<XiaomiSmokeSensorGuard.SmokeState, Task> OnSmokeChangeAsync` — Raised only when the smoke state changes. Passes the previous state, the new state is in Smoke.
- `Func<byte, Task> OnBatteryPercentChangeAsync` — Raised on every battery report, including unchanged values. Passes the previous value, the new value is in BatteryPercent.

## Value types

- `SmokeState` values are `NoSmokeDetected = 0`, `SmokeDetected = 1`, `Unknown = -1`.

[Wiki home](./Home) · [Release notes](./Release-Notes-3.0) · [Migration guide](./Migration-3.0)

## Calling from synchronous code

Synchronous gateway discovery is obsolete in MiHomeLib 3.5 and is scheduled for removal in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example assumes a configured compatible `gateway` and the device's identifier in `deviceId`.

```csharp
gateway.DiscoverDevicesAsync().GetAwaiter().GetResult();
var device = gateway.GetDeviceById<XiaomiSmokeSensorGuard>(deviceId);
if (device is not null) Console.WriteLine(device.Smoke);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
