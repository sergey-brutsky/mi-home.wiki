# AqaraDualWallSwitch (QBKG03LM)

Version 3.0 API. Namespace `MiHomeLib.Devices`.

## Gateway support

- [Xiaomi Gateway 2](./Xiaomi-Gateway-2) through its local Zigbee protocol.
- [Multimode Gateway](./Multimode-Gateway), [Multimode Gateway 2 China](./Multimode-Gateway-2-China), [Global](./Multimode-Gateway-2-Global) and [Aqara Hub E1](./Aqara-Hub-E1-China) through Lumi MQTT Zigbee reports.

Registered model identifiers are `ctrl_neutral2`, `lumi.ctrl_neutral2`.

## Receiving reports

Create the appropriate gateway using the linked setup page. Before discovery, subscribe with `gateway.OnDeviceDiscoveredAsync += device => AqaraDualWallSwitchWikiExample.OnDiscoveredAsync(device, "<device id>");`. Keep the gateway alive while listening. `DeviceId` is the SID for Gateway2 or DID for MQTT.

```csharp
using System;
using System.Threading.Tasks;
using MiHomeLib.Devices;

public static class AqaraDualWallSwitchWikiExample
{
    public static Task OnDiscoveredAsync(GatewaySubDeviceBase discovered, string deviceId)
    {
        if (discovered is not AqaraDualWallSwitch device || device.DeviceId != deviceId)
            return Task.CompletedTask;

        Console.WriteLine(device);

        device.OnSwitchChannelLeftAsync += value =>
        {
            Console.WriteLine($"OnSwitchChannelLeftAsync received {value} — StatusLeft {device.StatusLeft}");
            return Task.CompletedTask;
        };

        device.OnSwitchChannelRightAsync += value =>
        {
            Console.WriteLine($"OnSwitchChannelRightAsync received {value} — StatusRight {device.StatusRight}");
            return Task.CompletedTask;
        };

        device.OnButtonClickAsync += (button, action) =>
        {
            Console.WriteLine($"OnButtonClickAsync received {button}, {action}");
            return Task.CompletedTask;
        };

        return Task.CompletedTask;
    }
}
```

Device properties hold received state. `LastTimeMessageReceived` is nullable UTC reception time, and `LastMessageSourceTimeUtc` is the source timestamp when supplied. These start as null. MQTT initial reads can fill available properties before discovery notification. Report availability depends on the gateway and firmware. For numeric fields, a default zero alone does not establish a valid reading.

Ordinary control methods complete after transport submission. Device state follows incoming reports. Explicit confirmed methods wait for matching device acknowledgements as described below.

## Device behavior

Channel events pass the newly reported string state. OnButtonClickAsync and the wireless-mode/LED commands are supported through Lumi MQTT. Channel control is also available through Gateway2.

## Properties

- `string StatusLeft` — State of the left channel ("on"/"off"), "idle" until the first report
- `string StatusRight` — State of the right channel ("on"/"off"), "idle" until the first report

## Events

- `Func<string, Task> OnSwitchChannelLeftAsync` — Raised on every report of the left channel, the new state is passed as an argument
- `Func<string, Task> OnSwitchChannelRightAsync` — Raised on every report of the right channel, the new state is passed as an argument
- `Func<AqaraDualWallSwitch.Button, AqaraDualWallSwitch.ClickArg, Task> OnButtonClickAsync` — Raised when a button is pressed, reported by Lumi MQTT gateways only. Useful in wireless mode, when the button does not switch its channel

## Methods

Async counterparts perform the same operation and return a Task or Task result. Synchronous methods wait for the operation to finish.

- `void ChannelLeftPowerOn()`. Async counterpart `ChannelLeftPowerOnAsync`.
- `void ChannelLeftPowerOff()`. Async counterpart `ChannelLeftPowerOffAsync`.
- `void ChannelRightPowerOn()`. Async counterpart `ChannelRightPowerOnAsync`.
- `void ChannelRightPowerOff()`. Async counterpart `ChannelRightPowerOffAsync`.
- `void SetWirelessMode(AqaraDualWallSwitch.Button button, bool wireless)` — In wireless mode the button only raises OnButtonClickAsync and does not switch its channel. Supported by Lumi MQTT gateways only Async counterpart `SetWirelessModeAsync`.
- `void SetLed(bool enabled)` — Supported by Lumi MQTT gateways only Async counterpart `SetLedAsync`.

## Value types

- `Button` values are `Left = 0`, `Right = 1`, `Both = 2`.
- `ClickArg` values are `SingleClick = 1`, `DoubleClick = 2`, `LongPressHold = 16`, `LongPressRelease = 17`.

[Wiki home](./Home) · [Release notes](./Release-Notes-3.0) · [Migration guide](./Migration-3.0)

## Calling from synchronous code

Synchronous methods are obsolete in MiHomeLib 3.5 and are scheduled for removal in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example assumes an initialized `AqaraDualWallSwitch` named `device`. The property shows the latest state received from the gateway.

```csharp
device.ChannelLeftPowerOnAsync().GetAwaiter().GetResult();
var value = device.LeftChannel;
Console.WriteLine(value);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
