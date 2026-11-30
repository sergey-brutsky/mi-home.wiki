# AqaraOppleFourButtonsWirelesSwitch (WXCJKG12LM)

Version 3.0 API. Namespace `MiHomeLib.Devices`.

## Gateway support

- [Multimode Gateway](./Multimode-Gateway), [Multimode Gateway 2 China](./Multimode-Gateway-2-China), [Global](./Multimode-Gateway-2-Global) and [Aqara Hub E1](./Aqara-Hub-E1-China) through Lumi MQTT Zigbee reports.

Registered model identifiers are `lumi.remote.b486opcn01`.

## Receiving reports

Create the appropriate gateway using the linked setup page. Before discovery, subscribe with `gateway.OnDeviceDiscoveredAsync += device => AqaraOppleFourButtonsWirelesSwitchWikiExample.OnDiscoveredAsync(device, "<device id>");`. Keep the gateway alive while listening. `DeviceId` is the SID for Gateway2 or DID for MQTT.

```csharp
using System;
using System.Threading.Tasks;
using MiHomeLib.Devices;

public static class AqaraOppleFourButtonsWirelesSwitchWikiExample
{
    public static Task OnDiscoveredAsync(GatewaySubDeviceBase discovered, string deviceId)
    {
        if (discovered is not AqaraOppleFourButtonsWirelesSwitch device || device.DeviceId != deviceId)
            return Task.CompletedTask;

        Console.WriteLine(device);

        device.OnButton1ClickAsync += action =>
        {
            Console.WriteLine($"OnButton1ClickAsync received {action}");
            return Task.CompletedTask;
        };

        device.OnButton2ClickAsync += action =>
        {
            Console.WriteLine($"OnButton2ClickAsync received {action}");
            return Task.CompletedTask;
        };

        device.OnButton3ClickAsync += action =>
        {
            Console.WriteLine($"OnButton3ClickAsync received {action}");
            return Task.CompletedTask;
        };

        device.OnButton4ClickAsync += action =>
        {
            Console.WriteLine($"OnButton4ClickAsync received {action}");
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

The four-button class derives from AqaraOppleWirelesSwitch. Buttons 1 through 4 each have a dedicated click event. Pair it as a wireless remote. Actual button mappings still require physical verification for the target firmware.

## Properties

- `float Voltage`.
- `byte BatteryPercent` — Reported by Lumi MQTT gateways only, always 0 on Xiaomi Gateway 2
- `byte LinkQuality` — Reported by Lumi MQTT gateways only, always 0 on Xiaomi Gateway 2
- `byte ChipTemperature` — Reported by Lumi MQTT gateways only, always 0 on Xiaomi Gateway 2

## Events

- `Func<AqaraOppleWirelesSwitch.ClickArg, Task> OnButton1ClickAsync` — Raised for each supported click report from button 1.
- `Func<AqaraOppleWirelesSwitch.ClickArg, Task> OnButton2ClickAsync` — Raised for each supported click report from button 2.
- `Func<AqaraOppleWirelesSwitch.ClickArg, Task> OnButton3ClickAsync` — Raised for each supported click report from button 3.
- `Func<AqaraOppleWirelesSwitch.ClickArg, Task> OnButton4ClickAsync` — Raised for each supported click report from button 4.
- `Func<float, Task> OnVoltageChangeAsync` — Raised on every report of the voltage, even if the value has not changed. The previous value is passed as an argument, the new one is in Voltage
- `Func<byte, Task> OnBatteryPercentChangeAsync` — Raised on every report of the battery percent, even if the value has not changed. The previous value is passed as an argument, the new one is in BatteryPercent
- `Func<byte, Task> OnLinkQualityChangeAsync` — Raised on every report of the link quality, even if the value has not changed. The previous value is passed as an argument, the new one is in LinkQuality
- `Func<byte, Task> OnChipTemperatureChangeAsync` — Raised on every report of the chip temperature, even if the value has not changed. The previous value is passed as an argument, the new one is in ChipTemperature

## Value types

- `AqaraOppleWirelesSwitch.ClickArg` values are `SingleClick = 1`, `DoubleClick = 2`, `TripleClick = 3`, `LongPressHold = 16`, `LongPressRelease = 17`.

[Wiki home](./Home) · [Release notes](./Release-Notes-3.0) · [Migration guide](./Migration-3.0)

## Calling from synchronous code

Synchronous gateway discovery is obsolete in MiHomeLib 3.5 and is scheduled for removal in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example assumes a configured compatible `gateway` and the device's identifier in `deviceId`.

```csharp
gateway.DiscoverDevicesAsync().GetAwaiter().GetResult();
var device = gateway.GetDeviceById<AqaraOppleFourButtonsWirelessSwitch>(deviceId);
if (device is not null) Console.WriteLine(device.BatteryPercent);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
