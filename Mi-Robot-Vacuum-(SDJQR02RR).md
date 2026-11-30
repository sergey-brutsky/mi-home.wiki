# XiaomiRobotVacuumCleanerV1 (SDJQR02RR)

Version 3.0 API. Namespace `MiHomeLib.MiioDevices`.

## Connection

Before using this device you need to get ip/token\
Please follow [this guide](https://github.com/al-one/hass-xiaomi-miot/tree/3fd43dd16f37390ae258654592b36847e81265a2?tab=readme-ov-file#obtain-miio-token) to get them

Discover vacuums in your LAN (optional)

Construct the device with its IP and token, and dispose it when finished. Constructors can perform network initialization. Get methods request fresh values. Methods with Async suffix return tasks, and synchronous methods wait for the same operation. Commands can change device settings or start physical actions.

```csharp
using System;
using System.Threading.Tasks;
using MiHomeLib.MiioDevices;

public static class XiaomiRobotVacuumCleanerV1WikiExample
{
    public static async Task ReadAsync(string ip, string token)
    {
        using var device = new XiaomiRobotVacuumCleanerV1(ip, token);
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

public static class XiaomiRobotVacuumCleanerV1DiscoveryWikiExample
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

GetStatusAsync reads the robot's status snapshot. GoHome sends app_pause before app_charge. StartCleaning, Pause, StopCleaning and StartSpotCleaning are separate operations. Optional LAN discovery is exposed by the static discovery methods/event.

Snapshot properties are local values from that read. For nonrepeatable commands, a lost response can leave the outcome unknown. Inspect device state before deciding whether to resend an action.

## Events

- `Action<string, string, string, string> OnDiscovered`.

## Constructors

- `XiaomiRobotVacuumCleanerV1(string ip, string token)`.

## Methods

Async counterparts perform the same operation and return a Task or Task result. Synchronous methods wait for the operation to finish.

- `XiaomiRobotVacuumCleanerV1.DeviceStatus GetStatus()` — Reads the current status without retaining a cached state. Async counterpart `GetStatusAsync`.
- `void DiscoverDevices()` — Find all available mi robot vacuums in the LAN
- `void FindMe()` — This will make a robot to give a voice Async counterpart `FindMeAsync`.
- `void GoHome()` — Tell the robot to go to the base station Async counterpart `GoHomeAsync`.
- `void StartCleaning()` — Tell the robot to start cleaning Async counterpart `StartCleaningAsync`.
- `void StopCleaning()` — Tell the robot to stop cleaning Async counterpart `StopCleaningAsync`.
- `void Pause()` — Tell the robot to pause cleaning Async counterpart `PauseAsync`.
- `void StartSpotCleaning()` — Tell the robot to start spot cleaning Async counterpart `StartSpotCleaningAsync`.

## Value types

- `Status` values are `Unknown1 = 1`, `ChargerDisconnected = 2`, `Idle = 3`, `Unknown2 = 4`, `Cleaning = 5`, `ReturningHome = 6`, `ManualMode = 7`, `Charging = 8`, `Unknown3 = 9`, `Paused = 10`, `SpotCleaning = 11`, `Error = 12`, `Unknown4 = 13`, `Updating = 14`.
- `DeviceStatus` contains `XiaomiRobotVacuumCleanerV1.Status State`, `int BatteryPercent`, `int FanPower`, `int CleaningSeconds`, `float CleanedAreaSquareMeters`.

[Wiki home](./Home) · [Release notes](./Release-Notes-3.0) · [Migration guide](./Migration-3.0)

## Calling from synchronous code

Synchronous methods are obsolete in MiHomeLib 3.5 and are scheduled for removal in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example assumes an initialized `XiaomiRobotVacuumCleanerV1` named `device`.

```csharp
device.StartCleaningAsync().GetAwaiter().GetResult();
var value = device.GetStatusAsync().GetAwaiter().GetResult();
Console.WriteLine(value);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
