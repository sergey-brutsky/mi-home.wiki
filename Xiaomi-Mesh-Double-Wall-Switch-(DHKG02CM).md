# XiaomiMeshWallSwitchDoubleOpen (DHKG02CM)

Version 4.0 API. Namespace `MiHomeLib.Devices`.

The device is listed in the MIoT catalog as `DHKG02ZM`; some physical units are marked `DHKG02CM`.

## Gateway support

* [Multimode Gateway](./Multimode-Gateway), [Multimode Gateway 2 China](./Multimode-Gateway-2-China) and [Global](./Multimode-Gateway-2-Global) through BLE Mesh. Gateway2 and Aqara Hub E1 do not provide this Mesh path.

Registered model identifiers are `zimi.switch.dhkg02` (PDID 1946).

## Receiving reports

Create the appropriate gateway using the linked setup page. Before discovery, subscribe with `gateway.OnDeviceDiscoveredAsync += device => XiaomiMeshWallSwitchDoubleOpenWikiExample.OnDiscoveredAsync(device, "<device id>");`. Keep the gateway alive while listening. `DeviceId` is the SID for Gateway2 or DID for MQTT.

```csharp
using System;
using System.Threading.Tasks;
using MiHomeLib.Devices;

public static class XiaomiMeshWallSwitchDoubleOpenWikiExample
{
    public static Task OnDiscoveredAsync(GatewaySubDeviceBase discovered, string deviceId)
    {
        if (discovered is not XiaomiMeshWallSwitchDoubleOpen device || device.DeviceId != deviceId)
            return Task.CompletedTask;

        Console.WriteLine(device);

        device.OnStateChangeLeftAsync += change =>
        {
            Console.WriteLine($"Left state changed from {change.Previous} to {change.Current} at {change.TimestampUtc:O}");
            return Task.CompletedTask;
        };

        device.OnStateChangeRightAsync += change =>
        {
            Console.WriteLine($"Right state changed from {change.Previous} to {change.Current} at {change.TimestampUtc:O}");
            return Task.CompletedTask;
        };

        device.OnClickAsync += () =>
        {
            Console.WriteLine("Device click event");
            return Task.CompletedTask;
        };

        device.OnLeftClickAsync += () =>
        {
            Console.WriteLine("Left button clicked");
            return Task.CompletedTask;
        };

        device.OnRightClickAsync += () =>
        {
            Console.WriteLine("Right button clicked");
            return Task.CompletedTask;
        };

        device.OnIndicatorLightChangeAsync += change =>
        {
            Console.WriteLine(
                $"Indicator light changed from {change.Previous} to {change.Current}");
            return Task.CompletedTask;
        };

        return Task.CompletedTask;
    }
}
```

Device properties hold the latest reported state. `LastTimeMessageReceived` is nullable UTC reception time, and `LastMessageSourceTimeUtc` is the source timestamp when supplied. These start as null. MQTT initial reads can fill available properties before discovery notification. Report availability depends on the gateway and firmware. The left and right channel states are independent; their default `false` values do not confirm that the device has reported an off state.

Ordinary control methods complete after transport submission. Device state follows incoming reports.

## Device behavior

The left and right channels can be controlled independently. Power, wireless mode and indicator-light commands are published through `miio/command`. Their completion means transport submission; it does not wait for a device acknowledgement.

`WirelessOnly` mode makes the corresponding physical button report clicks without controlling its load. `WiredAndWireless` allows local button and remote load control.

## Properties

* `string Mac`.
* `bool IsTurnedOnLeft` — Reported state of the left channel.
* `bool IsTurnedOnRight` — Reported state of the right channel.
* `bool IsIndicatorLightEnabled` — Indicator light state, updated from device reports. False until the device reports it.

## Events

* `Func<ValueChange<bool>, Task> OnStateChangeLeftAsync` — Raised on every left-channel state report, including unchanged values. `Previous` holds the value before the report, `Current` the value after it, and `TimestampUtc` is the reception time.
* `Func<ValueChange<bool>, Task> OnStateChangeRightAsync` — Raised on every right-channel state report, including unchanged values. `Previous` holds the value before the report, `Current` the value after it, and `TimestampUtc` is the reception time.
* `Func<Task> OnClickAsync` — Device-level click event.
* `Func<Task> OnLeftClickAsync` — Click event for the left physical button.
* `Func<Task> OnRightClickAsync` — Click event for the right physical button.
* `Func<ValueChange<bool>, Task> OnIndicatorLightChangeAsync` — Raised on every indicator report, including unchanged values. `Previous` holds the value before the report, `Current` the value after it, and `TimestampUtc` is the reception time.

## Command example

The two channels can be controlled separately:

```csharp
using System.Threading.Tasks;
using MiHomeLib.Devices;

public static class XiaomiMeshWallSwitchDoubleOpenControlWikiExample
{
    public static async Task ConfigureAsync(XiaomiMeshWallSwitchDoubleOpen device)
    {
        await device.SetModeLeftAsync(XiaomiMeshWallSwitchDoubleOpen.WirelessMode.WirelessOnly);
        await device.TurnOnRightAsync();
    }
}
```

## Methods

All methods are asynchronous and accept an optional `CancellationToken`. Synchronous methods were removed in 4.0.

* `Task TurnOnLeftAsync(CancellationToken cancellationToken = default)` — Turn the left channel on.
* `Task TurnOffLeftAsync(CancellationToken cancellationToken = default)` — Turn the left channel off.
* `Task ToggleLeftAsync(CancellationToken cancellationToken = default)` — Toggle the left channel.
* `Task TurnOnRightAsync(CancellationToken cancellationToken = default)` — Turn the right channel on.
* `Task TurnOffRightAsync(CancellationToken cancellationToken = default)` — Turn the right channel off.
* `Task ToggleRightAsync(CancellationToken cancellationToken = default)` — Toggle the right channel.
* `Task SetModeLeftAsync(XiaomiMeshWallSwitchDoubleOpen.WirelessMode mode, CancellationToken cancellationToken = default)` — Set the left button mode.
* `Task SetModeRightAsync(XiaomiMeshWallSwitchDoubleOpen.WirelessMode mode, CancellationToken cancellationToken = default)` — Set the right button mode.
* `Task SetIndicatorLightAsync(bool enabled, CancellationToken cancellationToken = default)` — Turn the indicator light on or off.
* `Task SetPowerChangeValueAsync(XiaomiMeshWallSwitchDoubleOpen.PowerChangeValue value, CancellationToken cancellationToken = default)` — Set the power-change service value.

## Value types

* `WirelessMode` values are `WiredAndWireless = 0`, `WirelessOnly = 1`.
* `PowerChangeValue` values are `Value15 = 0`, `Value20 = 1`, `Value25 = 2`. The MIoT spec does not specify units for these values.

[Wiki home](./Home) · [Release notes](./Release-Notes-4.0) · [Migration guide](./Migration-4.0)

## Calling from synchronous code

Synchronous methods were removed in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example builds the objects it needs and blocks on the asynchronous calls. The property shows the latest state received from the gateway.

```csharp
var gateway = new MiHomeLib.MqttGateway.MultimodeGateway(ip, token);
gateway.DiscoverDevicesAsync().GetAwaiter().GetResult();
var device = gateway.GetDeviceById<XiaomiMeshWallSwitchDoubleOpen>(did);
if (device is null) return;
device.TurnOnLeftAsync().GetAwaiter().GetResult();
var value = device.IsTurnedOnLeft;
Console.WriteLine(value);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
