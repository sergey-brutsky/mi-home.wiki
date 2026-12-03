# XiaomiDoorWindowSensor2 (MCCGQ02HL)

Version 4.0 API. Namespace `MiHomeLib.Devices`.

## Gateway support

- [Multimode Gateway](./Multimode-Gateway), [Multimode Gateway 2 China](./Multimode-Gateway-2-China) and [Global](./Multimode-Gateway-2-Global) through BLE reports. Gateway2 and Aqara Hub E1 do not provide this BLE path.

Registered model identifiers are `isa.magnet.dw2hl` (PDID 2443).

## Receiving reports

Create the appropriate gateway using the linked setup page. Before discovery, subscribe with `gateway.OnDeviceDiscoveredAsync += device => XiaomiDoorWindowSensor2WikiExample.OnDiscoveredAsync(device, "<device id>");`. Keep the gateway alive while listening. `DeviceId` is the SID for Gateway2 or DID for MQTT.

```csharp
using System;
using System.Threading.Tasks;
using MiHomeLib.Devices;

public static class XiaomiDoorWindowSensor2WikiExample
{
    public static Task OnDiscoveredAsync(GatewaySubDeviceBase discovered, string deviceId)
    {
        if (discovered is not XiaomiDoorWindowSensor2 device || device.DeviceId != deviceId)
            return Task.CompletedTask;

        Console.WriteLine(device);

        device.OnBatteryPercentChangeAsync += change =>
        {
            Console.WriteLine($"BatteryPercent changed from {change.Previous} to {change.Current} at {change.TimestampUtc:O}");
            return Task.CompletedTask;
        };

        device.OnContactChangeAsync += change =>
        {
            Console.WriteLine($"Contact changed from {change.Previous} to {change.Current} at {change.TimestampUtc:O}");
            return Task.CompletedTask;
        };

        device.OnLightChangeAsync += change =>
        {
            Console.WriteLine($"Light changed from {change.Previous} to {change.Current} at {change.TimestampUtc:O}");
            return Task.CompletedTask;
        };

        return Task.CompletedTask;
    }
}
```

Device properties hold received state. `LastTimeMessageReceived` is nullable UTC reception time, and `LastMessageSourceTimeUtc` is the source timestamp when supplied. These start as null. MQTT initial reads can fill available properties before discovery notification. Report availability depends on the gateway and firmware. For numeric fields, a default zero alone does not establish a valid reading.

Live BLE readings arrive through broadcasts. Selected fields in `ToString()` display `Unknown` until first received, while numeric properties can still contain defaults. Subscribe to individual measurement events to establish initial values.

## Device behavior

Contact and Light start as Unknown. The NotClosedAfterConfiguredTimeout state is supplied by the sensor; this class does not provide a timeout-setting command.

## Properties

- `string Mac`.
- `byte BatteryPercent`.
- `XiaomiDoorWindowSensor2.ContactState Contact`.
- `XiaomiDoorWindowSensor2.LightState Light`.

## Events

- `Func<ValueChange<byte>, Task> OnBatteryPercentChangeAsync` — Raised on every battery report, including unchanged values. `Previous` holds the value before the report, `Current` the value after it, and `TimestampUtc` is the reception time.
- `Func<ValueChange<ContactState>, Task> OnContactChangeAsync` — Raised only when contact changes. `Previous` holds the value before the report, `Current` the value after it, and `TimestampUtc` is the reception time.
- `Func<ValueChange<LightState>, Task> OnLightChangeAsync` — Raised only when light changes. `Previous` holds the value before the report, `Current` the value after it, and `TimestampUtc` is the reception time.

## Value types

- `ContactState` values are `Open = 0`, `Closed = 1`, `NotClosedAfterConfiguredTimeout = 2`, `Unknown = -1`.
- `LightState` values are `NoLight = 0`, `LightDiscovered = 1`, `Unknown = -1`.

[Wiki home](./Home) · [Release notes](./Release-Notes-4.0) · [Migration guide](./Migration-4.0)

## Calling from synchronous code

Synchronous methods were removed in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example connects to an MQTT gateway, discovers the devices and blocks on the asynchronous calls.

```csharp
var gateway = new MiHomeLib.MqttGateway.MultimodeGateway(ip, token);
gateway.DiscoverDevicesAsync().GetAwaiter().GetResult();
var device = gateway.GetDeviceById<XiaomiDoorWindowSensor2>(did);
if (device is not null) Console.WriteLine(device.Contact);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
