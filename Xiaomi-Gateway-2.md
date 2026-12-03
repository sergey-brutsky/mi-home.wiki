# XiaomiGateway2 (DGNWG02LM)

Version 4.0 API. Namespace `MiHomeLib.XiaomiGateway2`.

## Setup

Enable LAN access and verify native UDP discovery with MiHomeSetup. See the [gateway setup guide](./Gateway-Setup#xiaomi-gateway-2) for `make gw check/setup`, credentials, disabling LAN access for testing and multicast troubleshooting.

## Discovery and lifetime

Pass the hub IP and token, or a `Gateway2Options` object that also carries `GatewaySid`, timeouts and `LoggerFactory`. The gateway's own state is exposed directly on the gateway object. Subdevices are delivered through `OnDeviceDiscoveredAsync`.

```csharp
using System;
using System.Threading.Tasks;
using MiHomeLib;
using MiHomeLib.XiaomiGateway2;

public static class XiaomiGateway2WikiExample
{
    public static async Task RunAsync(string ip, string token, string gatewaySid = null)
    {
        await using var gateway = new XiaomiGateway2(new Gateway2Options
        {
            Ip = ip,
            Token = token,
            GatewaySid = gatewaySid,
        });
        gateway.OnDeviceDiscoveredAsync += device =>
        {
            Console.WriteLine(device);
            return Task.CompletedTask;
        };
        await gateway.DiscoverDevicesAsync();
        Console.ReadLine();
    }
}
```

Discovery waits up to ten seconds for the hub and retries unanswered device reads. The gateway itself is accessed through this instance. Developer keys are fetched on demand for subdevice writes. Development mode is required for those writes. UDP multicast access must be available from the running machine. `GetDeviceById<T>` returns null for a missing or differently typed device.

Input buffers are bounded. Queue overflow can lose reports or button actions, and an affected discovery fails with IOException. Address the overload before retrying. Dispose the gateway at application shutdown. Executing application callbacks must finish themselves.

Light brightness and sound/radio volume use 0–100. Custom sound IDs start at 10001. Custom radio IDs must be at least 1024. Developer keys contain 16 characters. The current subdevice writer completes after sending. The acknowledgement behavior observed on hardware is described below.

## Hardware validation

Checked on 2026-11-18 with lumi.gateway.v3 firmware 1.4.1_176, hardware MW300, and a ZNCZ02LM plug.

- Public-API multicast discovery found 22 subdevices and received their initial readings. Reading the developer key through miio succeeded.
- The plug switched off and back on through the public PowerOffAsync/PowerOnAsync methods. Its original on state was verified by subsequent read_ack messages.
- The write_ack received after the off command contained the preceding on state. A later report supplied the actual off state.
- A write request containing an additional id field received a write_ack without that field. Replies could be observed in the existing UDP transport, but lacked the request ID used for MQTT command correlation.
- An immediate read after a write also returned a transient unknown state in one check, followed by an on report. A later independent read confirmed on.

These observations apply to the checked hub firmware and plug. Treat write_ack as a gateway response, with subsequent reports or fresh reads establishing device state. The current Gateway2 API provides transport-submission completion for subdevice writes. A future state-verification operation would need to account for transient readings, concurrent controls and late replies.

The library recognizes write_ack, including replies without model. Successful acknowledgements are logged at Debug level. An error field such as Invalid key is logged at Error level with the device SID. Acknowledgement snapshots are excluded from device-state updates. For ZNCZ02LM, an unknown status in a read preserves the last recognized power state, while other valid readings in that message are still applied.

## Constructors

- `XiaomiGateway2(string ip, string token)`.
- `XiaomiGateway2(Gateway2Options options)`.

The constructor makes no network requests. `DiscoverDevicesAsync` performs discovery and the heartbeat that fills `Sid`, `Ip`, `ProtoVersion`, `Illumination` and `Rgb`.

## Logging

Set `LoggerFactory` in the options object, or set the default for subsequently created objects with `MiHomeLib.MiHomeLogging.SetLoggerFactory(loggerFactory)`. Logging providers are installed separately. Callback errors are logged, and Debug messages include protocol payloads. Review logs before sharing them.

## Properties

- `string Sid` — Id of the gateway in its UDP protocol, known after the discovery
- `int Illumination` — Illumination measured by the gateway, 0 until the first report
- `int Rgb` — Current color and brightness of the gateway light as the gateway reports it: brightness << 24 | r << 16 | g << 8 | b
- `string ProtoVersion`.
- `string Ip` — IP address the gateway reports in its heartbeat
- `bool? IsAvailable` — Availability derived from gateway reports, null until the first one

## Device information

The constructor caches nothing. Call `await GetInfoAsync()` for a fresh `MiioDeviceInfo` with `FirmwareVersion`, `Hardware`, `Mac`, `Wifi` and `Network`.

## Events

- `Func<ValueChange<int>, Task> OnIlluminationChangeAsync` — Raised on every report of the illumination, even if the value has not changed. `Previous` is the value before the report, `Current` is the value after it and `TimestampUtc` is the reception time
- `Func<ValueChange<int>, Task> OnRgbChangeAsync` — Raised on every report of the light color, even if the value has not changed. `Previous` is the value before the report, `Current` is the value after it and `TimestampUtc` is the reception time
- `Func<ValueChange<bool>, Task> OnAvailabilityChangedAsync` — Raised when the gateway becomes available or unavailable; the transition out of `null` raises no event
- `Func<GatewaySubDeviceBase, Task> OnDeviceDiscoveredAsync`.

## Command example

Calling this helper sends the illustrated command or settings to the selected device.

```csharp
using System.Threading.Tasks;
using MiHomeLib;
using MiHomeLib.XiaomiGateway2;

public static class XiaomiGateway2ControlWikiExample
{
    public static Task SetLightAsync(XiaomiGateway2 gateway) => gateway.EnableLightAsync(255, 0, 0, 50);
}
```

## Methods

All methods are asynchronous and accept an optional `CancellationToken`. Synchronous methods were removed in 4.0. `GetDevices` and `GetDeviceById<T>` read the local collection of discovered devices.

### Discovery and lookup

- `Task DiscoverDevicesAsync(CancellationToken cancellationToken = default)` — Discovers subdevices and requests their initial state, retrying unanswered reads up to three times. Devices are delivered through OnDeviceDiscoveredAsync. Throws TimeoutException if the hub does not answer within ten seconds.
- `IReadOnlyList<GatewaySubDeviceBase> GetDevices()` — Returns a read-only snapshot of the subdevices discovered so far.
- `T? GetDeviceById<T>(string deviceId)` — Finds a discovered subdevice by SID. Returns null when it is missing or its type differs from `T`.

### Developer key

- `Task<string> GetDeveloperKeyAsync(CancellationToken cancellationToken = default)` — Reads the gateway's developer key used to authorize subdevice writes. Development mode must be enabled on the hub.
- `Task SetDeveloperKeyAsync(string key, CancellationToken cancellationToken = default)` — Sets the gateway's developer key and updates the cached key used for subsequent subdevice writes. The key must contain exactly 16 characters.

### Light

- `Task EnableLightAsync(byte r, byte g, byte b, int brightness, CancellationToken cancellationToken = default)` — Turns on the gateway light with the specified RGB color and brightness. Color components are 0–255 and brightness is 0–100.
- `Task DisableLightAsync(CancellationToken cancellationToken = default)` — Turns off the gateway light.
- `Task EnableNightLightAsync(byte r, byte g, byte b, int brightness, CancellationToken cancellationToken = default)` — Sets the night light's RGB color and brightness, using the same ranges as EnableLight.
- `Task DisableNightLightAsync(CancellationToken cancellationToken = default)` — Turns off the night light.

### Sound

- `Task PlaySoundAsync(XiaomiGateway2.Sound sound, int volume, CancellationToken cancellationToken = default)` — Plays the sound selected from the Sound enum at volume 0–100.
- `Task PlayCustomSoundAsync(int soundNo, int volume, CancellationToken cancellationToken = default)` — Plays a custom sound uploaded through Mi Home. Sound numbers start at 10001 and volume is 0–100.
- `Task SoundsOffAsync(CancellationToken cancellationToken = default)` — Stops gateway sound playback.

### Arming and alarms

- `Task<bool> IsArmingOnAsync(CancellationToken cancellationToken = default)` — Reads whether the gateway's security system is armed.
- `Task SetArmingOnAsync(CancellationToken cancellationToken = default)` — Arms the gateway's security system.
- `Task SetArmingOffAsync(CancellationToken cancellationToken = default)` — Disarms the gateway's security system.
- `Task<int> GetArmingWaitTimeAsync(CancellationToken cancellationToken = default)` — Reads the delay in seconds before arming becomes effective.
- `Task SetArmingWaitTimeAsync(int seconds, CancellationToken cancellationToken = default)` — Sets the delay before arming becomes effective.
- `Task<int> GetArmingOffTimeAsync(CancellationToken cancellationToken = default)` — Reads the configured alarm duration in seconds.
- `Task SetArmingOffTimeAsync(int seconds, CancellationToken cancellationToken = default)` — Sets the alarm duration.
- `Task<int> GetArmingBlinkingTimeAsync(CancellationToken cancellationToken = default)` — Reads the alarm-light blinking setting exposed by the gateway as en_alarm_light.
- `Task SetArmingBlinkingTimeAsync(int seconds, CancellationToken cancellationToken = default)` — Writes the alarm-light blinking setting en_alarm_light using the supplied value.
- `Task<int> GetArmingVolumeAsync(CancellationToken cancellationToken = default)` — Reads the configured alarm volume.
- `Task SetArmingVolumeAsync(int volume, CancellationToken cancellationToken = default)` — Sets the alarm volume.
- `Task<int> GetArmingLastTimeTriggeredTimestampAsync(CancellationToken cancellationToken = default)` — Reads when the alarm last triggered, as a Unix timestamp in seconds.

### Radio

- `Task<List<XiaomiGateway2.RadioChannel>> GetRadioChannelsAsync(CancellationToken cancellationToken = default)` — Reads the gateway's radio station list, including each station's ID, stream URL and type.
- `Task AddRadioChannelAsync(int channelId, string channelUrl, CancellationToken cancellationToken = default)` — Adds a custom radio station with the supplied stream URL. The ID must be at least 1024 and must be unique in the station list.
- `Task RemoveRadioChannelAsync(int channelId, CancellationToken cancellationToken = default)` — Removes the specified station from the gateway's list. The station must exist.
- `Task RemoveAllRadioChannelsAsync(CancellationToken cancellationToken = default)` — Removes all stations returned by GetRadioChannels.
- `Task PlayRadioAsync(int channelId, int volume, CancellationToken cancellationToken = default)` — Starts playback of an existing station at volume 0–100.
- `Task StopRadioAsync(CancellationToken cancellationToken = default)` — Stops radio playback.

## Value types

- `Sound` values are `PoliceCar1 = 0`, `PoliceCar2 = 1`, `Accident = 2`, `Countdown = 3`, `Ghost = 4`, `SniperRifle = 5`, `Battle = 6`, `AirRaid = 7`, `Bark = 8`, `Doorbell = 10`, `KnockAtDoor = 11`, `Amuse = 12`, `AlarmClock = 13`, `Mimix = 20`, `Enthusiastic = 21`, `GuitarClassic = 22`, `IceWorldPiano = 23`, `LeisureTime = 24`, `ChildHood = 25`, `MorningStreamList = 26`, `MusicBox = 27`, `Orange = 28`, `Thinker = 29`, `Custom1 = 10001`, `Custom2 = 10002`, `Custom3 = 10003`.
- `RadioChannel` contains `int Id`, `string Url`, `int Type`.

[Wiki home](./Home) · [Release notes](./Release-Notes-4.0) · [Migration guide](./Migration-4.0)

## Calling from synchronous code

Synchronous methods were removed in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example builds the objects it needs and blocks on the asynchronous calls.

```csharp
var device = new MiHomeLib.XiaomiGateway2.XiaomiGateway2(ip, token);
device.EnableLightAsync(255, 255, 255, 25).GetAwaiter().GetResult();
var value = device.IsArmingOnAsync().GetAwaiter().GetResult();
Console.WriteLine(value);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
