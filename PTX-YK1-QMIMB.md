# PtxWirelessSwitchBle (PTX-YK1-QMIMB)

Version 4.0 API. Namespace `MiHomeLib.Devices`.

## Gateway support

- [Multimode Gateway](./Multimode-Gateway), [Multimode Gateway 2 China](./Multimode-Gateway-2-China) and [Global](./Multimode-Gateway-2-Global) through BLE reports. Gateway2 and Aqara Hub E1 do not provide this BLE path.

Registered model identifiers are `090615.remote.btsw1` (PDID 14523).

## Receiving reports

Create the appropriate gateway using the linked setup page. Before discovery, subscribe with `gateway.OnDeviceDiscoveredAsync += device => PtxWirelessSwitchBleWikiExample.OnDiscoveredAsync(device, "<device id>");`. Keep the gateway alive while listening. `DeviceId` is the SID for Gateway2 or DID for MQTT.

```csharp
using System;
using System.Threading.Tasks;
using MiHomeLib.Devices;

public static class PtxWirelessSwitchBleWikiExample
{
    public static Task OnDiscoveredAsync(GatewaySubDeviceBase discovered, string deviceId)
    {
        if (discovered is not PtxWirelessSwitchBle device || device.DeviceId != deviceId)
            return Task.CompletedTask;

        Console.WriteLine(device);

        device.OnClickAsync += action =>
        {
            Console.WriteLine($"OnClickAsync received {action}");
            return Task.CompletedTask;
        };

        device.OnLowBatteryAsync += () =>
        {
            Console.WriteLine("OnLowBatteryAsync");
            return Task.CompletedTask;
        };

        return Task.CompletedTask;
    }
}
```

Device properties hold received state. `LastTimeMessageReceived` is nullable UTC reception time, and `LastMessageSourceTimeUtc` is the source timestamp when supplied. These start as null. MQTT initial reads can fill available properties before discovery notification. Report availability depends on the gateway and firmware. For numeric fields, a default zero alone does not establish a valid reading.

## Device behavior

OnLowBatteryAsync is the available battery indication. The public API exposes click actions and low-battery notifications. LongPressClick corresponds to the long-press action reported by the device.

## Properties

- `string Mac`.

## Events

- `Func<PtxWirelessSwitchBle.ClickArg, Task> OnClickAsync` — Value of click type passed as a parameter
- `Func<Task> OnLowBatteryAsync` — Low battery event

## Value types

- `ClickArg` values are `SingleClick = 1012`, `DoubleClick = 1013`, `LongPressClick = 1014`.

[Wiki home](./Home) · [Release notes](./Release-Notes-4.0) · [Migration guide](./Migration-4.0)

## Calling from synchronous code

Synchronous methods were removed in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example connects to an MQTT gateway, discovers the devices and blocks on the asynchronous calls.

```csharp
var gateway = new MiHomeLib.MqttGateway.MultimodeGateway(ip, token);
gateway.DiscoverDevicesAsync().GetAwaiter().GetResult();
var device = gateway.GetDeviceById<PtxWirelessSwitchBle>(did);
if (device is not null) Console.WriteLine(device.Mac);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
