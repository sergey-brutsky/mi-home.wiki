# XiaomiSmartHumanBodySensor2 (RTCGQ02LM)

Version 4.0 API. Namespace `MiHomeLib.Devices`.

## Gateway support

- [Multimode Gateway](./Multimode-Gateway), [Multimode Gateway 2 China](./Multimode-Gateway-2-China) and [Global](./Multimode-Gateway-2-Global) through BLE reports. Gateway2 and Aqara Hub E1 do not provide this BLE path.

Registered model identifiers are `lumi.motion.bmgl01` (PDID 2701).

## Receiving reports

Create the appropriate gateway using the linked setup page. Before discovery, subscribe with `gateway.OnDeviceDiscoveredAsync += device => XiaomiSmartHumanBodySensor2WikiExample.OnDiscoveredAsync(device, "<device id>");`. Keep the gateway alive while listening. `DeviceId` is the SID for Gateway2 or DID for MQTT.

```csharp
using System;
using System.Threading.Tasks;
using MiHomeLib.Devices;

public static class XiaomiSmartHumanBodySensor2WikiExample
{
    public static Task OnDiscoveredAsync(GatewaySubDeviceBase discovered, string deviceId)
    {
        if (discovered is not XiaomiSmartHumanBodySensor2 device || device.DeviceId != deviceId)
            return Task.CompletedTask;

        Console.WriteLine(device);

        device.OnMotionDetectedAsync += change =>
        {
            Console.WriteLine($"Motion changed from {change.Previous} to {change.Current} at {change.TimestampUtc:O}");
            return Task.CompletedTask;
        };

        device.OnLightChangeAsync += change =>
        {
            Console.WriteLine($"Light changed from {change.Previous} to {change.Current} at {change.TimestampUtc:O}");
            return Task.CompletedTask;
        };

        device.OnNoMotionDetectedAsync += change =>
        {
            Console.WriteLine($"OnNoMotionDetectedAsync received {change.Current}");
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

Live BLE readings arrive through broadcasts. Selected fields in `ToString()` display `Unknown` until first received, while numeric properties can still contain defaults. Subscribe to individual measurement events to establish initial values.

## Device behavior

Motion and Light start as Unknown. OnMotionDetectedAsync and OnLightChangeAsync fire on a state change and pass the previous state. OnNoMotionDetectedAsync carries the reported idle duration. The named idle values are 120 and 300 seconds, and the implementation also forwards other reported numeric durations.

## Properties

- `XiaomiSmartHumanBodySensor2.MotionState Motion`.
- `XiaomiSmartHumanBodySensor2.LightState Light`.
- `string Mac`.
- `byte BatteryPercent`.

## Events

- `Func<ValueChange<MotionState>, Task> OnMotionDetectedAsync` — Raised only when the reported motion state changes. `Previous` holds the state before the report and `Current` the state after it.
- `Func<ValueChange<LightState>, Task> OnLightChangeAsync` — Raised only when light changes. `Previous` holds the state before the report and `Current` the state after it.
- `Func<ValueChange<NoMotionState>, Task> OnNoMotionDetectedAsync` — Raised on every idle-time report. `Current` carries the reported idle duration as a `NoMotionState` value.
- `Func<ValueChange<byte>, Task> OnBatteryPercentChangeAsync` — Raised on every battery report. `Previous` holds the value before the report, `Current` the value after it, and `TimestampUtc` is the reception time.

## Value types

- `MotionState` values are `MotionWithoutLight = 0`, `MotionWithLight = 100`, `Unknown = -1`.
- `NoMotionState` values are `Idle120Seconds = 120`, `Idle300Seconds = 300`.
- `LightState` values are `LightOff = 0`, `LightOn = 1`, `Unknown = -1`.

[Wiki home](./Home) · [Release notes](./Release-Notes-4.0) · [Migration guide](./Migration-4.0)

## Calling from synchronous code

Synchronous methods were removed in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example connects to an MQTT gateway, discovers the devices and blocks on the asynchronous calls.

```csharp
var gateway = new MiHomeLib.MqttGateway.MultimodeGateway(ip, token);
gateway.DiscoverDevicesAsync().GetAwaiter().GetResult();
var device = gateway.GetDeviceById<XiaomiSmartHumanBodySensor2>(did);
if (device is not null) Console.WriteLine(device.Motion);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
