# XiaomiRobotVacuumCleanerV1 (SDJQR02RR)

Version 4.0 API. Namespace `MiHomeLib.MiioDevices`.

## Connection

Before using this device you need to get ip/token\
Please follow [this guide](https://github.com/al-one/hass-xiaomi-miot/tree/3fd43dd16f37390ae258654592b36847e81265a2?tab=readme-ov-file#obtain-miio-token) to get them

Discover vacuums in your LAN (optional)

Construct the device with its IP and token, and dispose it when finished. Constructors make no network requests; the first call that needs the connection makes it. Get methods request fresh values. Every operation is asynchronous and accepts an optional `CancellationToken`. Commands can change device settings or start physical actions.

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

The shared discovery API returns miio hello metadata from the local network. Obtain the authenticated device token through the setup guide. The legacy class-specific discovery methods and `OnDiscovered` event were removed in 4.0.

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

GetStatusAsync reads the robot's status snapshot. GoHomeAsync sends app_pause before app_charge. StartCleaningAsync, PauseAsync, StopCleaningAsync and StartSpotCleaningAsync are separate operations. Optional LAN discovery is exposed by `MiioDiscovery.DiscoverAsync`.

Snapshot properties are local values from that read. For nonrepeatable commands, a lost response can leave the outcome unknown. Inspect device state before deciding whether to resend an action.

## Constructors

- `XiaomiRobotVacuumCleanerV1(string ip, string token)`.
- `XiaomiRobotVacuumCleanerV1(MiioDeviceOptions options)`.

## Methods

All methods are asynchronous and accept an optional `CancellationToken`. Synchronous methods were removed in 4.0.

- `Task<XiaomiRobotVacuumCleanerV1.DeviceStatus> GetStatusAsync(CancellationToken cancellationToken = default)` — Reads the current status without retaining a cached state.
- `Task FindMeAsync(CancellationToken cancellationToken = default)` — This will make a robot to give a voice.
- `Task GoHomeAsync(CancellationToken cancellationToken = default)` — Tell the robot to go to the base station.
- `Task StartCleaningAsync(CancellationToken cancellationToken = default)` — Tell the robot to start cleaning.
- `Task StopCleaningAsync(CancellationToken cancellationToken = default)` — Tell the robot to stop cleaning.
- `Task PauseAsync(CancellationToken cancellationToken = default)` — Tell the robot to pause cleaning.
- `Task StartSpotCleaningAsync(CancellationToken cancellationToken = default)` — Tell the robot to start spot cleaning.

## Value types

- `Status` values are `Unknown1 = 1`, `ChargerDisconnected = 2`, `Idle = 3`, `Unknown2 = 4`, `Cleaning = 5`, `ReturningHome = 6`, `ManualMode = 7`, `Charging = 8`, `Unknown3 = 9`, `Paused = 10`, `SpotCleaning = 11`, `Error = 12`, `Unknown4 = 13`, `Updating = 14`.
- `DeviceStatus` contains `XiaomiRobotVacuumCleanerV1.Status State`, `int BatteryPercent`, `int FanPower`, `int CleaningSeconds`, `float CleanedAreaSquareMeters`.

[Wiki home](./Home) · [Release notes](./Release-Notes-4.0) · [Migration guide](./Migration-4.0)

## Calling from synchronous code

Synchronous methods were removed in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example builds the objects it needs and blocks on the asynchronous calls.

```csharp
var device = new MiHomeLib.MiioDevices.XiaomiRobotVacuumCleanerV1(ip, token);
device.StartCleaningAsync().GetAwaiter().GetResult();
var value = device.GetStatusAsync().GetAwaiter().GetResult();
Console.WriteLine(value);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
