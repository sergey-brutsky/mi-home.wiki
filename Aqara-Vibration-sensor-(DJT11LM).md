# AqaraVibrationSensor (DJT11LM)

Version 3.0 API. Namespace `MiHomeLib.Devices`.

## Gateway support

- [Xiaomi Gateway 2](./Xiaomi-Gateway-2) through its local Zigbee protocol.
- [Multimode Gateway](./Multimode-Gateway), [Multimode Gateway 2 China](./Multimode-Gateway-2-China), [Global](./Multimode-Gateway-2-Global) and [Aqara Hub E1](./Aqara-Hub-E1-China) through Lumi MQTT Zigbee reports.

Registered model identifiers are `vibration`, `lumi.vibration.aq1`.

## Receiving reports

Create the appropriate gateway using the linked setup page. Before discovery, subscribe with `gateway.OnDeviceDiscoveredAsync += device => AqaraVibrationSensorWikiExample.OnDiscoveredAsync(device, "<device id>");`. Keep the gateway alive while listening. `DeviceId` is the SID for Gateway2 or DID for MQTT.

```csharp
using System;
using System.Threading.Tasks;
using MiHomeLib.Devices;

public static class AqaraVibrationSensorWikiExample
{
    public static Task OnDiscoveredAsync(GatewaySubDeviceBase discovered, string deviceId)
    {
        if (discovered is not AqaraVibrationSensor device || device.DeviceId != deviceId)
            return Task.CompletedTask;

        Console.WriteLine(device);

        device.OnVibrationAsync += () =>
        {
            Console.WriteLine("OnVibrationAsync");
            return Task.CompletedTask;
        };

        device.OnTiltAsync += () =>
        {
            Console.WriteLine("OnTiltAsync");
            return Task.CompletedTask;
        };

        device.OnFreeFallAsync += () =>
        {
            Console.WriteLine("OnFreeFallAsync");
            return Task.CompletedTask;
        };

        device.OnFinalTiltAngleAsync += previous =>
        {
            var current = device.FinalTiltAngle;
            Console.WriteLine($"FinalTiltAngle changed from {previous} to {current}");
            return Task.CompletedTask;
        };

        device.OnCoordinatesChangeAsync += previous =>
        {
            var current = device.Coordinates;
            Console.WriteLine($"Coordinates changed from {previous} to {current}");
            return Task.CompletedTask;
        };

        device.OnBedActivityAsync += previous =>
        {
            var current = device.BedActivity;
            Console.WriteLine($"BedActivity changed from {previous} to {current}");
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

Ordinary control methods complete after transport submission. Device state follows incoming reports. Explicit confirmed methods wait for matching device acknowledgements as described below.

## Device behavior

Coordinates and OnCoordinatesChangeAsync are supported through Gateway2. The final tilt angle can arrive after a tilt event. Sensitivity changes are supported through Lumi MQTT. BedActivity retains the gateway's reported metric. [Background on bed activity](https://github.com/Danielhiversen/PyXiaomiGateway/issues/86#issuecomment-418135852)

## Properties

- `int FinalTiltAngle` — Tilt angle 0-180 after the last tilt, 0 until the first report
- `(int, int, int) Coordinates` — Sensor orientation reported by Xiaomi Gateway 2, (0, 0, 0) until the first report and on Lumi MQTT gateways
- `int BedActivity` — Bed activity 0-255. The vendor does not document it, see https://github.com/Danielhiversen/PyXiaomiGateway/issues/86#issuecomment-418135852
- `float Voltage`.
- `byte BatteryPercent` — Reported by Lumi MQTT gateways only, always 0 on Xiaomi Gateway 2
- `byte LinkQuality` — Reported by Lumi MQTT gateways only, always 0 on Xiaomi Gateway 2
- `byte ChipTemperature` — Reported by Lumi MQTT gateways only, always 0 on Xiaomi Gateway 2

## Events

- `Func<Task> OnVibrationAsync`.
- `Func<Task> OnTiltAsync`.
- `Func<Task> OnFreeFallAsync`.
- `Func<int, Task> OnFinalTiltAngleAsync` — Raised on every report of the tilt angle, even if the value has not changed. The previous value is passed as an argument, the new one is in FinalTiltAngle
- `Func<(int, int, int), Task> OnCoordinatesChangeAsync` — Raised on every report of the coordinates (Xiaomi Gateway 2 only), even if they have not changed. The previous value is passed as an argument, the new one is in Coordinates
- `Func<int, Task> OnBedActivityAsync` — Raised on every report of the bed activity, even if the value has not changed. The previous value is passed as an argument, the new one is in BedActivity
- `Func<float, Task> OnVoltageChangeAsync` — Raised on every report of the voltage, even if the value has not changed. The previous value is passed as an argument, the new one is in Voltage
- `Func<byte, Task> OnBatteryPercentChangeAsync` — Raised on every report of the battery percent, even if the value has not changed. The previous value is passed as an argument, the new one is in BatteryPercent
- `Func<byte, Task> OnLinkQualityChangeAsync` — Raised on every report of the link quality, even if the value has not changed. The previous value is passed as an argument, the new one is in LinkQuality
- `Func<byte, Task> OnChipTemperatureChangeAsync` — Raised on every report of the chip temperature, even if the value has not changed. The previous value is passed as an argument, the new one is in ChipTemperature

## Methods

Async counterparts perform the same operation and return a Task or Task result. Synchronous methods wait for the operation to finish.

- `void SetSensivity(AqaraVibrationSensor.SensivityState state)` — Supported by Lumi MQTT gateways only Async counterpart `SetSensivityAsync`.

## Value types

- `SensivityState` values are `High = 1`, `Middle = 11`, `Low = 21`.

[Wiki home](./Home) · [Release notes](./Release-Notes-3.0) · [Migration guide](./Migration-3.0)

## Calling from synchronous code

Synchronous methods are obsolete in MiHomeLib 3.5 and are scheduled for removal in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example assumes an initialized `AqaraVibrationSensor` named `device`. The property shows the latest state received from the gateway.

```csharp
device.SetSensitivityAsync(AqaraVibrationSensor.SensitivityState.Middle).GetAwaiter().GetResult();
var value = device.Voltage;
Console.WriteLine(value);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
