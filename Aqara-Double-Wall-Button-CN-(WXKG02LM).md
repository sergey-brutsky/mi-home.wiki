# AqaraDualWallWirelessSwitch (WXKG02LM)

Version 4.0 API. Namespace `MiHomeLib.Devices`.

## Gateway support

- [Xiaomi Gateway 2](./Xiaomi-Gateway-2) through its local Zigbee protocol.
- [Multimode Gateway](./Multimode-Gateway), [Multimode Gateway 2 China](./Multimode-Gateway-2-China), [Global](./Multimode-Gateway-2-Global) and [Aqara Hub E1](./Aqara-Hub-E1-China) through Lumi MQTT Zigbee reports.

Registered model identifiers are `remote.b286acn01`, `lumi.remote.b286acn01`, `lumi.sensor_86sw2`, `lumi.sensor_86sw2.es1`.

## Receiving reports

Create the appropriate gateway using the linked setup page. Before discovery, subscribe with `gateway.OnDeviceDiscoveredAsync += device => AqaraDualWallWirelessSwitchWikiExample.OnDiscoveredAsync(device, "<device id>");`. Keep the gateway alive while listening. `DeviceId` is the SID for Gateway2 or DID for MQTT.

```csharp
using System;
using System.Threading.Tasks;
using MiHomeLib.Devices;

public static class AqaraDualWallWirelessSwitchWikiExample
{
    public static Task OnDiscoveredAsync(GatewaySubDeviceBase discovered, string deviceId)
    {
        if (discovered is not AqaraDualWallWirelessSwitch device || device.DeviceId != deviceId)
            return Task.CompletedTask;

        Console.WriteLine(device);

        device.OnButtonClickAsync += (button, action) =>
        {
            Console.WriteLine($"OnButtonClickAsync received {button}, {action}");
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

OnButtonClickAsync receives both the button and click type. This replaces the older separate left/right click events.

## Properties

- `float Voltage`.
- `byte BatteryPercent` — Reported by Lumi MQTT gateways only, always 0 on Xiaomi Gateway 2
- `bool BatteryLow` — True when Lumi MQTT gateways report a low battery, always false on Xiaomi Gateway 2
- `byte ChipTemperature` — Reported by Lumi MQTT gateways only, always 0 on Xiaomi Gateway 2

## Events

- `Func<AqaraDualWallWirelessSwitch.Button, AqaraDualWallWirelessSwitch.ClickArg, Task> OnButtonClickAsync` — Raised when a button is pressed, the button and the kind of the press are passed as arguments
- `Func<ValueChange<float>, Task> OnVoltageChangeAsync` — Raised on every report of the voltage, even if the value has not changed. `Previous` is the value before the report, `Current` is the value after it and `TimestampUtc` is the reception time
- `Func<ValueChange<byte>, Task> OnBatteryPercentChangeAsync` — Raised on every report of the battery percent, even if the value has not changed. `Previous` is the value before the report, `Current` is the value after it and `TimestampUtc` is the reception time
- `Func<ValueChange<byte>, Task> OnChipTemperatureChangeAsync` — Raised on every report of the chip temperature, even if the value has not changed. `Previous` is the value before the report, `Current` is the value after it and `TimestampUtc` is the reception time

## Value types

- `Button` values are `Left = 0`, `Right = 1`, `Both = 2`.
- `ClickArg` values are `SingleClick = 1`, `DoubleClick = 2`, `LongPressHold = 16`, `LongPressRelease = 17`.

[Wiki home](./Home) · [Release notes](./Release-Notes-4.0) · [Migration guide](./Migration-4.0)

## Calling from synchronous code

Synchronous methods were removed in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example creates a Gateway 2 connection, discovers the devices and blocks on the asynchronous calls.

```csharp
var gateway = new MiHomeLib.XiaomiGateway2.XiaomiGateway2(ip, token);
gateway.DiscoverDevicesAsync().GetAwaiter().GetResult();
var device = gateway.GetDeviceById<AqaraDualWallWirelessSwitch>(did);
if (device is not null) Console.WriteLine(device.Voltage);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
