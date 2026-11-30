# AqaraDualWirelessRelayCN (LLKZMK11LM)

Version 3.0 API. Namespace `MiHomeLib.Devices`.

## Gateway support

- [Multimode Gateway](./Multimode-Gateway), [Multimode Gateway 2 China](./Multimode-Gateway-2-China), [Global](./Multimode-Gateway-2-Global) and [Aqara Hub E1](./Aqara-Hub-E1-China) through Lumi MQTT Zigbee reports.

Registered model identifiers are `lumi.relay.c2acn01`.

## Receiving reports

Create the appropriate gateway using the linked setup page. Before discovery, subscribe with `gateway.OnDeviceDiscoveredAsync += device => AqaraDualWirelessRelayCNWikiExample.OnDiscoveredAsync(device, "<device id>");`. Keep the gateway alive while listening. `DeviceId` is the SID for Gateway2 or DID for MQTT.

```csharp
using System;
using System.Threading.Tasks;
using MiHomeLib.Devices;

public static class AqaraDualWirelessRelayCNWikiExample
{
    public static Task OnDiscoveredAsync(GatewaySubDeviceBase discovered, string deviceId)
    {
        if (discovered is not AqaraDualWirelessRelayCN device || device.DeviceId != deviceId)
            return Task.CompletedTask;

        Console.WriteLine(device);

        device.OnChannel1StateChangeAsync += () =>
        {
            Console.WriteLine($"OnChannel1StateChangeAsync — Channel1 {device.Channel1}");
            return Task.CompletedTask;
        };

        device.OnChannel2StateChangeAsync += () =>
        {
            Console.WriteLine($"OnChannel2StateChangeAsync — Channel2 {device.Channel2}");
            return Task.CompletedTask;
        };

        device.OnLoadPowerChangeAsync += previous =>
        {
            var current = device.LoadPower;
            Console.WriteLine($"LoadPower changed from {previous} to {current}");
            return Task.CompletedTask;
        };

        device.OnVoltageChangeAsync += previous =>
        {
            var current = device.Voltage;
            Console.WriteLine($"Voltage changed from {previous} to {current}");
            return Task.CompletedTask;
        };

        device.OnEnergyChangeAsync += previous =>
        {
            var current = device.Energy;
            Console.WriteLine($"Energy changed from {previous} to {current}");
            return Task.CompletedTask;
        };

        device.OnCurrentChangeAsync += previous =>
        {
            var current = device.Current;
            Console.WriteLine($"Current changed from {previous} to {current}");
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

Channel1 and Channel2 can be On, Off or Unknown. Interlock.Enabled means enabling one channel switches the other off. Voltage is in volts, Current is in milliamperes and LoadPower is in watts. Energy retains the gateway's reported representation, so its physical unit should be verified on the target firmware.

SetChannel1StateConfirmedAsync and SetChannel2StateConfirmedAsync wait for a device write_ack matching the request ID, resource and value through the built-in Lumi MQTT transport. Rejection fails the task. Timeout or connection loss leaves the outcome unknown. A command is sent once. The synchronous methods provide the same checks. Unsupported transports throw NotSupportedException.

Both channels were physically checked through MQTT, including the confirmed methods. The original channel states were restored after those checks.

## Properties

- `AqaraDualWirelessRelayCN.ChannelState Channel1`.
- `AqaraDualWirelessRelayCN.ChannelState Channel2`.
- `float Voltage` — Voltage in volts
- `float LoadPower` — Load power in watt
- `float Energy` — Consumed energy as reported by the gateway
- `float Current` — Load current in milliamperes
- `AqaraDualWirelessRelayCN.InterlockState Interlock`.
- `byte LinkQuality`.
- `byte ChipTemperature`.

## Events

- `Func<Task> OnChannel1StateChangeAsync` — Raised only when the channel state changes. The new state is in Channel1.
- `Func<Task> OnChannel2StateChangeAsync` — Raised only when the channel state changes. The new state is in Channel2.
- `Func<float, Task> OnLoadPowerChangeAsync` — Raised on every report, including unchanged values; passes the previous value. The new value is in LoadPower.
- `Func<float, Task> OnVoltageChangeAsync` — Raised on every report, including unchanged values; passes the previous value. The new value is in Voltage.
- `Func<float, Task> OnEnergyChangeAsync` — Raised on every report, including unchanged values; passes the previous value. The new value is in Energy.
- `Func<float, Task> OnCurrentChangeAsync` — Raised on every report, including unchanged values; passes the previous value. The new value is in Current.
- `Func<byte, Task> OnLinkQualityChangeAsync` — Raised on every report; passes the previous value. The new value is in LinkQuality.
- `Func<byte, Task> OnChipTemperatureChangeAsync` — Raised on every report; passes the previous value. The new value is in ChipTemperature.

## Command example

Calling this helper sends the illustrated command or settings to the selected device.

```csharp
using System.Threading.Tasks;
using MiHomeLib.Devices;

