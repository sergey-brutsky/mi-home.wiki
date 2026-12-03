# XiaomiRobotVacuumX20Plus (X20 Plus)

Version 4.0 API. Namespace `MiHomeLib.MiioDevices`.

## Connection

Obtain the device IP address and miio token before connecting. Use the token-extraction instructions for the device's firmware. [Token guide](https://github.com/al-one/hass-xiaomi-miot#obtain-miio-token)

Construct the device with its IP and token, and dispose it when finished. Constructors make no network requests; the first call that needs the connection makes it. Get methods request fresh values. Every operation is asynchronous and accepts an optional `CancellationToken`. Commands can change device settings or start physical actions.

```csharp
using System;
using System.Threading.Tasks;
using MiHomeLib.MiioDevices;

public static class XiaomiRobotVacuumX20PlusWikiExample
{
    public static async Task ReadAsync(string ip, string token)
    {
        using var device = new XiaomiRobotVacuumX20Plus(ip, token);
        var status = await device.GetStatusAsync();
        Console.WriteLine(status);
    }
}
```

## Behavior and units

Grouped reads include status, settings, DND, consumables, cleaning statistics, diagnostics, firmware switches, voice settings and the raw schedule. GetDiagnostics returns per-property errors for unsupported properties. Cleaning area values preserve the firmware's numeric representation, with units requiring verification.

SuctionMode values run from 0 through 3 and WaterLevel from 1 through 3. Mop-wash reminder accepts 0 through 120 minutes and volume 0 through 100. DND times use the robot's configured time zone with whole-minute precision.

StartRoomCleaning needs caller-supplied positive, unique short room segment IDs and positive repeat counts. Room order follows input order. StartCustomCleaning accepts workMode 0 through 50 and a JSON object encoded as a string.

Dock actions include dust collection, mop washing, drying, stopping drying and ejecting. Consumable resets affect the selected lifetime counter.

RemoteControlMoveStep and SetExtendedSwitch are experimental firmware operations. Voice-package installation requires an absolute HTTP(S) URL, a 32-character hexadecimal MD5 checksum and a positive byte size. Schedule data retains the firmware string format.

Reads were verified on firmware 4.5.6_1087. Movement, dock actions, voice installation, room cleaning and other writes require target-hardware validation. Map retrieval is outside the implemented local API; room IDs must be supplied externally.

Snapshot properties are local values from that read. For nonrepeatable commands, a lost response can leave the outcome unknown. Inspect device state before deciding whether to resend an action.

## Constructors

- `XiaomiRobotVacuumX20Plus(string ip, string token)`.
- `XiaomiRobotVacuumX20Plus(MiioDeviceOptions options)`.

## Device information

The constructor caches nothing. Call `await GetInfoAsync()` for a fresh `MiioDeviceInfo` with `Model`, `FirmwareVersion`, `Hardware`, `MiioVersion`, `Mac`, `UptimeSeconds`, `Wifi` and `Network`.

## Command example

Calling this helper sends the illustrated command or settings to the selected device.

```csharp
using System.Threading.Tasks;
using MiHomeLib.MiioDevices;

public static class XiaomiRobotVacuumX20PlusControlWikiExample
{
    public static async Task ConfigureCleaningAsync(XiaomiRobotVacuumX20Plus vacuum)
    {
        await vacuum.SetSuctionModeAsync(XiaomiRobotVacuumX20Plus.SuctionMode.Standard);
        await vacuum.SetWaterLevelAsync(XiaomiRobotVacuumX20Plus.WaterLevel.Low);
    }
}
```

## Methods

All methods are asynchronous and accept an optional `CancellationToken`. Synchronous methods were removed in 4.0.

