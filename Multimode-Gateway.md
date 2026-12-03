# MultimodeGateway (ZNDMWG03LM)

Version 4.0 API. Namespace `MiHomeLib.MqttGateway`.

## Setup

Prepare MQTT and passwordless administrative Telnet with MiHomeSetup. See the [gateway setup guide](./Gateway-Setup#multimode-gateway-multimode-gateway-2-and-aqara-hub-e1) for `make gw check/setup`, supported firmware, token/key options and troubleshooting. Gateway miIO features also require its DID (device ID), as used in the API example below.

## Discovery and lifetime

The constructor makes no network requests. `DiscoverDevicesAsync` connects to the MQTT broker and reads the gateway's local device tables through telnet; `ConnectAsync` connects explicitly when the caller wants to check the connection first. Obtain the gateway DID when using its own MIoT settings.

```csharp
using System;
using System.Threading.Tasks;
using MiHomeLib;
using MiHomeLib.MqttGateway;

public static class MultimodeGatewayWikiExample
{
    public static async Task RunAsync(string ip, string token, string did)
    {
        await using var gateway = new MultimodeGateway(new MqttGatewayOptions
        {
            Ip = ip,
            Token = token,
            Did = did,
        });
        gateway.OnDeviceDiscoveredAsync += device =>
        {
            Console.WriteLine(device);
            return Task.CompletedTask;
        };
        gateway.OnConnectionLostAsync += () =>
        {
            Console.WriteLine("MQTT connection lost");
            return Task.CompletedTask;
        };
        gateway.OnConnectionRestoredAsync += () =>
        {
            Console.WriteLine("MQTT connection restored");
            return Task.CompletedTask;
        };
        await gateway.ConnectAsync();
        await gateway.DiscoverDevicesAsync();
        Console.ReadLine();
    }
}
```

Use `await MiHomeLib.MiioDevices.MiotGenericDevice.GetDeviceIdByIpAsync(ip)` for optional local DID discovery. All gateway operations are asynchronous and accept an optional `CancellationToken`. `FirmwareVersion`, `Mac`, `Wifi` and `Network` come from `await GetInfoAsync()`; the constructor caches nothing.

Repeated discovery retains known device objects. Subscribe to device events during discovery. MQTT reconnects automatically. `GetDevices` returns an `IReadOnlyList` snapshot, and `GetDeviceById` returns null for a missing or differently typed device. Aqara Hub E1 supports Zigbee discovery; Multimode gateway discovery also includes supported BLE and Mesh devices.

Input buffers are bounded. Queue overflow can lose reports or button actions, and an affected discovery fails with IOException. Address the overload before retrying. Dispose the gateway at application shutdown. Executing application callbacks must finish themselves.

Arming delay accepts 0–60 seconds. Alarm duration accepts 0–2147483647 seconds. Volume levels are Silent, Low, Middle and High. Setting arming/alarm properties changes the hub's security behavior.

## Constructors

- `MultimodeGateway(string ip, string token)`.
- `MultimodeGateway(MqttGatewayOptions options)`.

The constructor makes no network requests. `DiscoverDevicesAsync` connects the MQTT client and reads the local device tables; call `ConnectAsync` first when the connection should be checked explicitly.

## Logging

Set `LoggerFactory` in the options object, or set the default for subsequently created objects with `MiHomeLib.MiHomeLogging.SetLoggerFactory(loggerFactory)`. Logging providers are installed separately. Callback errors are logged, and Debug messages include protocol payloads. Review logs before sharing them.

## Device information

The constructor caches nothing. Call `await GetInfoAsync()` for a fresh `MiioDeviceInfo` with `FirmwareVersion`, `Hardware`, `Mac`, `Wifi` and `Network`.

## Events

- `Func<GatewaySubDeviceBase, Task> OnDeviceDiscoveredAsync`.
- `Func<Task> OnConnectionLostAsync` — Raised when the MQTT connection to the gateway is lost; the library reconnects by itself
- `Func<Task> OnConnectionRestoredAsync` — Raised when the MQTT connection to the gateway is restored after a loss

## Command example

Calling this helper sends the illustrated command or settings to the selected device.

```csharp
using System.Threading.Tasks;
using MiHomeLib;
using MiHomeLib.MqttGateway;

public static class MultimodeGatewayControlWikiExample
{
    public static Task SetAlarmVolumeAsync(MultimodeGateway gateway) =>
        gateway.SetAlarmVolumeForArmingModeAsync(MultimodeGateway.ArmingModeValue.Away, MultimodeGateway.VolumeLevelValue.Low);
}
```

## Methods

All methods are asynchronous and accept an optional `CancellationToken`. Synchronous methods were removed in 4.0.

- `Task<bool> GetLedEnabledAsync(CancellationToken cancellationToken = default)` — Enable/disable led indicator light.
- `Task SetLedEnabledAsync(bool value, CancellationToken cancellationToken = default)` — Sets LedEnabled on the gateway.
- `Task<MultimodeGateway.ArmingModeValue> GetArmingModeAsync(CancellationToken cancellationToken = default)` — Gateway arming mode: basic, home, away, sleep.
- `Task SetArmingModeAsync(MultimodeGateway.ArmingModeValue value, CancellationToken cancellationToken = default)` — Sets ArmingMode on the gateway.
- `Task<MultimodeGateway.AlarmStateValue> GetAlarmStateAsync(CancellationToken cancellationToken = default)` — Gateway alarm state: no alarm, security alarm, non-security alarms.
- `Task SetAlarmStateAsync(MultimodeGateway.AlarmStateValue value, CancellationToken cancellationToken = default)` — Sets AlarmState on the gateway.
- `Task<byte> GetDelayTimeForArmingModeAsync(MultimodeGateway.ArmingModeValue armingMode, CancellationToken cancellationToken = default)` — Get delay time before arming mode becomes effective.
- `Task SetDelayTimeForArmingModeAsync(MultimodeGateway.ArmingModeValue armingMode, byte delayTime, CancellationToken cancellationToken = default)` — Set delay time for specific arming mode.
- `Task<uint> GetAlarmDurationForArmingModeAsync(MultimodeGateway.ArmingModeValue armingMode, CancellationToken cancellationToken = default)` — Get alarm duration time for specific arming mode.
- `Task SetAlarmDurationForArmingModeAsync(MultimodeGateway.ArmingModeValue armingMode, uint durationTime, CancellationToken cancellationToken = default)` — Set delay time for specific arming mode.
- `Task<MultimodeGateway.VolumeLevelValue> GetAlarmVolumeForArmingModeAsync(MultimodeGateway.ArmingModeValue armingMode, CancellationToken cancellationToken = default)` — Get alarm volume for specific arming mode.
- `Task SetAlarmVolumeForArmingModeAsync(MultimodeGateway.ArmingModeValue armingMode, MultimodeGateway.VolumeLevelValue volumeLevel, CancellationToken cancellationToken = default)` — Set alarm volume for specific arming mode.
- `Task ConnectAsync(CancellationToken cancellationToken = default)` — Connects the MQTT client explicitly. Discovery and the first publish call it automatically.
- `Task DiscoverDevicesAsync(CancellationToken cancellationToken = default)` — Connects if needed, subscribes to device reports and discovers the subdevices. Exceptions are thrown as they are, not wrapped into an AggregateException.
- `Task<bool> GetAccidentalDeletionEnabledAsync(CancellationToken cancellationToken = default)` — Enable lock to prevent accidental gateway deletion from you smart home system.
- `Task SetAccidentalDeletionEnabledAsync(bool value, CancellationToken cancellationToken = default)` — Sets the gateway's accidental-deletion lock.
- `IReadOnlyList<GatewaySubDeviceBase> GetDevices()` — Read-only snapshot of the sub-devices found so far.
- `T? GetDeviceById<T>(string deviceId)` — Finds a discovered subdevice by DID; returns null when it is missing or its type differs from `T`.

## Value types

- `ArmingModeValue` values are `Basic = 0`, `Home = 1`, `Away = 2`, `Sleep = 3`.
- `AlarmStateValue` values are `NoAlarm = 0`, `SecurityAlarm = 1`, `NonSecurityAlarm = 2`.
- `VolumeLevelValue` values are `Silent = 0`, `Low = 1`, `Middle = 2`, `High = 3`.

- `MiioWifiInfo` contains `string Ssid`, `string Bssid`, `int Rssi`, `int Frequency`.
- `MiioNetworkInfo` contains `string Ip`, `string Mask`, `string Gateway`.

[Wiki home](./Home) · [Release notes](./Release-Notes-4.0) · [Migration guide](./Migration-4.0)

## Calling from synchronous code

Synchronous methods were removed in 4.0.
Prefer `async`/`await`. If the caller cannot be asynchronous, use the following pattern. The example builds the objects it needs and blocks on the asynchronous calls.

```csharp
var device = new MiHomeLib.MqttGateway.MultimodeGateway(ip, token);
device.SetLedEnabledAsync(true).GetAwaiter().GetResult();
var value = device.GetLedEnabledAsync().GetAwaiter().GetResult();
Console.WriteLine(value);
```

MiHomeLib does not capture the caller's synchronization context for its internal awaits. Blocking still occupies the calling thread; prefer asynchronous code in UI applications and avoid blocking handlers that need that same thread. `GetAwaiter().GetResult()` throws the original exception directly.

See the [4.0 migration guide](Migration-4.0).
