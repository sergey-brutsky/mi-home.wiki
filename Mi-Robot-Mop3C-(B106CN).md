# XiaomiRobotVacuumMop3C (B106CN)

Version 3.0 API. Namespace `MiHomeLib.MiioDevices`.

## Connection

Obtain the device IP address and miio token before connecting. Use the token-extraction instructions for the device's firmware. [Token guide](https://github.com/al-one/hass-xiaomi-miot#obtain-miio-token)

Construct the device with its IP and token, and dispose it when finished. Constructors can perform network initialization. Get methods request fresh values. Methods with Async suffix return tasks, and synchronous methods wait for the same operation. Commands can change device settings or start physical actions.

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

- `XiaomiRobotVacuumMop3C.DeviceStatus GetStatus()` — Reads the current state and settings in one MIoT request. Async counterpart `GetStatusAsync`.
- `ushort GetBatteryPercent()` — Returns vacuum battery percentage Async counterpart `GetBatteryPercentAsync`.
- `XiaomiRobotVacuumMop3C.Status GetState()` — Returns vacuum status Async counterpart `GetStateAsync`.
- `void SetCleaningMode(XiaomiRobotVacuumMop3C.CleaningMode cleaningMode)` — Set up cleaning mode of the vacuum Async counterpart `SetCleaningModeAsync`.
- `XiaomiRobotVacuumMop3C.CleaningMode GetCleaningMode()` — Returns cleaning mode of the vacuum Async counterpart `GetCleaningModeAsync`.
- `void SetSweepType(XiaomiRobotVacuumMop3C.SweepType sweepType)` — Set sweep type for vacuum Async counterpart `SetSweepTypeAsync`.
- `XiaomiRobotVacuumMop3C.SweepType GetSweepType()` — Get type of cleaning sweep Async counterpart `GetSweepTypeAsync`.
- `void FindMe()` — Find the vacuum via voice search Async counterpart `FindMeAsync`.
- `void StartCleaning(XiaomiRobotVacuumMop3C.CleaningType ct)` — Start cleaning with selected mode Async counterpart `StartCleaningAsync`.
- `void StopCleaning()` — Stop cleaning (only stop !, no return to the dock station) Async counterpart `StopCleaningAsync`.
- `void GoHome()` — Go to the dock station for charging Async counterpart `GoHomeAsync`.
- `void SetVoiceLevel(ushort level)` — Set vacuum voice level Async counterpart `SetVoiceLevelAsync`.
- `ushort GetVoiceLevel()` — Get vacuum voice level Voice level is in range 0 - 10, with step 1 Async counterpart `GetVoiceLevelAsync`.
- `XiaomiRobotVacuumMop3C.NoDisturbingSettings GetDndSettings()` — Get vacuum no disturbing settings Async counterpart `GetDndSettingsAsync`.
- `XiaomiRobotVacuumMop3C.SweepConsumables GetConsumables()` — Get sweep consumables info Async counterpart `GetConsumablesAsync`.

## Value types

- `Status` values are `Sleep = 0`, `Idle = 1`, `Paused = 2`, `GoCharging = 3`, `Charging = 4`, `Sweeping = 5`, `SweepingAndMopping = 6`, `Mopping = 7`, `Upgrading = 8`.
- `CleaningMode` values are `Sweep = 0`, `SweepAndMop = 1`, `Mop = 2`.
- `SweepType` values are `Global = 0`, `Mop = 1`, `Edge = 2`, `Area = 3`, `Point = 4`, `Remote = 5`, `Explore = 6`, `Room = 7`, `Floor = 8`.
- `CleaningType` values are `GlobalSweep = 1`, `OnlySweep = 3`, `SweepAndMop = 5`, `OnlyMop = 6`.
- `DeviceStatus` contains `XiaomiRobotVacuumMop3C.Status State`, `ushort BatteryPercent`, `XiaomiRobotVacuumMop3C.CleaningMode CleaningMode`, `XiaomiRobotVacuumMop3C.SweepType SweepType`, `ushort VoiceLevel`.
- `NoDisturbingSettings` contains `bool IsNoDisturbingEnabled`, `int DndStartingHour`, `int DndStartingMinute`, `int DndEndingHour`, `int DndEndingMinute`.
- `SweepConsumables` contains `uint SideBrushLifeHours`, `ushort SideBrushLifePercent`, `ushort MainBrushLifePercent`, `uint MainBrushLifeHours`, `ushort HepaFilterLifePercent`, `uint HepaFilterLifeHours`, `ushort MopLifePercent`, `uint MopLifeHours`.

- `MiotGenericDevice.WifiSettings` contains `string Ssid`, `string Bssid`, `int Rssi`, `int Freq`.
- `MiotGenericDevice.NetifSettings` contains `string Ip`, `string Mask`, `string Gateway`.

[Wiki home](./Home) · [Release notes](./Release-Notes-3.0) · [Migration guide](./Migration-3.0)

## Calling from synchronous code

Synchronous methods are obsolete in MiHomeLib 3.5 and are scheduled for removal in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example assumes an initialized `XiaomiRobotVacuumMop3C` named `device`.

```csharp
device.GoHomeAsync().GetAwaiter().GetResult();
var value = device.GetBatteryPercentAsync().GetAwaiter().GetResult();
Console.WriteLine(value);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
