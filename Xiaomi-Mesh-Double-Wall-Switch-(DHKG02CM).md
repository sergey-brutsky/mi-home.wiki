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

        device.OnStateChangeLeftAsync += previous =>
        {
            Console.WriteLine($"Left state changed from {previous} to {device.IsTurnedOnLeft}");
            return Task.CompletedTask;
        };

        device.OnStateChangeRightAsync += previous =>
        {
            Console.WriteLine($"Right state changed from {previous} to {device.IsTurnedOnRight}");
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

        device.OnIndicatorLightChangeAsync += previous =>
        {
            Console.WriteLine(
                $"Indicator light changed from {previous} to {device.IsIndicatorLightEnabled}");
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

* `Func<bool, Task> OnStateChangeLeftAsync` — Raised on every left-channel state report, including unchanged values. Passes the previous state; the new state is in `IsTurnedOnLeft`.
* `Func<bool, Task> OnStateChangeRightAsync` — Raised on every right-channel state report, including unchanged values. Passes the previous state; the new state is in `IsTurnedOnRight`.
* `Func<Task> OnClickAsync` — Device-level click event.
* `Func<Task> OnLeftClickAsync` — Click event for the left physical button.
* `Func<Task> OnRightClickAsync` — Click event for the right physical button.
* `Func<bool, Task> OnIndicatorLightChangeAsync` — Raised on every indicator report, including unchanged values. Passes the previous state; the new state is in `IsIndicatorLightEnabled`.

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

Async counterparts perform the same operation and return a `Task`. Synchronous methods wait for the operation to finish.

* `void TurnOnLeft()` — Turn the left channel on. Async counterpart `TurnOnLeftAsync`.
* `void TurnOffLeft()` — Turn the left channel off. Async counterpart `TurnOffLeftAsync`.
* `void TurnOnRight()` — Turn the right channel on. Async counterpart `TurnOnRightAsync`.
* `void TurnOffRight()` — Turn the right channel off. Async counterpart `TurnOffRightAsync`.
* `void ToggleLeft()` — Toggle the left channel. Async counterpart `ToggleLeftAsync`.
* `void ToggleRight()` — Toggle the right channel. Async counterpart `ToggleRightAsync`.
* `void SetModeLeft(XiaomiMeshWallSwitchDoubleOpen.WirelessMode mode)` — Set the left button mode. Async counterpart `SetModeLeftAsync`.
* `void SetModeRight(XiaomiMeshWallSwitchDoubleOpen.WirelessMode mode)` — Set the right button mode. Async counterpart `SetModeRightAsync`.
* `void SetIndicatorLight(bool enabled)` — Turn the indicator light on or off. Async counterpart `SetIndicatorLightAsync`.
* `void SetPowerChangeValue(XiaomiMeshWallSwitchDoubleOpen.PowerChangeValue value)` — Set the power-change service value. Async counterpart `SetPowerChangeValueAsync`.

## Value types

* `WirelessMode` values are `WiredAndWireless = 0`, `WirelessOnly = 1`.
* `PowerChangeValue` values are `Value15 = 0`, `Value20 = 1`, `Value25 = 2`. The MIoT spec does not specify units for these values.

[Wiki home](./Home) · [Release notes](./Release-Notes-3.0) · [Migration guide](./Migration-3.0)

## Calling from synchronous code

Synchronous methods are obsolete in MiHomeLib 3.5 and are scheduled for removal in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example assumes an initialized `XiaomiMeshWallSwitchDoubleOpen` named `device`. The property shows the latest state received from the gateway.

```csharp
device.TurnOnLeftAsync().GetAwaiter().GetResult();
var value = device.IsTurnedOnLeft;
Console.WriteLine(value);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
