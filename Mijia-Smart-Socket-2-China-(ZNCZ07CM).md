# MijiaSmartSocket2China (ZNCZ07CM)

Version 3.0 API. Namespace `MiHomeLib.MiioDevices`.

## Connection

Before using this device you need to get ip/token\
Please follow [this guide](https://github.com/al-one/hass-xiaomi-miot/tree/3fd43dd16f37390ae258654592b36847e81265a2?tab=readme-ov-file#obtain-miio-token) to get them

Construct the device with its IP and token, and dispose it when finished. Constructors can perform network initialization. Get methods request fresh values. Methods with Async suffix return tasks, and synchronous methods wait for the same operation. Commands can change device settings or start physical actions.

```csharp
using System;
using System.Threading.Tasks;
using MiHomeLib.MiioDevices;

public static class MijiaSmartSocket2ChinaWikiExample
{
    public static async Task ReadAsync(string ip, string token)
    {
        using var device = new MijiaSmartSocket2China(ip, token);
        var status = await device.GetPowerStateAsync();
        Console.WriteLine(status);
    }
}
```

## Behavior and units

Network readings and settings use Get/Set methods. GetElectricCurrent, GetVoltage and GetElectricPower retain the firmware's reported numeric representation. SetOverPowerThreshold accepts 0 through 65525.

Snapshot properties are local values from that read. For nonrepeatable commands, a lost response can leave the outcome unknown. Inspect device state before deciding whether to resend an action.

## Constructors

- `MijiaSmartSocket2China(string ip, string token)`.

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
- `void TogglePower()` — Toggle power of the plug Async counterpart `TogglePowerAsync`.
- `bool GetLedEnabled()` — Enable/disable led indicator of the plug Async counterpart `GetLedEnabledAsync`.
- `void SetLedEnabled(bool value)` — Sets LedEnabled on the device. Async counterpart `SetLedEnabledAsync`.
- `byte GetTemperature()` — Get plug temperature in celsius, range 0 - 255 Async counterpart `GetTemperatureAsync`.
- `ushort GetElectricCurrent()` — Get electric current in ampere Async counterpart `GetElectricCurrentAsync`.
- `ushort GetVoltage()` — Get plug voltage in volts Async counterpart `GetVoltageAsync`.
- `float GetElectricPower()` — Get plug power in watts Async counterpart `GetElectricPowerAsync`.
- `bool GetOverPowerEnabled()` — Enable/disable over power protection Async counterpart `GetOverPowerEnabledAsync`.
- `void SetOverPowerEnabled(bool value)` — Sets OverPowerEnabled on the device. Async counterpart `SetOverPowerEnabledAsync`.
- `ushort GetOverPowerThreshold()` — Get/Set threshold in watts for over power protections Async counterpart `GetOverPowerThresholdAsync`.
- `void SetOverPowerThreshold(ushort value)` — Sets OverPowerThreshold on the device. Async counterpart `SetOverPowerThresholdAsync`.

## Related value types

- `MiotGenericDevice.WifiSettings` contains `string Ssid`, `string Bssid`, `int Rssi`, `int Freq`.
- `MiotGenericDevice.NetifSettings` contains `string Ip`, `string Mask`, `string Gateway`.

[Wiki home](./Home) · [Release notes](./Release-Notes-3.0) · [Migration guide](./Migration-3.0)

## Calling from synchronous code

Synchronous methods are obsolete in MiHomeLib 3.5 and are scheduled for removal in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example assumes an initialized `MijiaSmartSocket2China` named `device`.

```csharp
device.TurnOnAsync().GetAwaiter().GetResult();
var value = device.GetPowerStateAsync().GetAwaiter().GetResult();
Console.WriteLine(value);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
