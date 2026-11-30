# XiaomiSmartPlug2Euro (ZNCZ302KK)

Version 3.0 API. Namespace `MiHomeLib.MiioDevices`.

## Connection

Before using this device you need to get ip/token\
Please follow [this guide](https://github.com/al-one/hass-xiaomi-miot/tree/3fd43dd16f37390ae258654592b36847e81265a2?tab=readme-ov-file#obtain-miio-token) to get them

Construct the device with its IP and token, and dispose it when finished. Constructors can perform network initialization. Get methods request fresh values. Methods with Async suffix return tasks, and synchronous methods wait for the same operation. Commands can change device settings or start physical actions.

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

## Properties

- `uint UptimeSeconds`.
- `string MiioVersion`.
- `string Mac`.
- `string FirmwareVersion`.
- `string Hardware`.
- `MiotGenericDevice.WifiSettings Wifi`.
- `MiotGenericDevice.NetifSettings Network`.

## Methods

Async counterparts perform the same operation and return a Task or Task result. Synchronous methods wait for the operation to finish.

- `bool GetPowerState()` — Get power state on/off Async counterpart `GetPowerStateAsync`.
- `void TurnOn()` — Turn on power on the plug Async counterpart `TurnOnAsync`.
- `void TurnOff()` — Turn off power on the plug Async counterpart `TurnOffAsync`.
- `void TogglePower()` — Toggle power on the plug Async counterpart `TogglePowerAsync`.
- `XiaomiSmartPlug2Euro.PowerOnState GetDefaultPowerOnState()` — Enter the state after electricity outage: restore last state, turn on, turn off Async counterpart `GetDefaultPowerOnStateAsync`.
- `void SetDefaultPowerOnState(XiaomiSmartPlug2Euro.PowerOnState value)` — Sets DefaultPowerOnState on the device. Async counterpart `SetDefaultPowerOnStateAsync`.
- `XiaomiSmartPlug2Euro.FaultStateValue GetDeviceFaultState()` — Get fault state of the plug Async counterpart `GetDeviceFaultStateAsync`.
- `bool GetChargingProtectionEnabled()` — Enable/disable charging protection functionality Async counterpart `GetChargingProtectionEnabledAsync`.
- `void SetChargingProtectionEnabled(bool value)` — Sets ChargingProtectionEnabled on the device. Async counterpart `SetChargingProtectionEnabledAsync`.
- `ushort GetChargingProtectionPowerThreshold()` — Charging protection power threshold in watt If power is less than this threshold (for specific amount of time) plug will turn off automatically Async counterpart `GetChargingProtectionPowerThresholdAsync`.
- `void SetChargingProtectionPowerThreshold(ushort value)` — Sets ChargingProtectionPowerThreshold on the device. Async counterpart `SetChargingProtectionPowerThresholdAsync`.
- `ushort GetChargingProtectionTime()` — Charging protection time in minutes. If power is less than specific threshold for this amount of minutes the plug will turn off automatically Async counterpart `GetChargingProtectionTimeAsync`.
- `void SetChargingProtectionTime(ushort value)` — Sets ChargingProtectionTime on the device. Async counterpart `SetChargingProtectionTimeAsync`.
- `bool GetCyclingEnabled()` — Enable/disable cycle Async counterpart `GetCyclingEnabledAsync`.
- `void SetCyclingEnabled(bool value)` — Sets CyclingEnabled on the device. Async counterpart `SetCyclingEnabledAsync`.
- `(ushort, ushort, XiaomiSmartPlug2Euro.CycleState, byte) GetCycleData()` — Enable/disable cycling This plug can turn on/off specific amount of times. minutesOn - amount of minutes in "turn on" state in range 0 - 1439. minutesOff - amount of minutes in "turn off" state in range 0 - 1439. cycleState - what state should be in the end of cycle: turn off, turn on, restore last cyclesCount - amount of cycles in range 0 - 10 (0 - unlimited) Async counterpart `GetCycleDataAsync`.
- `void SetCycleData((ushort, ushort, XiaomiSmartPlug2Euro.CycleState, byte) value)` — Sets CycleData on the device. Async counterpart `SetCycleDataAsync`.
- `bool GetPhysicalControlBlocked()` — Enable/disable lock of physical button on the plug Async counterpart `GetPhysicalControlBlockedAsync`.
- `void SetPhysicalControlBlocked(bool value)` — Sets PhysicalControlBlocked on the device. Async counterpart `SetPhysicalControlBlockedAsync`.
- `bool GetMaxPowerLimitEnabled()` — Enable/disable max power limit for the plug After reaching this limit plug will turn off Async counterpart `GetMaxPowerLimitEnabledAsync`.
- `void SetMaxPowerLimitEnabled(bool value)` — Sets MaxPowerLimitEnabled on the device. Async counterpart `SetMaxPowerLimitEnabledAsync`.
- `ushort GetMaxPowerThreshold()` — Max power threshold in watts, range 300 - 3600, step 100 Works only if max power limit is enabled Async counterpart `GetMaxPowerThresholdAsync`.
- `void SetMaxPowerThreshold(ushort value)` — Sets MaxPowerThreshold on the device. Async counterpart `SetMaxPowerThresholdAsync`.
- `ushort GetCurrentElectricPower()` — Get current power in watts, range 0 - 5000 Async counterpart `GetCurrentElectricPowerAsync`.
- `bool GetLedEnabled()` — Enable/disable led indicator of the plug Async counterpart `GetLedEnabledAsync`.
- `void SetLedEnabled(bool value)` — Sets LedEnabled on the device. Async counterpart `SetLedEnabledAsync`.

## Value types

- `PowerOnState` values are `RestoreLast = 0`, `TurnOnPower = 1`, `TurnOffPower = 2`.
- `CycleState` values are `TurnOff = 0`, `TurnOn = 1`, `RestoreLast = 2`.
- `FaultStateValue` values are `NoFaults = 0`, `OverTemperature = 1`, `Overloaded = 2`.

- `MiotGenericDevice.WifiSettings` contains `string Ssid`, `string Bssid`, `int Rssi`, `int Freq`.
- `MiotGenericDevice.NetifSettings` contains `string Ip`, `string Mask`, `string Gateway`.

[Wiki home](./Home) · [Release notes](./Release-Notes-3.0) · [Migration guide](./Migration-3.0)

## Calling from synchronous code

Synchronous methods are obsolete in MiHomeLib 3.5 and are scheduled for removal in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example assumes an initialized `XiaomiSmartPlug2Euro` named `device`.

```csharp
device.TurnOnAsync().GetAwaiter().GetResult();
var value = device.GetPowerStateAsync().GetAwaiter().GetResult();
Console.WriteLine(value);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