- `Task StartCleaningAsync(CancellationToken cancellationToken = default)` — Start cleaning.
- `Task StopCleaningAsync(CancellationToken cancellationToken = default)` — Stop cleaning (stops the cleaning task entirely, not just pause).
- `Task PauseAsync(CancellationToken cancellationToken = default)` — Pause cleaning.
- `Task GoHomeAsync(CancellationToken cancellationToken = default)` — Go to the dock station for charging.
- `Task FindMeAsync(CancellationToken cancellationToken = default)` — Find the vacuum via voice/sound notification (locate my robot).
- `Task<XiaomiRobotVacuumX20Plus.DeviceStatus> GetStatusAsync(CancellationToken cancellationToken = default)` — Reads current state, battery, fault and cleaning counters in one request.
- `Task<XiaomiRobotVacuumX20Plus.ConsumablesInfo> GetConsumablesAsync(CancellationToken cancellationToken = default)` — Reads main brush, side brush, filter and mop lifetime counters.
- `Task<XiaomiRobotVacuumX20Plus.CleaningStatistics> GetCleaningStatisticsAsync(CancellationToken cancellationToken = default)` — Reads lifetime cleaning statistics without caching them.
- `Task<IReadOnlyList<XiaomiRobotVacuumX20Plus.DiagnosticProperty>> GetDiagnosticsAsync(CancellationToken cancellationToken = default)` — Reads extended firmware properties in batches of ten. Unsupported properties carry an Error instead of aborting the snapshot.
- `Task StartDustCollectionAsync(CancellationToken cancellationToken = default)` — Starts dust collection at the dock.
- `Task StartMopWashingAsync(CancellationToken cancellationToken = default)` — Starts washing the mop pads.
- `Task StartDryingAsync(CancellationToken cancellationToken = default)` — Starts drying the mop pads.
- `Task StopDryingAsync(CancellationToken cancellationToken = default)` — Stops drying the mop pads.
- `Task EjectFromDockAsync(CancellationToken cancellationToken = default)` — Invokes the dock eject action.
- `Task PlaySoundAsync(CancellationToken cancellationToken = default)` — Plays the robot's sample sound.
- `Task ResetConsumableAsync(XiaomiRobotVacuumX20Plus.ConsumableType consumable, CancellationToken cancellationToken = default)` — Resets one consumable's lifetime counter after replacement.
- `Task RemoteControlMoveStepAsync(int velocity, int rotation, bool playSound = false, CancellationToken cancellationToken = default)` — Sends one experimental remote-control step using firmware-native velocity and rotation values. Zeroes request a stop. The command is sent once.
- `Task StartRoomCleaningAsync(IReadOnlyList<XiaomiRobotVacuumX20Plus.RoomSelection> rooms, CancellationToken cancellationToken = default)` — Starts rooms in input order using short map segment IDs supplied by the caller.
- `Task StartCustomCleaningAsync(int workMode, string data, CancellationToken cancellationToken = default)` — Starts a firmware-specific cleaning task. The data is an object encoded as JSON.
- `Task<XiaomiRobotVacuumX20Plus.DeviceSettings> GetSettingsAsync(CancellationToken cancellationToken = default)` — Reads suction, water, switches, volume, DND times and the robot's time zone.
- `Task<XiaomiRobotVacuumX20Plus.DndSettings> GetDndSettingsAsync(CancellationToken cancellationToken = default)` — Reads do-not-disturb times in the robot's configured time zone.
- `Task SetSuctionModeAsync(XiaomiRobotVacuumX20Plus.SuctionMode mode, CancellationToken cancellationToken = default)` — Sets the suction mode.
- `Task SetWaterLevelAsync(XiaomiRobotVacuumX20Plus.WaterLevel level, CancellationToken cancellationToken = default)` — Sets the mop water level.
- `Task SetResumeAfterChargingAsync(bool enabled, CancellationToken cancellationToken = default)` — Enables or disables resuming cleaning after charging.
- `Task SetCarpetBoostAsync(bool enabled, CancellationToken cancellationToken = default)` — Enables or disables carpet suction boost.
- `Task SetChildLockAsync(bool enabled, CancellationToken cancellationToken = default)` — Enables or disables the child lock.
- `Task SetMopWashReminderAsync(int minutes, CancellationToken cancellationToken = default)` — Sets the mop washing reminder from 0 to 120 minutes.
- `Task SetVolumeAsync(int volume, CancellationToken cancellationToken = default)` — Sets volume from 0 to 100 percent.
- `Task SetDndEnabledAsync(bool enabled, CancellationToken cancellationToken = default)` — Enables or disables do-not-disturb.
- `Task SetDndStartTimeAsync(TimeSpan time, CancellationToken cancellationToken = default)` — Sets the DND start time, with minute precision, in the robot's configured time zone.
- `Task SetDndEndTimeAsync(TimeSpan time, CancellationToken cancellationToken = default)` — Sets the DND end time, with minute precision, in the robot's configured time zone.
- `Task<IReadOnlyDictionary<string, JsonElement>> GetExtendedSwitchesAsync(CancellationToken cancellationToken = default)` — Reads firmware k/v switches, retaining unknown keys and JSON value types.
- `Task SetExtendedSwitchAsync(string key, int value, CancellationToken cancellationToken = default)` — Writes one experimental firmware k/v switch. Writable support and key meanings require hardware verification.
- `Task<XiaomiRobotVacuumX20Plus.VoiceSettings> GetVoiceSettingsAsync(CancellationToken cancellationToken = default)` — Reads the active voice packet and its installation progress.
- `Task SetVoicePacketAsync(string packetId, CancellationToken cancellationToken = default)` — Selects a voice packet ID supported by the robot's firmware.
- `Task InstallVoicePackageAsync(string packetId, string url, string md5, int sizeBytes, CancellationToken cancellationToken = default)` — Requests installation of a voice package from a caller-supplied URL. Requires verification on the target firmware.
- `Task<XiaomiRobotVacuumX20Plus.CleaningSchedule> GetCleaningScheduleAsync(CancellationToken cancellationToken = default)` — Reads the complete firmware schedule string and its time zone. Unknown fields are preserved.
- `Task SetCleaningScheduleAsync(string data, CancellationToken cancellationToken = default)` — Writes timer-clean data in the firmware's format, as captured from the application or a previous read.
- `Task DeleteCleaningScheduleAsync(string timerId, CancellationToken cancellationToken = default)` — Deletes a schedule by its firmware timer ID.

