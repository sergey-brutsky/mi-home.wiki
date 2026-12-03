# MijiaSmartSocket2China (ZNCZ07CM)

Version 4.0 API. Namespace `MiHomeLib.MiioDevices`.

## Connection

Before using this device you need to get ip/token\
Please follow [this guide](https://github.com/al-one/hass-xiaomi-miot/tree/3fd43dd16f37390ae258654592b36847e81265a2?tab=readme-ov-file#obtain-miio-token) to get them

Construct the device with its IP and token, and dispose it when finished. Constructors make no network requests; the first call that needs the connection makes it. Get methods request fresh values. Every operation is asynchronous and accepts an optional `CancellationToken`. Commands can change device settings or start physical actions.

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
- `MijiaSmartSocket2China(MiioDeviceOptions options)`.

## Device information

The constructor caches nothing. Call `await GetInfoAsync()` for a fresh `MiioDeviceInfo` with `Model`, `FirmwareVersion`, `Hardware`, `MiioVersion`, `Mac`, `UptimeSeconds`, `Wifi` and `Network`.

## Methods

All methods are asynchronous and accept an optional `CancellationToken`. Synchronous methods were removed in 4.0.

- `Task<bool> GetPowerStateAsync(CancellationToken cancellationToken = default)` — Get power state on/off.
- `Task TurnOnAsync(CancellationToken cancellationToken = default)` — Turn on power on the plug.
- `Task TurnOffAsync(CancellationToken cancellationToken = default)` — Turn off power on the plug.
- `Task TogglePowerAsync(CancellationToken cancellationToken = default)` — Toggle power of the plug.
- `Task<bool> GetLedEnabledAsync(CancellationToken cancellationToken = default)` — Enable/disable led indicator of the plug.
- `Task SetLedEnabledAsync(bool value, CancellationToken cancellationToken = default)` — Sets LedEnabled on the device.
- `Task<byte> GetTemperatureAsync(CancellationToken cancellationToken = default)` — Get plug temperature in celsius, range 0 - 255.
- `Task<ushort> GetElectricCurrentAsync(CancellationToken cancellationToken = default)` — Get electric current in ampere.
- `Task<ushort> GetVoltageAsync(CancellationToken cancellationToken = default)` — Get plug voltage in volts.
- `Task<float> GetElectricPowerAsync(CancellationToken cancellationToken = default)` — Get plug power in watts.
- `Task<bool> GetOverPowerEnabledAsync(CancellationToken cancellationToken = default)` — Enable/disable over power protection.
- `Task SetOverPowerEnabledAsync(bool value, CancellationToken cancellationToken = default)` — Sets OverPowerEnabled on the device.
- `Task<ushort> GetOverPowerThresholdAsync(CancellationToken cancellationToken = default)` — Get/Set threshold in watts for over power protections.
- `Task SetOverPowerThresholdAsync(ushort value, CancellationToken cancellationToken = default)` — Sets OverPowerThreshold on the device.

## Related value types

- `MiioWifiInfo` contains `string Ssid`, `string Bssid`, `int Rssi`, `int Frequency`.
- `MiioNetworkInfo` contains `string Ip`, `string Mask`, `string Gateway`.

[Wiki home](./Home) · [Release notes](./Release-Notes-4.0) · [Migration guide](./Migration-4.0)

## Calling from synchronous code

Synchronous methods were removed in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example builds the objects it needs and blocks on the asynchronous calls.

```csharp
var device = new MiHomeLib.MiioDevices.MijiaSmartSocket2China(ip, token);
device.TurnOnAsync().GetAwaiter().GetResult();
var value = device.GetPowerStateAsync().GetAwaiter().GetResult();
Console.WriteLine(value);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
