# XiaomiSmartAirPurifier4Lite (AC-M17-SC)

Version 4.0 API. Namespace `MiHomeLib.MiioDevices`.

## Connection

Before using this device you need to get ip/token\
Please follow [this guide](https://github.com/al-one/hass-xiaomi-miot/tree/3fd43dd16f37390ae258654592b36847e81265a2?tab=readme-ov-file#obtain-miio-token) to get them

Construct the device with its IP and token, and dispose it when finished. Constructors make no network requests; the first call that needs the connection makes it. Get methods request fresh values. Every operation is asynchronous and accepts an optional `CancellationToken`. Commands can change device settings or start physical actions.

```csharp
using System;
using System.Threading.Tasks;
using MiHomeLib.MiioDevices;

public static class XiaomiSmartAirPurifier4LiteWikiExample
{
    public static async Task ReadAsync(string ip, string token)
    {
        using var device = new XiaomiSmartAirPurifier4Lite(ip, token);
        var status = await device.GetStatusAsync();
        Console.WriteLine(status);
    }
}
```

## Behavior and units

GetStatusAsync, GetSettingsAsync and GetFilterInfoAsync read grouped snapshots. Temperature is in degrees Celsius, humidity in percent and PM2.5 in micrograms per cubic metre. Filter used time is in hours and remaining time in days.

Favorite fan level is 0 through 14. Select OperationMode.Favorite separately. FilterUsedTimeDebug accepts 0 through 3500 hours. AqiUpdateHeartbeat is firmware-native, from 0 through 65535; its units and the effect of zero require firmware verification.

On firmware 2.2.6_0037, the MIoT device-information service returned hello placeholders. GetDeviceInformation preserves these raw values. The `MiioDeviceInfo` returned by `GetInfoAsync()` is separate.

Reads were checked on the physical purifier. Writes, filter resets and firmware debug/heartbeat settings require verification on the target firmware. MIoT notification events are not exposed through this local request/response client.

Snapshot properties are local values from that read. For nonrepeatable commands, a lost response can leave the outcome unknown. Inspect device state before deciding whether to resend an action.

## Constructors

- `XiaomiSmartAirPurifier4Lite(string ip, string token)`.
- `XiaomiSmartAirPurifier4Lite(MiioDeviceOptions options)`.

## Device information

The constructor caches nothing. Call `await GetInfoAsync()` for a fresh `MiioDeviceInfo` with `Model`, `FirmwareVersion`, `Hardware`, `MiioVersion`, `Mac`, `UptimeSeconds`, `Wifi` and `Network`.

## Command example

Calling this helper sends the illustrated command or settings to the selected device.

```csharp
using System.Threading.Tasks;
using MiHomeLib.MiioDevices;

public static class XiaomiSmartAirPurifier4LiteControlWikiExample
{
    public static async Task SetFavoriteModeAsync(XiaomiSmartAirPurifier4Lite purifier)
    {
        await purifier.SetModeAsync(OperationMode.Favorite);
        await purifier.SetFanLevelAsync(7);
    }
}
```

## Methods

All methods are asynchronous and accept an optional `CancellationToken`. Synchronous methods were removed in 4.0.

- `Task<XiaomiSmartAirPurifier4Lite.DeviceStatus> GetStatusAsync(CancellationToken cancellationToken = default)` — Reads eight current power, mode, environment and motor properties in one request.
- `Task<XiaomiSmartAirPurifier4Lite.DeviceSettings> GetSettingsAsync(CancellationToken cancellationToken = default)` — Reads operation mode, sound, display, child lock and favorite-mode fan level in one request.
- `Task<XiaomiSmartAirPurifier4Lite.FilterInfo> GetFilterInfoAsync(CancellationToken cancellationToken = default)` — Reads filter life, used hours and remaining days in one request.
- `Task<XiaomiSmartAirPurifier4Lite.DeviceInformation> GetDeviceInformationAsync(CancellationToken cancellationToken = default)` — Reads raw manufacturer, model, device ID, firmware revision and serial number from MIoT service 1. Firmware may return placeholder strings.
- `Task<bool> GetPowerStateAsync(CancellationToken cancellationToken = default)` — Get power state on/off.
- `Task TurnOnAsync(CancellationToken cancellationToken = default)` — Turn on the air purifier.
- `Task TurnOffAsync(CancellationToken cancellationToken = default)` — Turn off the air purifier.
- `Task TogglePowerAsync(CancellationToken cancellationToken = default)` — Toggle power on the air purifier.
- `Task<FaultState> GetDeviceFaultStateAsync(CancellationToken cancellationToken = default)` — Get device fault state.
- `Task<OperationMode> GetModeAsync(CancellationToken cancellationToken = default)` — Get/Set operation mode: Auto, Sleep, Favorite.
- `Task SetModeAsync(OperationMode value, CancellationToken cancellationToken = default)` — Sets Mode on the device.
- `Task<byte> GetHumidityAsync(CancellationToken cancellationToken = default)` — Get relative humidity percentage.
- `Task<ushort> GetPm25DensityAsync(CancellationToken cancellationToken = default)` — Get PM2.5 density in µg/m³.
- `Task<float> GetTemperatureAsync(CancellationToken cancellationToken = default)` — Get temperature in degrees Celsius.
- `Task<AirQuality> GetAirQualityAsync(CancellationToken cancellationToken = default)` — Get air quality level.
- `Task<byte> GetFilterLifeLevelAsync(CancellationToken cancellationToken = default)` — Get filter life level percentage.
- `Task<ushort> GetFilterUsedTimeAsync(CancellationToken cancellationToken = default)` — Get filter used time in hours.
- `Task<ushort> GetFilterLeftTimeAsync(CancellationToken cancellationToken = default)` — Get filter left time in days.
- `Task ResetFilterLifeAsync(CancellationToken cancellationToken = default)` — Reset filter life.
- `Task<ushort> GetFilterUsedTimeDebugAsync(CancellationToken cancellationToken = default)` — Firmware debug counter for filter usage, in hours. Writing changes the service value and requires hardware verification.
- `Task SetFilterUsedTimeDebugAsync(ushort value, CancellationToken cancellationToken = default)` — Sets FilterUsedTimeDebug on the device.
- `Task<bool> GetBuzzerEnabledAsync(CancellationToken cancellationToken = default)` — Enable/disable buzzer.
- `Task SetBuzzerEnabledAsync(bool value, CancellationToken cancellationToken = default)` — Sets BuzzerEnabled on the device.
- `Task<ScreenBrightness> GetScreenBrightnessAsync(CancellationToken cancellationToken = default)` — Get/Set screen brightness: Off, Bright, Brightest.
- `Task SetScreenBrightnessAsync(ScreenBrightness value, CancellationToken cancellationToken = default)` — Sets ScreenBrightness on the device.
- `Task<bool> GetChildLockEnabledAsync(CancellationToken cancellationToken = default)` — Enable/disable child lock.
- `Task SetChildLockEnabledAsync(bool value, CancellationToken cancellationToken = default)` — Sets ChildLockEnabled on the device.
- `Task<ushort> GetMotorSpeedRpmAsync(CancellationToken cancellationToken = default)` — Get motor speed in RPM.
- `Task<byte> GetFanLevelAsync(CancellationToken cancellationToken = default)` — Get/Set the favorite-mode fan level, range [0, 14]. Select Favorite mode separately to use it.
- `Task SetFanLevelAsync(byte value, CancellationToken cancellationToken = default)` — Sets FanLevel on the device.
- `Task ToggleModeAsync(CancellationToken cancellationToken = default)` — Toggle operation mode.
- `Task<ushort> GetAqiUpdateHeartbeatAsync(CancellationToken cancellationToken = default)` — Firmware AQI update heartbeat (10/1), from 0 to 65535. Units and the effect of zero are undocumented.
- `Task SetAqiUpdateHeartbeatAsync(ushort value, CancellationToken cancellationToken = default)` — Sets AqiUpdateHeartbeat on the device.

## Value types

- `DeviceStatus` contains `bool IsTurnedOn`, `FaultState DeviceFaultState`, `OperationMode Mode`, `byte Humidity`, `ushort Pm25Density`, `float Temperature`, `AirQuality AirQuality`, `ushort MotorSpeedRpm`.
- `DeviceSettings` contains `OperationMode Mode`, `bool BuzzerEnabled`, `ScreenBrightness ScreenBrightness`, `bool ChildLockEnabled`, `byte FanLevel`.
- `FilterInfo` contains `byte LifePercent`, `ushort UsedHours`, `ushort RemainingDays`.
- `DeviceInformation` contains `string Manufacturer`, `string Model`, `string DeviceId`, `string FirmwareRevision`, `string SerialNumber`.

Additional enums in `MiHomeLib.MiioDevices` are `OperationMode` (Auto, Sleep, Favorite), `ScreenBrightness` (Off, Bright, Brightest), `FaultState` (NoFaults, Motor, Pm25Sensor) and `AirQuality` (Excellent, Good, Moderate, Poor, HeavyPollution, Hazardous).

- `MiioWifiInfo` contains `string Ssid`, `string Bssid`, `int Rssi`, `int Frequency`.
- `MiioNetworkInfo` contains `string Ip`, `string Mask`, `string Gateway`.

[Wiki home](./Home) · [Release notes](./Release-Notes-4.0) · [Migration guide](./Migration-4.0)

## Calling from synchronous code

Synchronous methods were removed in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example builds the objects it needs and blocks on the asynchronous calls.

```csharp
var device = new MiHomeLib.MiioDevices.XiaomiSmartAirPurifier4Lite(ip, token);
device.TurnOnAsync().GetAwaiter().GetResult();
var value = device.GetPowerStateAsync().GetAwaiter().GetResult();
Console.WriteLine(value);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
