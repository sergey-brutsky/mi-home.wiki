# XiaomiRobotVacuumX20Plus (X20 Plus)

Version 3.0 API. Namespace `MiHomeLib.MiioDevices`.

## Connection

Obtain the device IP address and miio token before connecting. Use the token-extraction instructions for the device's firmware. [Token guide](https://github.com/al-one/hass-xiaomi-miot#obtain-miio-token)

Construct the device with its IP and token, and dispose it when finished. Constructors can perform network initialization. Get methods request fresh values. Methods with Async suffix return tasks, and synchronous methods wait for the same operation. Commands can change device settings or start physical actions.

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

Async counterparts perform the same operation and return a Task or Task result. Synchronous methods wait for the operation to finish.

- `void StartCleaning()` — Start cleaning Async counterpart `StartCleaningAsync`.
- `void StopCleaning()` — Stop cleaning (stops the cleaning task entirely, not just pause) Async counterpart `StopCleaningAsync`.
- `void Pause()` — Pause cleaning Async counterpart `PauseAsync`.
- `void GoHome()` — Go to the dock station for charging Async counterpart `GoHomeAsync`.
- `void FindMe()` — Find the vacuum via voice/sound notification (locate my robot) Async counterpart `FindMeAsync`.
- `XiaomiRobotVacuumX20Plus.DeviceStatus GetStatus()` — Reads current state, battery, fault and cleaning counters in one request. Async counterpart `GetStatusAsync`.
- `XiaomiRobotVacuumX20Plus.ConsumablesInfo GetConsumables()` — Reads main brush, side brush, filter and mop lifetime counters. Async counterpart `GetConsumablesAsync`.
- `XiaomiRobotVacuumX20Plus.CleaningStatistics GetCleaningStatistics()` — Reads lifetime cleaning statistics without caching them. Async counterpart `GetCleaningStatisticsAsync`.
- `IReadOnlyList<XiaomiRobotVacuumX20Plus.DiagnosticProperty> GetDiagnostics()` — Reads extended firmware properties in batches of ten. Unsupported properties carry an Error instead of aborting the snapshot. Async counterpart `GetDiagnosticsAsync`.
- `void StartDustCollection()` — Starts dust collection at the dock. Async counterpart `StartDustCollectionAsync`.
- `void StartMopWashing()` — Starts washing the mop pads. Async counterpart `StartMopWashingAsync`.
- `void StartDrying()` — Starts drying the mop pads. Async counterpart `StartDryingAsync`.
- `void StopDrying()` — Stops drying the mop pads. Async counterpart `StopDryingAsync`.
- `void EjectFromDock()` — Invokes the dock eject action. Async counterpart `EjectFromDockAsync`.
- `void PlaySound()` — Plays the robot's sample sound. Async counterpart `PlaySoundAsync`.
- `void ResetConsumable(XiaomiRobotVacuumX20Plus.ConsumableType consumable)` — Resets one consumable's lifetime counter after replacement. Async counterpart `ResetConsumableAsync`.
- `void RemoteControlMoveStep(int velocity, int rotation, bool playSound = false)` — Sends one experimental remote-control step using firmware-native velocity and rotation values. Zeroes request a stop. The command is sent once. Async counterpart `RemoteControlMoveStepAsync`.
- `void StartRoomCleaning(IReadOnlyList<XiaomiRobotVacuumX20Plus.RoomSelection> rooms)` — Starts rooms in input order using short map segment IDs supplied by the caller. Async counterpart `StartRoomCleaningAsync`.
- `void StartCustomCleaning(int workMode, string data)` — Starts a firmware-specific cleaning task. The data is an object encoded as JSON. Async counterpart `StartCustomCleaningAsync`.
- `XiaomiRobotVacuumX20Plus.DeviceSettings GetSettings()` — Reads suction, water, switches, volume, DND times and the robot's time zone. Async counterpart `GetSettingsAsync`.
- `XiaomiRobotVacuumX20Plus.DndSettings GetDndSettings()` — Reads do-not-disturb times in the robot's configured time zone. Async counterpart `GetDndSettingsAsync`.
- `void SetSuctionMode(XiaomiRobotVacuumX20Plus.SuctionMode mode)` — Sets the suction mode. Async counterpart `SetSuctionModeAsync`.
- `void SetWaterLevel(XiaomiRobotVacuumX20Plus.WaterLevel level)` — Sets the mop water level. Async counterpart `SetWaterLevelAsync`.
- `void SetResumeAfterCharging(bool enabled)` — Enables or disables resuming cleaning after charging. Async counterpart `SetResumeAfterChargingAsync`.
- `void SetCarpetBoost(bool enabled)` — Enables or disables carpet suction boost. Async counterpart `SetCarpetBoostAsync`.
- `void SetChildLock(bool enabled)` — Enables or disables the child lock. Async counterpart `SetChildLockAsync`.
- `void SetMopWashReminder(int minutes)` — Sets the mop washing reminder from 0 to 120 minutes. Async counterpart `SetMopWashReminderAsync`.
- `void SetVolume(int volume)` — Sets volume from 0 to 100 percent. Async counterpart `SetVolumeAsync`.
- `void SetDndEnabled(bool enabled)` — Enables or disables do-not-disturb. Async counterpart `SetDndEnabledAsync`.
- `void SetDndStartTime(TimeSpan time)` — Sets the DND start time, with minute precision, in the robot's configured time zone. Async counterpart `SetDndStartTimeAsync`.
- `void SetDndEndTime(TimeSpan time)` — Sets the DND end time, with minute precision, in the robot's configured time zone. Async counterpart `SetDndEndTimeAsync`.
- `IReadOnlyDictionary<string, JsonElement> GetExtendedSwitches()` — Reads firmware k/v switches, retaining unknown keys and JSON value types. Async counterpart `GetExtendedSwitchesAsync`.
- `void SetExtendedSwitch(string key, int value)` — Writes one experimental firmware k/v switch. Writable support and key meanings require hardware verification. Async counterpart `SetExtendedSwitchAsync`.
- `XiaomiRobotVacuumX20Plus.VoiceSettings GetVoiceSettings()` — Reads the active voice packet and its installation progress. Async counterpart `GetVoiceSettingsAsync`.
- `void SetVoicePacket(string packetId)` — Selects a voice packet ID supported by the robot's firmware. Async counterpart `SetVoicePacketAsync`.
- `void InstallVoicePackage(string packetId, string url, string md5, int sizeBytes)` — Requests installation of a voice package from a caller-supplied URL. Requires verification on the target firmware. Async counterpart `InstallVoicePackageAsync`.
- `XiaomiRobotVacuumX20Plus.CleaningSchedule GetCleaningSchedule()` — Reads the complete firmware schedule string and its time zone. Unknown fields are preserved. Async counterpart `GetCleaningScheduleAsync`.
- `void SetCleaningSchedule(string data)` — Writes timer-clean data in the firmware's format, as captured from the application or a previous read. Async counterpart `SetCleaningScheduleAsync`.
- `void DeleteCleaningSchedule(string timerId)` — Deletes a schedule by its firmware timer ID. Async counterpart `DeleteCleaningScheduleAsync`.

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

- `MiotGenericDevice.WifiSettings` contains `string Ssid`, `string Bssid`, `int Rssi`, `int Freq`.
- `MiotGenericDevice.NetifSettings` contains `string Ip`, `string Mask`, `string Gateway`.

[Wiki home](./Home) · [Release notes](./Release-Notes-3.0) · [Migration guide](./Migration-3.0)

## Calling from synchronous code

Synchronous methods are obsolete in MiHomeLib 3.5 and are scheduled for removal in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example assumes an initialized `XiaomiRobotVacuumX20Plus` named `device`.

```csharp
device.StartCleaningAsync().GetAwaiter().GetResult();
var value = device.GetStatusAsync().GetAwaiter().GetResult();
Console.WriteLine(value);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