public static class AqaraDualWirelessRelayCNControlWikiExample
{
    public static async Task TurnOffBothAsync(AqaraDualWirelessRelayCN relay)
    {
        await relay.SetChannel1StateConfirmedAsync(AqaraDualWirelessRelayCN.ChannelState.Off);
        await relay.SetChannel2StateConfirmedAsync(AqaraDualWirelessRelayCN.ChannelState.Off);
    }
}
```

## Methods

Async counterparts perform the same operation and return a Task or Task result. Synchronous methods wait for the operation to finish.

- `void SetChannel1StateConfirmed(AqaraDualWirelessRelayCN.ChannelState state)` — Sets channel 1 through Lumi MQTT and waits for a matching device write_ack. A timeout means the outcome is unknown. Async counterpart `SetChannel1StateConfirmedAsync`.
- `void SetChannel2StateConfirmed(AqaraDualWirelessRelayCN.ChannelState state)` — Sets channel 2 through Lumi MQTT and waits for a matching device write_ack. A timeout means the outcome is unknown. Async counterpart `SetChannel2StateConfirmedAsync`.
- `void Channel1PowerOn()`. Async counterpart `Channel1PowerOnAsync`.
- `void Channel1PowerOff()`. Async counterpart `Channel1PowerOffAsync`.
- `void Channel1ToggleState()`. Async counterpart `Channel1ToggleStateAsync`.
- `void Channel2PowerOn()`. Async counterpart `Channel2PowerOnAsync`.
- `void Channel2PowerOff()`. Async counterpart `Channel2PowerOffAsync`.
- `void Channel2ToggleState()`. Async counterpart `Channel2ToggleStateAsync`.
- `void SetPowerMemoryState(AqaraDualWirelessRelayCN.PowerMemoryState state)` — Restore or not previous state after electricity was disrupted and then appeared again Async counterpart `SetPowerMemoryStateAsync`.
- `void SetInterlock(AqaraDualWirelessRelayCN.InterlockState state)` — This function enables/disabled "only one channel can be enabled at a time" logic. If we enable channel1, channel2 will be automatically turned off off and vice versa Async counterpart `SetInterlockAsync`.

## Value types

- `ChannelState` values are `Off = 0`, `On = 1`, `Unknown = -1`.
- `PowerMemoryState` values are `PowerOff = 0`, `Previous = 1`.
- `InterlockState` values are `Disabled = 0`, `Enabled = 1`, `Unknown = -1`.

[Wiki home](./Home) · [Release notes](./Release-Notes-3.0) · [Migration guide](./Migration-3.0)

## Calling from synchronous code

Synchronous methods are obsolete in MiHomeLib 3.5 and are scheduled for removal in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example assumes an initialized `AqaraDualWirelessRelayCN` named `device`. The property shows the latest state received from the gateway.

```csharp
device.Channel1PowerOnAsync().GetAwaiter().GetResult();
var value = device.Channel1;
Console.WriteLine(value);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
