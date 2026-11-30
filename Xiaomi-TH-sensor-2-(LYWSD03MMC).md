# XiaomiBluetoothHygrothermograph2 (LYWSD03MMC)

Version 3.0 API. Namespace `MiHomeLib.Devices`.

## Gateway support

- [Multimode Gateway](./Multimode-Gateway), [Multimode Gateway 2 China](./Multimode-Gateway-2-China) and [Global](./Multimode-Gateway-2-Global) through BLE reports. Gateway2 and Aqara Hub E1 do not provide this BLE path.

Registered model identifiers are `miaomiaoce.sensor_ht` (PDID 1371).

## Receiving reports

Create the appropriate gateway using the linked setup page. Before discovery, subscribe with `gateway.OnDeviceDiscoveredAsync += device => XiaomiBluetoothHygrothermograph2WikiExample.OnDiscoveredAsync(device, "<device id>");`. Keep the gateway alive while listening. `DeviceId` is the SID for Gateway2 or DID for MQTT.

```csharp
using System;
using System.Threading.Tasks;
using MiHomeLib.Devices;

public static class XiaomiBluetoothHygrothermograph2WikiExample
{
    public static Task OnDiscoveredAsync(GatewaySubDeviceBase discovered, string deviceId)
    {
        if (discovered is not XiaomiBluetoothHygrothermograph2 device || device.DeviceId != deviceId)
            return Task.CompletedTask;

        Console.WriteLine(device);

        device.OnTemperatureChangeAsync += previous =>
        {
            var current = device.Temperature;
            Console.WriteLine($"Temperature changed from {previous} to {current}");
            return Task.CompletedTask;
        };

        device.OnHumidityChangeAsync += previous =>
        {
            var current = device.Humidity;
            Console.WriteLine($"Humidity changed from {previous} to {current}");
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

Temperature is in degrees Celsius, humidity is a percentage and BatteryPercent is a percentage. The device sends BLE broadcasts; initialization does not read live measurements.

## Properties

- `string Mac`.
- `float Temperature`.
- `float Humidity`.
- `byte BatteryPercent`.

## Events

- `Func<float, Task> OnTemperatureChangeAsync` — Raised on every report of the temperature, even if the value has not changed. The previous value is passed as an argument, the new one is in Temperature
- `Func<float, Task> OnHumidityChangeAsync` — Raised on every report of the relative humidity, even if the value has not changed. The previous value is passed as an argument, the new one is in Humidity
- `Func<byte, Task> OnBatteryPercentChangeAsync` — Raised on every report of the battery percent, even if the value has not changed. The previous value is passed as an argument, the new one is in BatteryPercent

[Wiki home](./Home) · [Release notes](./Release-Notes-3.0) · [Migration guide](./Migration-3.0)

## Calling from synchronous code

Synchronous gateway discovery is obsolete in MiHomeLib 3.5 and is scheduled for removal in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example assumes a configured compatible `gateway` and the device's identifier in `deviceId`.

```csharp
gateway.DiscoverDevicesAsync().GetAwaiter().GetResult();
var device = gateway.GetDeviceById<XiaomiBluetoothHygrothermograph2>(deviceId);
if (device is not null) Console.WriteLine(device.Temperature);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
