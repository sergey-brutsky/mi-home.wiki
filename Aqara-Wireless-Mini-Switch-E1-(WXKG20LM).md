# AqaraWirelessMiniSwitchCN2 (WXKG20LM)

Version 4.0 API. Namespace `MiHomeLib.Devices`.

## Gateway support

- [Multimode Gateway](./Multimode-Gateway), [Multimode Gateway 2 China](./Multimode-Gateway-2-China), [Global](./Multimode-Gateway-2-Global) and [Aqara Hub E1](./Aqara-Hub-E1-China) through Lumi MQTT Zigbee reports.

Registered model identifiers are `lumi.remote.acn007`.

## Receiving reports

Create the appropriate gateway using the linked setup page. Before discovery, subscribe with `gateway.OnDeviceDiscoveredAsync += device => AqaraWirelessMiniSwitchCN2WikiExample.OnDiscoveredAsync(device, "<device id>");`. Keep the gateway alive while listening. `DeviceId` is the SID for Gateway2 or DID for MQTT.

```csharp
using System;
using System.Threading.Tasks;
using MiHomeLib.Devices;

public static class AqaraWirelessMiniSwitchCN2WikiExample
{
    public static Task OnDiscoveredAsync(GatewaySubDeviceBase discovered, string deviceId)
    {
        if (discovered is not AqaraWirelessMiniSwitchCN2 device || device.DeviceId != deviceId)
            return Task.CompletedTask;

        Console.WriteLine(device);

        device.OnClickAsync += action =>
        {
            Console.WriteLine($"OnClickAsync received {action}");
            return Task.CompletedTask;
        };

        device.OnVoltageChangeAsync += change =>
        {
            Console.WriteLine($"Voltage changed from {change.Previous} to {change.Current} at {change.TimestampUtc:O}");
            return Task.CompletedTask;
        };

        device.OnBatteryStatusAsync += change =>
        {
            Console.WriteLine($"OnBatteryStatusAsync received {change.Current} at {change.TimestampUtc:O}");
            return Task.CompletedTask;
        };

        return Task.CompletedTask;
    }
}
```

Device properties hold received state. `LastTimeMessageReceived` is nullable UTC reception time, and `LastMessageSourceTimeUtc` is the source timestamp when supplied. These start as null. MQTT initial reads can fill available properties before discovery notification. Report availability depends on the gateway and firmware. For numeric fields, a default zero alone does not establish a valid reading.

## Device behavior

BatteryStatus is a reported status enum, while Voltage is measured in volts. OnBatteryStatusAsync passes the new status. This class uses MI-spec button events.

## Properties

- `float Voltage` — Battery voltage in volts; 0 until the first report.
- `AqaraWirelessMiniSwitchCN2.BatteryStatusType BatteryStatus` — Unknown until the first recognized battery status report.

## Events

- `Func<AqaraWirelessMiniSwitchCN2.ClickArg, Task> OnClickAsync` — Value of click type passed as a parameter
- `Func<ValueChange<float>, Task> OnVoltageChangeAsync` — Raised on every voltage report, including unchanged values. `Previous` holds the value before the report, `Current` the value after it, and `TimestampUtc` is the reception time.
- `Func<ValueChange<BatteryStatusType>, Task> OnBatteryStatusAsync` — Raised on every battery status report. Passes the new status, also available in BatteryStatus.

## Value types

- `ClickArg` values are `SingleClick = 1`, `DoubleClick = 2`, `LongPressClick = 3`.
- `BatteryStatusType` values are `Unknown = 0`, `Normal = 1`, `LowBattery = 2`.

[Wiki home](./Home) · [Release notes](./Release-Notes-4.0) · [Migration guide](./Migration-4.0)

## Calling from synchronous code

Synchronous methods were removed in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example connects to an MQTT gateway, discovers the devices and blocks on the asynchronous calls.

```csharp
var gateway = new MiHomeLib.MqttGateway.MultimodeGateway(ip, token);
gateway.DiscoverDevicesAsync().GetAwaiter().GetResult();
var device = gateway.GetDeviceById<AqaraWirelessMiniSwitchCN2>(did);
if (device is not null) Console.WriteLine(device.BatteryStatus);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
