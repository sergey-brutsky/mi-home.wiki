# XiaomiAirHumidifierV1 (CJJSQ01ZM)

Version 3.0 API. Namespace `MiHomeLib.MiioDevices`.

The current class declares model `zhimi.humidifier.v1` and market model `CJJSQ01ZM`. The existing wiki page URL contains the earlier MJJSQ03DY label.

## Connection

Before using this device you need to get ip/token\
Please follow [this guide](https://github.com/al-one/hass-xiaomi-miot/tree/3fd43dd16f37390ae258654592b36847e81265a2?tab=readme-ov-file#obtain-miio-token) to get them

Construct the device with its IP and token, and dispose it when finished. Constructors can perform network initialization. Get methods request fresh values. Methods with Async suffix return tasks, and synchronous methods wait for the same operation. Commands can change device settings or start physical actions.

```csharp
using System;
using System.Threading.Tasks;
using MiHomeLib.MiioDevices;

public static class XiaomiAirHumidifierV1WikiExample
{
    public static async Task ReadAsync(string ip, string token)
    {
        using var device = new XiaomiAirHumidifierV1(ip, token);
        var status = await device.GetStatusAsync();
        Console.WriteLine(status);
    }
}
```

## Optional LAN discovery

The shared discovery API returns miio hello metadata from the local network. Obtain the authenticated device token through the setup guide. The legacy class-specific DiscoverDevices method and OnDiscovered event are synchronous discovery entry points.

```csharp
using System;
using System.Threading.Tasks;
using MiHomeLib.MiioDevices;

public static class XiaomiAirHumidifierV1DiscoveryWikiExample
{
    public static async Task DiscoverAsync()
    {
        var devices = await MiioDiscovery.DiscoverAsync();
        foreach (var device in devices)
            Console.WriteLine($"{device.Ip} {device.DeviceType} {device.Serial}");
    }
}
```

## Behavior and units

Use GetStatusAsync for a fresh status snapshot. GetTemperature returns degrees Celsius and GetHumidity/GetTargetHumidity return percentages. Mode and Brightness values are listed below.

The static OnDiscovered event and DiscoverDevices support optional LAN discovery. Shared async discovery is available through MiioDiscovery.DiscoverAsync.

Snapshot properties are local values from that read. For nonrepeatable commands, a lost response can leave the outcome unknown. Inspect device state before deciding whether to resend an action.

## Events

- `Action<string, string, string, string> OnDiscovered`.

## Constructors

- `XiaomiAirHumidifierV1(string ip, string token)`.

## Methods

Async counterparts perform the same operation and return a Task or Task result. Synchronous methods wait for the operation to finish.

- `XiaomiAirHumidifierV1.DeviceStatus GetStatus()` — Reads the current status in one request without retaining a cached state. Async counterpart `GetStatusAsync`.
- `void DiscoverDevices()`.
- `bool GetPowerState()`. Async counterpart `GetPowerStateAsync`.
- `void TurnOn()`. Async counterpart `TurnOnAsync`.
- `void TurnOff()`. Async counterpart `TurnOffAsync`.
- `XiaomiAirHumidifierV1.Mode GetMode()`. Async counterpart `GetModeAsync`.
- `void SetMode(XiaomiAirHumidifierV1.Mode mode)`. Async counterpart `SetModeAsync`.
- `float GetTemperature()`. Async counterpart `GetTemperatureAsync`.
- `int GetHumidity()`. Async counterpart `GetHumidityAsync`.
- `XiaomiAirHumidifierV1.Brightness GetBrightness()`. Async counterpart `GetBrightnessAsync`.
- `void SetBrightness(XiaomiAirHumidifierV1.Brightness brightness)`. Async counterpart `SetBrightnessAsync`.
- `int GetTargetHumidity()`. Async counterpart `GetTargetHumidityAsync`.
- `bool GetBuzzerEnabled()`. Async counterpart `GetBuzzerEnabledAsync`.
- `void SetBuzzerEnabled(bool enabled)` — Sets whether buzzer is enabled on the device. Async counterpart `SetBuzzerEnabledAsync`.
- `bool GetChildLockEnabled()`. Async counterpart `GetChildLockEnabledAsync`.
- `void SetChildLockEnabled(bool enabled)` — Sets whether child lock is enabled on the device. Async counterpart `SetChildLockEnabledAsync`.

## Value types

- `Mode` values are `Silent = 0`, `Medium = 1`, `High = 2`.
- `Brightness` values are `Bright = 0`, `Dim = 1`, `Off = 2`.
- `DeviceStatus` contains `bool IsTurnedOn`, `XiaomiAirHumidifierV1.Mode Mode`, `float Temperature`, `int Humidity`, `XiaomiAirHumidifierV1.Brightness LedBrightness`, `bool IsBuzzerOn`, `bool IsChildLockOn`, `int TargetHumidity`.

[Wiki home](./Home) · [Release notes](./Release-Notes-3.0) · [Migration guide](./Migration-3.0)

## Calling from synchronous code

Synchronous methods are obsolete in MiHomeLib 3.5 and are scheduled for removal in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example assumes an initialized `XiaomiAirHumidifierV1` named `device`.

```csharp
device.TurnOnAsync().GetAwaiter().GetResult();
var isOn = device.GetPowerStateAsync().GetAwaiter().GetResult();
Console.WriteLine(isOn);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