## Value types

- `VacuumState` values are `Sweeping = 1`, `Idle = 2`, `Paused = 3`, `Error = 4`, `ReturningToDock = 5`, `Charging = 6`, `Mopping = 7`, `Drying = 8`, `WashingMop = 9`, `ReturningToWash = 10`, `BuildingMap = 11`, `SweepingAndMopping = 12`, `ChargingCompleted = 13`, `Upgrading = 14`, `WaterInspecting = 19`, `WashingPaused = 21`, `CollectingDust = 22`, `RemoteCleaning = 23`.
- `ChargingState` values are `Charging = 1`, `NotCharging = 2`, `ReturningToDock = 5`.
- `SuctionMode` values are `Silent = 0`, `Standard = 1`, `Strong = 2`, `Max = 3`.
- `WaterLevel` values are `Low = 1`, `Medium = 2`, `High = 3`.
- `ConsumableType` values are `MainBrush = 9`, `SideBrush = 10`, `Filter = 11`, `Mop = 18`.
- `DeviceStatus` contains `XiaomiRobotVacuumX20Plus.VacuumState State`, `byte FaultCode`, `byte BatteryPercent`, `XiaomiRobotVacuumX20Plus.ChargingState Charging`, `uint WorkMode`, `uint TaskStatus`, `uint CleaningMinutes`, `uint CleaningArea`, `byte WashStation`, `ushort DryingMinutesLeft`.
- `Consumable` contains `ushort RemainingHours`, `byte RemainingPercent`.
- `ConsumablesInfo` contains `XiaomiRobotVacuumX20Plus.Consumable MainBrush`, `XiaomiRobotVacuumX20Plus.Consumable SideBrush`, `XiaomiRobotVacuumX20Plus.Consumable Filter`, `XiaomiRobotVacuumX20Plus.Consumable Mop`.
- `CleaningStatistics` contains `uint FirstCleaningTimestamp`, `uint TotalCleaningMinutes`, `uint TotalCleaningCount`, `uint TotalCleaningArea`.
- `DndSettings` contains `bool Enabled`, `TimeSpan StartTime`, `TimeSpan EndTime`.
- `DeviceSettings` contains `XiaomiRobotVacuumX20Plus.SuctionMode Suction`, `XiaomiRobotVacuumX20Plus.WaterLevel Water`, `bool ResumeAfterCharging`, `bool CarpetBoost`, `bool ChildLock`, `byte Volume`, `XiaomiRobotVacuumX20Plus.DndSettings DoNotDisturb`, `string TimeZone`.
- `DiagnosticProperty` contains `int ServiceId`, `int PropertyId`, `string Name`, `string Value`, `string Error`, `bool IsAvailable`.
- `RoomSelection` contains `int RoomId`, `int RepeatCount`, `XiaomiRobotVacuumX20Plus.SuctionMode Suction`, `XiaomiRobotVacuumX20Plus.WaterLevel Water`.
- `CleaningSchedule` contains `string Data`, `string TimeZone`.
- `VoiceSettings` contains `string PacketId`, `string State`, `int Progress`.

- `MiioWifiInfo` contains `string Ssid`, `string Bssid`, `int Rssi`, `int Frequency`.
- `MiioNetworkInfo` contains `string Ip`, `string Mask`, `string Gateway`.

[Wiki home](./Home) · [Release notes](./Release-Notes-4.0) · [Migration guide](./Migration-4.0)

## Calling from synchronous code

Synchronous methods were removed in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example builds the objects it needs and blocks on the asynchronous calls.

```csharp
var device = new MiHomeLib.MiioDevices.XiaomiRobotVacuumX20Plus(ip, token);
device.StartCleaningAsync().GetAwaiter().GetResult();
var value = device.GetStatusAsync().GetAwaiter().GetResult();
Console.WriteLine(value);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
