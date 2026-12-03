# XiaomiRobotVacuumMop3C (B106CN)

Version 4.0 API. Namespace `MiHomeLib.MiioDevices`.

## Connection

Obtain the device IP address and miio token before connecting. Use the token-extraction instructions for the device's firmware. [Token guide](https://github.com/al-one/hass-xiaomi-miot#obtain-miio-token)

Construct the device with its IP and token, and dispose it when finished. Constructors make no network requests; the first call that needs the connection makes it. Get methods request fresh values. Every operation is asynchronous and accepts an optional `CancellationToken`. Commands can change device settings or start physical actions.

```csharp
using System;
using System.Threading.Tasks;
using MiHomeLib.MiioDevices;

public static class XiaomiRobotVacuumMop3CWikiExample
{
    public static async Task ReadAsync(string ip, string token)
    {
        using var device = new XiaomiRobotVacuumMop3C(ip, token);
        var status = await device.GetStatusAsync();
        Console.WriteLine(status);
    }
}
```

## Behavior and units

GetStatusAsync returns a snapshot. GetStateAsync returns the Status enum. GetDndSettingsAsync returns NoDisturbingSettings, and GetConsumablesAsync returns SweepConsumables. SetVoiceLevel accepts 0 through 10. StopCleaning stops the task, and GoHome requests charging.

Snapshot properties are local values from that read. For nonrepeatable commands, a lost response can leave the outcome unknown. Inspect device state before deciding whether to resend an action.

## Constructors

- `XiaomiRobotVacuumMop3C(string ip, string token)`.
- `XiaomiRobotVacuumMop3C(MiioDeviceOptions options)`.

## Device information

The constructor caches nothing. Call `await GetInfoAsync()` for a fresh `MiioDeviceInfo` with `Model`, `FirmwareVersion`, `Hardware`, `MiioVersion`, `Mac`, `UptimeSeconds`, `Wifi` and `Network`.

## Methods

All methods are asynchronous and accept an optional `CancellationToken`. Synchronous methods were removed in 4.0.

- `Task<XiaomiRobotVacuumMop3C.DeviceStatus> GetStatusAsync(CancellationToken cancellationToken = default)` — Reads the current state and settings in one MIoT request.
- `Task<ushort> GetBatteryPercentAsync(CancellationToken cancellationToken = default)` — Returns vacuum battery percentage.
- `Task<XiaomiRobotVacuumMop3C.Status> GetStateAsync(CancellationToken cancellationToken = default)` — Returns vacuum status.
- `Task SetCleaningModeAsync(XiaomiRobotVacuumMop3C.CleaningMode cleaningMode, CancellationToken cancellationToken = default)` — Set up cleaning mode of the vacuum.
- `Task<XiaomiRobotVacuumMop3C.CleaningMode> GetCleaningModeAsync(CancellationToken cancellationToken = default)` — Returns cleaning mode of the vacuum.
- `Task SetSweepTypeAsync(XiaomiRobotVacuumMop3C.SweepType sweepType, CancellationToken cancellationToken = default)` — Set sweep type for vacuum.
- `Task<XiaomiRobotVacuumMop3C.SweepType> GetSweepTypeAsync(CancellationToken cancellationToken = default)` — Get type of cleaning sweep.
- `Task FindMeAsync(CancellationToken cancellationToken = default)` — Find the vacuum via voice search.
- `Task StartCleaningAsync(XiaomiRobotVacuumMop3C.CleaningType ct, CancellationToken cancellationToken = default)` — Start cleaning with selected mode.
- `Task StopCleaningAsync(CancellationToken cancellationToken = default)` — Stop cleaning (only stop !, no return to the dock station).
- `Task GoHomeAsync(CancellationToken cancellationToken = default)` — Go to the dock station for charging.
- `Task SetVoiceLevelAsync(ushort level, CancellationToken cancellationToken = default)` — Set vacuum voice level.
- `Task<ushort> GetVoiceLevelAsync(CancellationToken cancellationToken = default)` — Get vacuum voice level Voice level is in range 0 - 10, with step 1.
- `Task<XiaomiRobotVacuumMop3C.NoDisturbingSettings> GetDndSettingsAsync(CancellationToken cancellationToken = default)` — Get vacuum no disturbing settings.
- `Task<XiaomiRobotVacuumMop3C.SweepConsumables> GetConsumablesAsync(CancellationToken cancellationToken = default)` — Get sweep consumables info.

## Value types

- `Status` values are `Sleep = 0`, `Idle = 1`, `Paused = 2`, `GoCharging = 3`, `Charging = 4`, `Sweeping = 5`, `SweepingAndMopping = 6`, `Mopping = 7`, `Upgrading = 8`.
- `CleaningMode` values are `Sweep = 0`, `SweepAndMop = 1`, `Mop = 2`.
- `SweepType` values are `Global = 0`, `Mop = 1`, `Edge = 2`, `Area = 3`, `Point = 4`, `Remote = 5`, `Explore = 6`, `Room = 7`, `Floor = 8`.
- `CleaningType` values are `GlobalSweep = 1`, `OnlySweep = 3`, `SweepAndMop = 5`, `OnlyMop = 6`.
- `DeviceStatus` contains `XiaomiRobotVacuumMop3C.Status State`, `ushort BatteryPercent`, `XiaomiRobotVacuumMop3C.CleaningMode CleaningMode`, `XiaomiRobotVacuumMop3C.SweepType SweepType`, `ushort VoiceLevel`.
- `NoDisturbingSettings` contains `bool IsNoDisturbingEnabled`, `int DndStartingHour`, `int DndStartingMinute`, `int DndEndingHour`, `int DndEndingMinute`.
- `SweepConsumables` contains `uint SideBrushLifeHours`, `ushort SideBrushLifePercent`, `ushort MainBrushLifePercent`, `uint MainBrushLifeHours`, `ushort HepaFilterLifePercent`, `uint HepaFilterLifeHours`, `ushort MopLifePercent`, `uint MopLifeHours`.

- `MiioWifiInfo` contains `string Ssid`, `string Bssid`, `int Rssi`, `int Frequency`.
- `MiioNetworkInfo` contains `string Ip`, `string Mask`, `string Gateway`.

[Wiki home](./Home) · [Release notes](./Release-Notes-4.0) · [Migration guide](./Migration-4.0)

## Calling from synchronous code

Synchronous methods were removed in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example builds the objects it needs and blocks on the asynchronous calls.

```csharp
var device = new MiHomeLib.MiioDevices.XiaomiRobotVacuumMop3C(ip, token);
device.GoHomeAsync().GetAwaiter().GetResult();
var value = device.GetBatteryPercentAsync().GetAwaiter().GetResult();
Console.WriteLine(value);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
