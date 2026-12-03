# XiaomiSmartPlug2Euro (ZNCZ302KK)

Version 4.0 API. Namespace `MiHomeLib.MiioDevices`.

## Connection

Before using this device you need to get ip/token\
Please follow [this guide](https://github.com/al-one/hass-xiaomi-miot/tree/3fd43dd16f37390ae258654592b36847e81265a2?tab=readme-ov-file#obtain-miio-token) to get them

Construct the device with its IP and token, and dispose it when finished. Constructors make no network requests; the first call that needs the connection makes it. Get methods request fresh values. Every operation is asynchronous and accepts an optional `CancellationToken`. Commands can change device settings or start physical actions.

```csharp
using System;
using System.Threading.Tasks;
using MiHomeLib.MiioDevices;

public static class XiaomiSmartPlug2EuroWikiExample
{
    public static async Task ReadAsync(string ip, string token)
    {
        using var device = new XiaomiSmartPlug2Euro(ip, token);
        var status = await device.GetPowerStateAsync();
        Console.WriteLine(status);
    }
}
```

## Behavior and units

Charging-protection power threshold accepts 2 through 1200. Protection time is 1 through 300 minutes. CycleData tuple order is minutesOn, minutesOff, afterCycling, cyclesCount. On/off durations are 1 through 1439 minutes and cycle count is 0 through 10. Maximum power threshold is 300 through 3600 watts in steps of 100.

Snapshot properties are local values from that read. For nonrepeatable commands, a lost response can leave the outcome unknown. Inspect device state before deciding whether to resend an action.

## Constructors

- `XiaomiSmartPlug2Euro(string ip, string token)`.
- `XiaomiSmartPlug2Euro(MiioDeviceOptions options)`.

## Device information

The constructor caches nothing. Call `await GetInfoAsync()` for a fresh `MiioDeviceInfo` with `Model`, `FirmwareVersion`, `Hardware`, `MiioVersion`, `Mac`, `UptimeSeconds`, `Wifi` and `Network`.

## Methods

All methods are asynchronous and accept an optional `CancellationToken`. Synchronous methods were removed in 4.0.

- `Task<bool> GetPowerStateAsync(CancellationToken cancellationToken = default)` — Get power state on/off.
- `Task TurnOnAsync(CancellationToken cancellationToken = default)` — Turn on power on the plug.
- `Task TurnOffAsync(CancellationToken cancellationToken = default)` — Turn off power on the plug.
- `Task TogglePowerAsync(CancellationToken cancellationToken = default)` — Toggle power on the plug.
- `Task<XiaomiSmartPlug2Euro.PowerOnState> GetDefaultPowerOnStateAsync(CancellationToken cancellationToken = default)` — Enter the state after electricity outage: restore last state, turn on, turn off.
- `Task SetDefaultPowerOnStateAsync(XiaomiSmartPlug2Euro.PowerOnState value, CancellationToken cancellationToken = default)` — Sets DefaultPowerOnState on the device.
- `Task<XiaomiSmartPlug2Euro.FaultStateValue> GetDeviceFaultStateAsync(CancellationToken cancellationToken = default)` — Get fault state of the plug.
- `Task<bool> GetChargingProtectionEnabledAsync(CancellationToken cancellationToken = default)` — Enable/disable charging protection functionality.
- `Task SetChargingProtectionEnabledAsync(bool value, CancellationToken cancellationToken = default)` — Sets ChargingProtectionEnabled on the device.
- `Task<ushort> GetChargingProtectionPowerThresholdAsync(CancellationToken cancellationToken = default)` — Charging protection power threshold in watt If power is less than this threshold (for specific amount of time) plug will turn off automatically.
- `Task SetChargingProtectionPowerThresholdAsync(ushort value, CancellationToken cancellationToken = default)` — Sets ChargingProtectionPowerThreshold on the device.
- `Task<ushort> GetChargingProtectionTimeAsync(CancellationToken cancellationToken = default)` — Charging protection time in minutes. If power is less than specific threshold for this amount of minutes the plug will turn off automatically.
- `Task SetChargingProtectionTimeAsync(ushort value, CancellationToken cancellationToken = default)` — Sets ChargingProtectionTime on the device.
- `Task<bool> GetCyclingEnabledAsync(CancellationToken cancellationToken = default)` — Enable/disable cycle.
- `Task SetCyclingEnabledAsync(bool value, CancellationToken cancellationToken = default)` — Sets CyclingEnabled on the device.
- `Task<(ushort minutesOn, ushort minutesOff, XiaomiSmartPlug2Euro.CycleState cycleState, byte cyclesCount)> GetCycleDataAsync(CancellationToken cancellationToken = default)` — Enable/disable cycling This plug can turn on/off specific amount of times. minutesOn - amount of minutes in "turn on" state in range 0 - 1439. minutesOff - amount of minutes in "turn off" state in range 0 - 1439. cycleState - what state should be in the end of cycle: turn off, turn on, restore last cyclesCount - amount of cycles in range 0 - 10 (0 - unlimited).
- `Task SetCycleDataAsync((ushort minutesOn, ushort minutesOff, XiaomiSmartPlug2Euro.CycleState cycleState, byte cyclesCount) value, CancellationToken cancellationToken = default)` — Sets CycleData on the device.
- `Task<bool> GetPhysicalControlBlockedAsync(CancellationToken cancellationToken = default)` — Enable/disable lock of physical button on the plug.
- `Task SetPhysicalControlBlockedAsync(bool value, CancellationToken cancellationToken = default)` — Sets PhysicalControlBlocked on the device.
- `Task<bool> GetMaxPowerLimitEnabledAsync(CancellationToken cancellationToken = default)` — Enable/disable max power limit for the plug After reaching this limit plug will turn off.
- `Task SetMaxPowerLimitEnabledAsync(bool value, CancellationToken cancellationToken = default)` — Sets MaxPowerLimitEnabled on the device.
- `Task<ushort> GetMaxPowerThresholdAsync(CancellationToken cancellationToken = default)` — Max power threshold in watts, range 300 - 3600, step 100 Works only if max power limit is enabled.
- `Task SetMaxPowerThresholdAsync(ushort value, CancellationToken cancellationToken = default)` — Sets MaxPowerThreshold on the device.
- `Task<ushort> GetCurrentElectricPowerAsync(CancellationToken cancellationToken = default)` — Get current power in watts, range 0 - 5000.
- `Task<bool> GetLedEnabledAsync(CancellationToken cancellationToken = default)` — Enable/disable led indicator of the plug.
- `Task SetLedEnabledAsync(bool value, CancellationToken cancellationToken = default)` — Sets LedEnabled on the device.

## Value types

- `PowerOnState` values are `RestoreLast = 0`, `TurnOnPower = 1`, `TurnOffPower = 2`.
- `CycleState` values are `TurnOff = 0`, `TurnOn = 1`, `RestoreLast = 2`.
- `FaultStateValue` values are `NoFaults = 0`, `OverTemperature = 1`, `Overloaded = 2`.

- `MiioWifiInfo` contains `string Ssid`, `string Bssid`, `int Rssi`, `int Frequency`.
- `MiioNetworkInfo` contains `string Ip`, `string Mask`, `string Gateway`.

[Wiki home](./Home) · [Release notes](./Release-Notes-4.0) · [Migration guide](./Migration-4.0)

## Calling from synchronous code

Synchronous methods were removed in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example builds the objects it needs and blocks on the asynchronous calls.

```csharp
var device = new MiHomeLib.MiioDevices.XiaomiSmartPlug2Euro(ip, token);
device.TurnOnAsync().GetAwaiter().GetResult();
var value = device.GetPowerStateAsync().GetAwaiter().GetResult();
Console.WriteLine(value);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
