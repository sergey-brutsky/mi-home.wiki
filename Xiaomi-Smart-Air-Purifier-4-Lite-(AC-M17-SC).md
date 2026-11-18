# XiaomiSmartAirPurifier4Lite (AC-M17-SC)

Version 3.0 API. Namespace `MiHomeLib.MiioDevices`.

## Connection

Before using this device you need to get ip/token\
Please follow [this guide](https://github.com/al-one/hass-xiaomi-miot/tree/3fd43dd16f37390ae258654592b36847e81265a2?tab=readme-ov-file#obtain-miio-token) to get them

Construct the device with its IP and token, and dispose it when finished. Constructors can perform network initialization. Get methods request fresh values. Methods with Async suffix return tasks, and synchronous methods wait for the same operation. Commands can change device settings or start physical actions.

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

On firmware 2.2.6_0037, the MIoT device-information service returned hello placeholders. GetDeviceInformation preserves these raw values. Inherited FirmwareVersion and other miIO.info metadata are separate.

Reads were checked on the physical purifier. Writes, filter resets and firmware debug/heartbeat settings require verification on the target firmware. MIoT notification events are not exposed through this local request/response client.

Snapshot properties are local values from that read. For nonrepeatable commands, a lost response can leave the outcome unknown. Inspect device state before deciding whether to resend an action.

## Constructors

- `XiaomiSmartAirPurifier4Lite(string ip, string token)`.

## Properties

- `uint UptimeSeconds`.
- `string MiioVersion`.
- `string Mac`.
- `string FirmwareVersion`.
- `string Hardware`.
- `MiotGenericDevice.WifiSettings Wifi`.
- `MiotGenericDevice.NetifSettings Network`.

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

Async counterparts perform the same operation and return a Task or Task result. Synchronous methods wait for the operation to finish.

- `XiaomiSmartAirPurifier4Lite.DeviceStatus GetStatus()` — Reads eight current power, mode, environment and motor properties in one request. Async counterpart `GetStatusAsync`.
- `XiaomiSmartAirPurifier4Lite.DeviceSettings GetSettings()` — Reads operation mode, sound, display, child lock and favorite-mode fan level in one request. Async counterpart `GetSettingsAsync`.
- `XiaomiSmartAirPurifier4Lite.FilterInfo GetFilterInfo()` — Reads filter life, used hours and remaining days in one request. Async counterpart `GetFilterInfoAsync`.
- `XiaomiSmartAirPurifier4Lite.DeviceInformation GetDeviceInformation()` — Reads raw manufacturer, model, device ID, firmware revision and serial number from MIoT service 1. Firmware may return placeholder strings. Async counterpart `GetDeviceInformationAsync`.
- `bool GetPowerState()` — Get power state on/off Async counterpart `GetPowerStateAsync`.
- `void TurnOn()` — Turn on the air purifier Async counterpart `TurnOnAsync`.
- `void TurnOff()` — Turn off the air purifier Async counterpart `TurnOffAsync`.
- `void TogglePower()` — Toggle power on the air purifier Async counterpart `TogglePowerAsync`.
- `FaultState GetDeviceFaultState()` — Get device fault state Async counterpart `GetDeviceFaultStateAsync`.
- `OperationMode GetMode()` — Get/Set operation mode: Auto, Sleep, Favorite Async counterpart `GetModeAsync`.
- `void SetMode(OperationMode value)` — Sets Mode on the device. Async counterpart `SetModeAsync`.
- `byte GetHumidity()` — Get relative humidity percentage Async counterpart `GetHumidityAsync`.
- `ushort GetPm25Density()` — Get PM2.5 density in µg/m³ Async counterpart `GetPm25DensityAsync`.
- `float GetTemperature()` — Get temperature in degrees Celsius Async counterpart `GetTemperatureAsync`.
- `AirQuality GetAirQuality()` — Get air quality level Async counterpart `GetAirQualityAsync`.
- `byte GetFilterLifeLevel()` — Get filter life level percentage Async counterpart `GetFilterLifeLevelAsync`.
- `ushort GetFilterUsedTime()` — Get filter used time in hours Async counterpart `GetFilterUsedTimeAsync`.
- `ushort GetFilterLeftTime()` — Get filter left time in days Async counterpart `GetFilterLeftTimeAsync`.
- `void ResetFilterLife()` — Reset filter life Async counterpart `ResetFilterLifeAsync`.
- `ushort GetFilterUsedTimeDebug()` — Firmware debug counter for filter usage, in hours. Writing changes the service value and requires hardware verification. Async counterpart `GetFilterUsedTimeDebugAsync`.
- `void SetFilterUsedTimeDebug(ushort value)` — Sets FilterUsedTimeDebug on the device. Async counterpart `SetFilterUsedTimeDebugAsync`.
- `bool GetBuzzerEnabled()` — Enable/disable buzzer Async counterpart `GetBuzzerEnabledAsync`.
- `void SetBuzzerEnabled(bool value)` — Sets BuzzerEnabled on the device. Async counterpart `SetBuzzerEnabledAsync`.
- `ScreenBrightness GetScreenBrightness()` — Get/Set screen brightness: Off, Bright, Brightest Async counterpart `GetScreenBrightnessAsync`.
- `void SetScreenBrightness(ScreenBrightness value)` — Sets ScreenBrightness on the device. Async counterpart `SetScreenBrightnessAsync`.
- `bool GetChildLockEnabled()` — Enable/disable child lock Async counterpart `GetChildLockEnabledAsync`.
- `void SetChildLockEnabled(bool value)` — Sets ChildLockEnabled on the device. Async counterpart `SetChildLockEnabledAsync`.
- `ushort GetMotorSpeedRpm()` — Get motor speed in RPM Async counterpart `GetMotorSpeedRpmAsync`.
- `byte GetFanLevel()` — Get/Set the favorite-mode fan level, range [0, 14]. Select Favorite mode separately to use it. Async counterpart `GetFanLevelAsync`.
- `void SetFanLevel(byte value)` — Sets FanLevel on the device. Async counterpart `SetFanLevelAsync`.
- `void ToggleMode()` — Toggle operation mode Async counterpart `ToggleModeAsync`.
- `ushort GetAqiUpdateHeartbeat()` — Firmware AQI update heartbeat (10/1), from 0 to 65535. Units and the effect of zero are undocumented. Async counterpart `GetAqiUpdateHeartbeatAsync`.
- `void SetAqiUpdateHeartbeat(ushort value)` — Sets AqiUpdateHeartbeat on the device. Async counterpart `SetAqiUpdateHeartbeatAsync`.

## Value types

- `DeviceStatus` contains `bool IsTurnedOn`, `FaultState DeviceFaultState`, `OperationMode Mode`, `byte Humidity`, `ushort Pm25Density`, `float Temperature`, `AirQuality AirQuality`, `ushort MotorSpeedRpm`.
- `DeviceSettings` contains `OperationMode Mode`, `bool BuzzerEnabled`, `ScreenBrightness ScreenBrightness`, `bool ChildLockEnabled`, `byte FanLevel`.
- `FilterInfo` contains `byte LifePercent`, `ushort UsedHours`, `ushort RemainingDays`.
- `DeviceInformation` contains `string Manufacturer`, `string Model`, `string DeviceId`, `string FirmwareRevision`, `string SerialNumber`.

Additional enums in `MiHomeLib.MiioDevices` are `OperationMode` (Auto, Sleep, Favorite), `ScreenBrightness` (Off, Bright, Brightest), `FaultState` (NoFaults, Motor, Pm25Sensor) and `AirQuality` (Excellent, Good, Moderate, Poor, HeavyPollution, Hazardous).

- `MiotGenericDevice.WifiSettings` contains `string Ssid`, `string Bssid`, `int Rssi`, `int Freq`.
- `MiotGenericDevice.NetifSettings` contains `string Ip`, `string Mask`, `string Gateway`.

[Wiki home](./Home) · [Release notes](./Release-Notes-3.0) · [Migration guide](./Migration-3.0)
