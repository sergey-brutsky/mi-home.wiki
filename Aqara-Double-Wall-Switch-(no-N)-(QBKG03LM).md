# AqaraDualWallSwitch (QBKG03LM)

Version 4.0 API. Namespace `MiHomeLib.Devices`.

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

        device.OnSwitchChannelLeftAsync += change =>
        {
            Console.WriteLine($"OnSwitchChannelLeftAsync {change.Previous} -> {change.Current} at {change.TimestampUtc:O}");
            return Task.CompletedTask;
        };

        device.OnSwitchChannelRightAsync += change =>
        {
            Console.WriteLine($"OnSwitchChannelRightAsync {change.Previous} -> {change.Current} at {change.TimestampUtc:O}");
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

Channel events pass `ValueChange<SwitchChannelState>` with `Previous`, `Current` and `TimestampUtc`. OnButtonClickAsync and the wireless-mode/LED commands are supported through Lumi MQTT. Channel control is also available through Gateway2.

## Properties

- `AqaraDualWallSwitch.SwitchChannelState LeftChannel` — State of the left channel, `Unknown` until the first report
- `AqaraDualWallSwitch.SwitchChannelState RightChannel` — State of the right channel, `Unknown` until the first report

## Events

- `Func<ValueChange<SwitchChannelState>, Task> OnSwitchChannelLeftAsync` — Raised on every report of the left channel, the change is passed as an argument: `Previous`, `Current` and `TimestampUtc`
- `Func<ValueChange<SwitchChannelState>, Task> OnSwitchChannelRightAsync` — Raised on every report of the right channel, the change is passed as an argument: `Previous`, `Current` and `TimestampUtc`
- `Func<AqaraDualWallSwitch.Button, AqaraDualWallSwitch.ClickArg, Task> OnButtonClickAsync` — Raised when a button is pressed, reported by Lumi MQTT gateways only. Useful in wireless mode, when the button does not switch its channel

## Methods

All methods are asynchronous and accept an optional `CancellationToken`. Synchronous methods were removed in 4.0.

- `Task ChannelLeftPowerOnAsync(CancellationToken cancellationToken = default)`.
- `Task ChannelLeftPowerOffAsync(CancellationToken cancellationToken = default)`.
- `Task ChannelRightPowerOnAsync(CancellationToken cancellationToken = default)`.
- `Task ChannelRightPowerOffAsync(CancellationToken cancellationToken = default)`.
- `Task SetWirelessModeAsync(AqaraDualWallSwitch.Button button, bool wireless, CancellationToken cancellationToken = default)` — In wireless mode the button only raises OnButtonClickAsync and does not switch its channel. Supported by Lumi MQTT gateways only.
- `Task SetLedAsync(bool enabled, CancellationToken cancellationToken = default)` — Supported by Lumi MQTT gateways only.

## Value types

- `Button` values are `Left = 0`, `Right = 1`, `Both = 2`.
- `ClickArg` values are `SingleClick = 1`, `DoubleClick = 2`, `LongPressHold = 16`, `LongPressRelease = 17`.

[Wiki home](./Home) · [Release notes](./Release-Notes-4.0) · [Migration guide](./Migration-4.0)

## Calling from synchronous code

Synchronous methods were removed in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example builds the objects it needs and blocks on the asynchronous calls. The property shows the latest state received from the gateway.

```csharp
var gateway = new MiHomeLib.XiaomiGateway2.XiaomiGateway2(ip, token);
gateway.DiscoverDevicesAsync().GetAwaiter().GetResult();
var device = gateway.GetDeviceById<AqaraDualWallSwitch>(did);
if (device is null) return;
device.ChannelLeftPowerOnAsync().GetAwaiter().GetResult();
var value = device.LeftChannel;
Console.WriteLine(value);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
